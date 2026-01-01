(This is an archival copy of [the real page at Querki](https://querki.net/u/jducoeur/querki-design-notes/#!PoC-Development-Notes), in case things go down and I need access.)

### Run ccm

Say `ccm status` to check whether the nodes are UP. If they are, all is fine.

If not, say `ccm start` to boot Cassandra.

If the machine has been recently rebooted, you may need to add the loopback aliases for nodes 2 and 3 before starting Cassandra:

```
sudo ifconfig lo0 alias 127.0.0.2
sudo ifconfig lo0 alias 127.0.0.3
```

For more details, see [the ccm GitHub page](https://github.com/apache/cassandra-ccm).

### Running Locally

* Make sure that Docker is running on the laptop.
* In sbt, `docker:publishLocal`.
* In the Docker Dashboard, it should show up under Images.

#### Run Localstack

* To boot it, say `LOCALSTACK_HOSTNAME_EXTERNAL=host.docker.internal localstack start` in a dedicated terminal window.  (This will run in the foreground.)
* Interact with localstack via `awslocal`, which has the same commands as the standard AWS CLI.
* In a shell specifically for this purpose, `cd ~/venvawslocal`, and then `source bin/activate`.  This turns on a Python virtual environment to work within.
* Set the "secret" with `awslocal secretsmanager create-secret --name test_secret --secret-string floobity`
* Set the PoC's application secret with `awslocal secretsmanager create-secret --name app_secret --secret-string xRYZxUvx9_oX6o6KukxIADoxGBxf0m1XmOrGxixynmxO_DxfcmRqxhz13BnXVGMr` (over-simplified to work on the command line, but good enough for PoC)
* Set both PoC secrets with `awslocal secretsmanager create-secret --name querki/poc/secrets --secret-string "$(< testsecrets.txt)"`

#### Starting one copy manually

* To run from the command line, `docker run --rm  -e AWS_ACCESS_KEY_ID=XXXXXXXXXXXX1 -e AWS_SECRET_ACCESS_KEY=XXXXXXXXXXXX2 -e SECRETS_ENDPOINT="http://host.docker.internal:4566" -p 9000:9000 dockerized-poc:0.3.0-SNAPSHOT` (note that we need to supply dummy AWS credentials to localstack)
* Connect at `http://localhost:9000/hello`

#### Starting a Local Cluster

* From the root of the dockerized-poc directory, `docker-compose up -d` -- this will boot everything in the background, with three copies of the POC running.  (One seed and two clients.)
* This includes a local nginx proxy, so connect at `http://localhost/hello`, on port 80.
* To shut down, `docker-compose down`.

#### Following Logs

* When running under docker-compose, logs are individual per-node, not combined.  (Yet.)
* Ad-hoc, you can see the logs for a given local node in Docker Dashboard.
* Alternatively, you can say, eg, `docker logs -f dockerized-poc_poc_1`.

### Cluster Management

#### Uploading the current docker image

* From the local command line, `aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 929919491297.dkr.ecr.us-east-1.amazonaws.com`.  (Note that this assumes that [the AWS CLI is fully configured](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html).)
* Tag the image: `docker tag dockerized-poc:0.3.0-SNAPSHOT 929919491297.dkr.ecr.us-east-1.amazonaws.com/querki/poc`.  (Note that the tag will change as the version numbers go up.)
* Push the image: `docker push 929919491297.dkr.ecr.us-east-1.amazonaws.com/querki/poc`.

#### Booting the environment

* In AWS, go into Elastic Beanstalk.
* In Applications, find `querki-poc-test1`, and select that.
* Create an Environment for that.  Use a Web server environment.  Managed Platform, Docker.  Use existing version `querki-poc-test1-source-2`.  (Or upload the file `poc.dockerrun.aws.json`.)
* Wait several minutes as that fires up.

#### Fetching logs

* In Elastic Beanstalk, choose the relevant Environment.
* In the left-hand toolbar, select Logs.
* Tell it to retrieve the Full Logs, and then Download them.