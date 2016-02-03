This page is for notes about how to manage a release of Querki. As of this writing, I'm about to start releasing frequently, so it's time to get disciplined about it. (And stop having to remind myself how to do it each time.)

In order, the steps for release are:

* Run all automated tests. (Both utst and ftst.)
* In Build.scala, update the appVersion. For now, while things are moving quickly and we are usually adding significant features, you will usually update the MINOR number.
* Check everything in.
* If this is more than a point release, add a Tag in GitHub.
* Log into the Querki prototype gateway, and thence into the application server.
* "goq" -- go to /apps/querki/Querki/querki.
* git pull to update the code.
* **If config has changed**: Make sure that the application config file is up to date: since this does not get checked in, any changes must be manually applied. *SAVE THE PREVIOUS VERSION*.
* Do "buildquerki", which is "activator clean compile stage" plus some flags to up the JVM's memory usage a little. (Or just "activator compile stage", if we are confident that this change is very low impact.)
* **If there have been any evolutions for the database:** *apply them manually*. (As of this writing, the app doesn't have some of the permissions often needed, so evolutions have been disabled on the production system.)
* "/etc/init.d/querki stop" (PREVIOUSLY: Get the process id from RUNNING_PID, and kill that to shut Querki down.)
* "mv current old/MM.DD"; "mv scalajvm/target current", so that the running system is separate from the next one we build.
* "/etc/init.d/querki start" (PREVIOUSLY: Do "current/start | tee logs/log.MM.DD.txt &".) (In Activator: do "current/universal/stage/bin/querki | tee logs/log.MM.DD.txt &")