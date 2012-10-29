Querki is going to operate mainly in-memory for the first release -- we're essentially going to have what amounts to a distributed in-memory object-oriented database. The way we're going to make that work without melting down in chaos is through a very principled use of Actors and Immutability.

## Actors

Querki is going to be built on the Scala stack, including a number of free and open-source packages. The most important of these is [Akka](http://akka.io/), which looks to be the most advanced Actors library available for Scala.

If you aren't familiar with the Actor style of architecture, it's worth reading into it (here's the [Wikipedia article](http://en.wikipedia.org/wiki/Actor_model) on the subject). But the high concept is that an Actor is sort of like an object in a typical object-oriented system, *except*:

* Actors communicate solely through message-passing -- they are not permitted to call each other's methods directly.

* Each Actor operates in its own single-threaded bubble. The Actors collectively share a big thread pool, but any given Actor at any given time has at most one active thread.

Combine these, and you get a tried-and-true model for building very large scale, extremely high-reliability systems. It is a way of thinking about concurrency that avoids many of the common problems in multi-threaded programming. It is relatively easy to reason about -- vastly easier than traditional, lock-based threading.

The Actor Model is the main reason why the Erlang language (which drives me a little batty in most respects) has become popular in recent years: for decades, Erlang and the Actor Model have been used to build some of the most reliable computer systems in the world.

One of the early decisions in the Scala community was to adopt the Actor Model to Scala. This was carried further by Jonas Boner with the Akka project, which did a very principled job of adapting all of the lessons from Erlang's experience to the Scala world. The result is an increasingly popular mechanism for handling large scale programming in Scala, and on the JVM in general.

## Immutability

Actors are only half the story, though. The other trick is how you *use* them. Actors make the system genuinely safe for multi-threaded programming if you truly confine all mutable state to them.

That is, Actors communicate via message-passing. The important rule is that these messages are all immutable  objects. You don't send a message in and have it edited by the receiver; the message is simply information to be sent along. Any actual *variables* are contained within a single Actor. If another Actor needs access to that information, it has to send a request for it. Moreover, the "client" that receives that information is not permitted to reason about it excessively -- if it is potentially mutable information, then all that the client knows is that the state *was* this particular value. It doesn't necessarily knows what the value is now.

## How these will be used in Querki

This model actually works very well for Querki, but you have to keep in mind some key constraints. The most important is that we are trying for "eventual consistency" -- any given outside view of the information may be slightly out of date. This really isn't controversial any more -- it's downright common in the social-media world -- but it isn't the way most engineers think of data.

Remember that a user is always working in a "Space" -- essentially a small, usually personal, database for a particular application. There is precisely one copy of that Space loaded into memory, somewhere in the Querki Cluster. That is contained in an Actor, and absolutely *all* changes to that Space go through the Actor as requests. These requests are lined up in a queue. Each one in its turn gets validated (check to make sure that the change isn't out of date due to edit contentions); processed (changing the state of the Space); and stored (sending a request off to the Storage Actor for this Space to make this change to the on-disk database).

When 