(Maintained outside Querki itself, in case things should go down.)

**TODO:** this process needs simplification, especially around the version number, which is duplicated in way too many steps. In the medium term, we need to evolve this towards a proper CI/CD mechanism, but we have bigger fish to fry right now.

## Building a new Release

* Choose a new version number. For purposes of this discussion, we will say the new version is `3.x.x.x`. Development versions should have `-x` appended to the new version number. (Development versions should never be deployed to Prod, only to Test.)
* Update the version number in build.sbt, and `reload`.
* Update the version number in Dockerrun.aws.json.
* In sbt, `compile`.
* In sbt, `docker:publishLocal`. This should land the new layer in the local Docker Desktop.
* On the command line:
```
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 929919491297.dkr.ecr.us-east-1.amazonaws.com
```