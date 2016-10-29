This page is for notes about how to manage a release of Querki. As of this writing, I'm about to start releasing frequently, so it's time to get disciplined about it. (And stop having to remind myself how to do it each time.)

In order, the steps for release are:

* Run all automated tests. (Both utst and ftst.)
* In Build.scala, update the appVersion. For now, while things are moving quickly and we are usually adding significant features, you will usually update the MINOR number.
* Check everything in.
* If this is more than a point release, add a Tag in GitHub.
* Make sure the Production Build machine is running.
* Connect to the Production VPN, and log into the Production Build machine.
* `goq` -- go to /apps/querki/Querki/querki.
* git pull to update the code.
* **If config has changed**: Make sure that the application config file (scalajvm/conf/application.conf) is up to date: since this does not get checked in, any changes must be manually applied. *SAVE THE PREVIOUS VERSION*.
* **If there have been any evolutions for the database:** *apply them manually*. (As of this writing, the app doesn't have some of the permissions often needed, so evolutions have been disabled on the production system.)
* `act` to start Activator.
* `conduct info` to see the state of things. If there is an old not-running build, `conduct unload ID` it.
* Maybe `clean`, then `compile`.
* `bundle:dist` to build the ConductR bundle.
* `conduct load TAB` to load the newly-built bundle to the cluster.
* `conduct info` until the new bundle has been distributed to *all* nodes.
* `conduct stop ID` on the currently-running Querki.
* `conduct info` until all the instances have stopped. If you get errors, don't worry about them right now; they're sadly common.
* `conduct run ID --scale 3` on the new version.
* `conduct info` until all the instances have started. Pay attention to the details, and make sure that all instances actually start. If not, stop them and restart. (Sadly, this has occasionally proved necessary.)
* Sanity-test to make sure things are running.
* Shut down the build machine.