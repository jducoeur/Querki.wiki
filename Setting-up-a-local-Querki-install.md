In general, we strongly recommend using the real version of Querki (in the cloud, at querki.net) for real work. Convenience aside, running a solid Querki install requires a lot of horsepower: at minimum, about eight nodes if you want everything to be robust and reliable, with sufficient redundancy.

But Querki is intentionally open-source, and local installs for non-commercial use are legit. Here are concise instructions for setting up an install. But keep in mind, it's still pretty involved.

* **Install sbt**. Querki is entirely written in Scala, and uses [sbt](https://www.scala-sbt.org/) to build. It doesn't matter which version of sbt you install; it automatically self-installs the correct version for Querki when it builds.
* **Clone this repo**. All the source code for Querki itself is here; the other open-source components will be downloaded during the build.
* **Install MySQL 5.7**. For the moment, we aren't yet compatible with 8.0. (We'll get there, but there's work to do, and it's not high priority.)
* **Set up the Querki account in MySQL**. As the root MySQL user, create an account to use. You *may* want this to be named to match your host login; that makes logging into the MySQL shell slightly easier, but that's a minor goodie. Assuming that this account is named `querki`, you need to
```
create user 'querki'@'localhost' identified by '<password>';
```
* **Create Querki Databases**. Create two DBs, named `querkisystem` and `querkiuser`.
* **Grant permissions to the Querki account**:
```
GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,INDEX,REFERENCES on querkisystem.* TO 'querki'@'localhost';
GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER on querkiuser.* TO 'querki'@'localhost';
```
* **Install ccm**. Querki relies on Cassandra for the bulk of the userland data, but setting up a full Cassandra install is a huge headache for a local copy. That is where [ccm](https://github.com/riptano/ccm) comes in: it creates and runs a small Cassandra pseudo-cluster on localhost. It isn't robust enough for commercial use, but it's great for development, and suffices for modest use.
* **Create a ccm cluster**. Tell ccm to use Cassandra 3.0.6, which is what Querki is currently designed for. You can call it whatever you like; the name isn't relevant for Querki.
* **Create application.conf**. In your Querki repo, find the file `querki/scalajvm/conf/application.conf.template`. Copy that to `application.conf`, and fill it all in. There is a *lot* there, and there will be a bunch of things to consider. Most important, fill in the MySQL credentials in the section describing the SQL databases near the bottom.
* **Build Querki**. In the `Querki/querki` directory, run `sbt` (which will download a lot of stuff); when that stops, say `compile` (which will download a lot more).
* **Figure out passwords**. Open the sbt Console, and import `querki.security.EncryptionUtil`. That gives you access to the `calcHash()` function. Feed that your desired admin account password, and 20000 iterations. (Or however many iterations you said in `application.conf`.) That will spit out the hashed admin password.
* **Fill in all.sql**. Find the file `querki/scalajvm/conf/evolutions/default/all.sql`. Copy it somewhere, and edit it to suit yourself, filling in all the lines marked **TODO**. This includes the system and admin passwords, which you computed above.
* **Run all.sql**. Now, feed that file to MySQL, for the querkisystem database. This will create the system tables. (The querkiuser database will build itself as you go.)
* **Start ccm**. Say `ccm start` to run Cassandra.
* **Run Querki**. Here goes! Run sbt, and say `run`. When that settles down, navigate to `http://localhost:9000`, and theoretically it should show you Querki's login page. Try logging in as the admin.