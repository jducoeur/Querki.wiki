(Maintained outside Querki itself, in case things should go down.)

**TODO:** this process needs simplification, especially around the version number, which is duplicated in way too many steps. In the medium term, we need to evolve this towards a proper CI/CD mechanism, but we have bigger fish to fry right now.

* Choose a new version number. For purposes of this discussion, we will say the new version is `3.x.x.x`. Development versions should have `-n` appended to the new version number, where `n` is the integer kicker of this development round. (Development versions should never be deployed to Prod, only to Test.)
* Update the version number in build.sbt, and `reload`.
* Update the version number in Dockerrun.aws.json.
* In sbt, `compile`.
* In sbt, `Docker/publishLocal`. This should land the new layer in the local Docker Desktop.
* On the command line (this is now `mr awslogin`):
```
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 929919491297.dkr.ecr.us-east-1.amazonaws.com
```
* On the command line (edit the version numbers!)(this is now `mr tag <version>`):
```
docker tag querkiserver:3.x.x.x 929919491297.dkr.ecr.us-east-1.amazonaws.com/querki/querki:3.x.x.x
```
* On the command line (edit the version number!)(this is now `mr upload <version>`):
```
docker push 929919491297.dkr.ecr.us-east-1.amazonaws.com/querki/querki:3.x.x.x
```
* (This push currently takes a while, because the system is in one fat image. We need to break down the layers, to speed this up.)
* In the AWS Console, find the correct environment (Querki-test-env or Querki-env).
* On the Environment's page, click "Upload and deploy".
* Upload the new `Dockerrun.aws.json`; the dialog box *may* now show the correct 3.x.x.x version, but **check that**: it's often wrong. (I think it's using some sort of AI to guess the next version, instead of using what's actually in the bloody file.)
* Press "Deploy".
* It will typically take a minute or two, and then the UI will update to show that it is running the correct version.
* Kick the tires.
* **Occasionally**, go into ECR and delete some of the older images.