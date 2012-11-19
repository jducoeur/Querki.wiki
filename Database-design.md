## Querki Database Design

As of this writing, I am still evaluating database options. Postgres (with the hstore extension) is arguably the best candidate so far, but to start out with, I am likely just going to use MySQL, with the properties stored as a serialized blob.

## Spaces

A Space is a Thing, as discussed below. But there is also a distinct Space table, with some extra fields:

* Space ID
* Owner ID
* Shard ID
* ACLs
* Name
* Display Name
* Size

The ACLs aren't fully designed yet -- they will be related to the Owner's "friends" in their social network of choice, but probably can not be limited to that. The core notion is very normal, though: it is the usual permissions of who can read, write and manage this Space.

Note that any given Space has exactly one Owner, though! The Owner has ultimate say over the Space and its ACLs. From a business standpoint, the Owner is the one who is responsible for this Space, and their membership is what covers its paying for its Things.

The Shard ID says *where* this Space is stored. In principle, we might make it possible to move Spaces from Shard to Shard, although it isn't obvious that we will need to bother in practice.

The two names are arguably Properties, but we want to know them without having to load the Space into memory. So we put them outside the Thing table. The "Name" is the shortname for this Space -- you can access any Space's home page at _shortname_._ownerid_.querki.net, and the name must therefore be short and alphanumeric. The "Display Name" is the pretty name for this Space, shown to the user in her listing on her homepage, and may be any simple string.

The Size is how many Things are contained in this Space. We actually don't care about this being exact, but it is useful in many ways, especially in understanding when the Space is getting close to the limits of how big it can be, and how many Things this user has in total.

## Things

**TENTATIVE:** In discussion with Aaron, he's pointed out that we are likely to get better performance if we allocate a table per Space. (Really, probably two tables -- one for Things and one for History.) It appears that [MySQL can handle many tables](http://forums.mysql.com/read.php?79,158,165), so this seems like a plausible design. If so, the Space ID would be used in the table name, instead of an explicit column.

Each row in Things represents a single Thing. It has the following conventional columns, mostly indexed:

* Space ID
* Thing ID
* Parent ID (I'm assuming single inheritance for Things)
* "Kind" flag: model, property
* Creation time
* Modification time

It also has a "properties" hstore field, which contains all of the value for Properties set on this specific Thing. Note that we do *not* store default values, whether inherited from the Parent or the Property itself. The properties are not, for the time being, at all indexed -- we assume that all interesting operations are happening in-memory. (This might change, though.)

If we implement the system in MySQL, then we will probably have two "property" columns. One will be a long in-row string (VARCHAR[20000] or something like that); the other will be a MEDIUMTEXT. If the serialized properties fit in-row, we use that; otherwise, we use the TEXT field. That gives us flexibility, while still getting reasonable performance.

Note that, if each Space has its own table, then a Thing's OID is **NOT** enough to find that particular Thing on its own -- it must be prefixed with the Space ID. That's probably fine, but we should keep it in mind as we design the system.

Each entry in Properties is a key-value pair. The key is the *Object ID* of the Property, not its name: OID is unambiguous, which is what we need in a potentially multiple-inheritance world. The value is the value of this Property on this Thing: a Collection Kind wrapper, with the values inside. (The wrapper's serialization should be concise, to keep space requirements down.) We will not be nested objects -- encapsulated anonymous Things are still Things.

The key of the Property can be a dotted pair. In that case, the value is *metadata* about this Value. The first part of the pair is the OID of the Property; the second is the OID of a meta-Property. (We'll see if we actually do anything with this concept, but I want it available just in case.)

Note that Properties are themselves simply Things, and may themselves have arbitrary Properties. These include:

* **Name:** (one Symbol) the display name of this Property.
* **Description:** (optional Text) a brief description of the Property.
* **HelpText:** (optional Text) a full Text that describes the Property in detail.
* **PubliclyEditable:** (one Boolean, default True) if True, this Property shows up in public data-entry displays.
* **AllowHtml:** (one Boolean, default False) if False, key HTML characters in this Property will be entity-encoded to neutralize them. AllowHtml can not be True if PubliclyEditable is: we don't want to allow arbitrary people to fiddle with HTML in someone else's Space.

Spaces are also Things -- they have a record with an empty Thing ID. Again, they can have additional Properties, and the user can manage the display as she likes. If folks come up with useful meta-models, we might allow sharing of Space Models that your Space can inherit from; we'll see if that proves useful.

## History

The History table is a log of all *changes* to the world, to allow users to replay a Space back to a previous state. Each row represents a single discrete change. The columns are more or less:

* Space ID
* Thing ID (null if the operation is on a Space)
* Operation ID
* Operator ID
* Previous State
* Timestamp
* Label

The idea is that, for any given object, we can run through the history backwards to retrieve its previous State.

Operations are a tad subtle. Each row's operation identifies what happened *and* the state of the Thing before that change, if appropriate. So a CreateThing Operation doesn't have a previous State, but an EditThing Operation does. (And so does a DeleteThing Operation.)

In the long run, we'll want to build in a diffing engine, so that Previous State can be a compact diff from the current one. To start with, though, simply recording the previous value will probably suffice.

The "Operator" is the ID of the person who performed this operation -- who made this change? We track that here, fine-grained, instead of keeping the more conventional createdBy/modifiedBy pair in the Things table.

The "Label" is a nullable varchar, and can be more or less any legal string. This is for tagging versions. At any given time, you can say "this is the label for the Space right now". It would allow for release tagging, tracking checkpoints, and that sort of thing. Conventions might arise around this, and we might eventually support them, but I'm inclined to keep this concept simple to start with.