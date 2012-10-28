Querki is going to operate mainly in-memory for the first release -- we're essentially going to have what amounts to a distributed in-memory object-oriented database. The way we're going to make that work without melting down in chaos is through a very principled use of Actors and Immutability.

## Actors

Querki is going to be built on the Scala stack, including a number of free and open-source packages. The most important of these is [Akka](http://akka.io/), which looks to be the most advanced Actors library available for Scala.