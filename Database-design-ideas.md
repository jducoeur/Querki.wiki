Let's say that we start with Postgres as our database. What are the main tables?

## Spaces

## Things

Each row in Things represents a single Thing. It has the following conventional columns, all indexed:

* Space ID
* Thing ID
* Parent ID (I'm assuming single inheritance for Things)
* "Kind" flag: model, property
* Creation time
* Modification time

It also has a "properties" hstore field, which contains all of the value for Properties set on this specific Thing. Note that we do *not* store default values, whether inherited from the Parent or the Property itself. The properties are not, for the time being, at all indexed -- we assume that all interesting operations are happening in-memory. (This might change, though.)

## History

The History table is a log of all *changes* to the world, to allow users to replay a Space back to a previous state. Each row represents a single discrete change. The columns are more or less:

* Space ID
* Thing ID (null if the operation is on a Space)
* Operation ID
* Previous State
* Timestamp

The idea is that, for any given object, we can run through the history backwards to retrieve its previous State.

Operations are a tad subtle. Each row's operation identifies what happened *and* the state of the Thing before that change, if appropriate. So a CreateThing Operation doesn't have a previous State, but an EditThing Operation does. (And so does a DeleteThing Operation.)

In the long run, we'll want to build in a diffing engine, so that Previous State can be a compact diff from the current one. To start with, though, simply recording the previous value will probably suffice.