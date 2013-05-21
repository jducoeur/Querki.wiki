This page is for notes about how to manage a release of Querki. As of this writing, I'm about to start releasing frequently, so it's time to get disciplined about it.

In order, the steps for release are:

* Run all automated tests.
* In Build.scala, update the appVersion. For now, while things are moving quickly and we are usually adding significant features, you will usually update the MINOR number.
* TODO: we will need a mechanism to deal with Space database upgrades.
* Check everything in.
* Log into the Querki prototype gateway, and thence into the application server.
* Go to /apps/querki/Querki/querki.
* TODO: a lot of the below is manual, and will be replaced with scripts soon.
* Get the process id from RUNNING_PID, and kill that to shut Querki down.
* Make sure that the application config file is up to date: since this does not get checked in, any changes must be manually applied.
* Once the new version is up and running, immediately go to it in the browser and apply the Play Evolutions, if there are any.