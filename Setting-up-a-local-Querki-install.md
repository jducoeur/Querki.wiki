In general, we strongly recommend using the real version of Querki (in the cloud, at querki.net) for real work. Convenience aside, running a solid Querki install requires a lot of horsepower: at minimum, about eight nodes if you want everything to be robust and reliable, with sufficient redundancy.

But Querki is intentionally open-source, and local installs for non-commercial use are legit. Here are concise instructions for setting up an install. But keep in mind, it's still pretty involved.

* **Install sbt**. Querki is entirely written in Scala, and uses [sbt](https://www.scala-sbt.org/) to build. It doesn't matter which version of sbt you install; it automatically self-installs the correct version for Querki when it builds.
* **Clone this repo**. All the source code for Querki itself is here; the other open-source components will be downloaded during the build.
* **Install MySQL 5.7**. For the moment, we aren't yet compatible with 8.0. (We'll get there, but there's work to do, and it's not high priority.)
* **Set up the Querki account in MySQL**. It doesn't matter what you call it, but it's easiest if you grant it full rights on all databases. (Don't do this for a production install! The rights of the Querki account should be constrained in production.)
* **Create Querki Databases**. Create two DBs, named `querkisystem` and `querkiuser`.
