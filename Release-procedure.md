This page is for notes about how to manage a release of Querki. As of this writing, I'm about to start releasing frequently, so it's time to get disciplined about it. (And stop having to remind myself how to do it each time.)

In order, the steps for release are:

* Run all automated tests.
* In Build.scala, update the appVersion. For now, while things are moving quickly and we are usually adding significant features, you will usually update the MINOR number.
* TODO: we will need a mechanism to deal with Space database upgrades.
* Check everything in.
* Log into the Querki prototype gateway, and thence into the application server.
* TODO: a lot of the below is manual, and will be replaced with scripts soon.
* Go to /apps/querki/Querki/querki.
* Get the process id from RUNNING_PID, and kill that to shut Querki down.
* Go to /apps/querki/Querki.
* git pull to update the code.
* Make sure that the application config file is up to date: since this does not get checked in, any changes must be manually applied. *SAVE THE PREVIOUS VERSION*.
* Go to /apps/querki/Querki/querki
* Do "play clean compile stage".
* If there have been any evolutions for the database, *apply them manually*. (As of this writing, the app doesn't have some of the permissions often needed, so evolutions have been disabled on the production system.)
* Do "target/start &".