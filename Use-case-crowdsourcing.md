## Use Case: Crowdsourcing

This is essentially a meta-Use-Case -- the conceptual basis for [[Use Case Wine List]], [[Use Case Restaurant List]], [[Use Case Poker]] and many others.

The high concept is that many Apps are best thought of as collaboratively managed databases -- crowdsourced, in the current jargon. In these cases, the lines between App and Space are a bit fuzzier than normal: instead of the structure all being in the App and the data all being in individual Spaces, we really want most of the data to be in a communal, shared Space, with individual Spaces used as a customized window into that.

Since I expect this concept to be common and powerful, we should think carefully about how to make it as easy as possible.

## Analysis

This is, plain and simply, likely to be Querki's killer app. If we can make it easy to build crowdsourced databases, folks are likely to flock to them.

Structurally, I believe these things will typically have *three* levels. First, there is the root App, which as usual is all about the structure. Then there is the communal Space, where most of the records live. Finally, each user gets their own Space as usual, but frequently with very little customization or data.

The trick here is to think carefully about curating policy. We can't allow the shared database to simply sit, uncurated, or it will become a spam magnet. So the app owner will be required to curate the data.

That said, we can offer several curating techniques. These will include "active curating" (each new record must be reviewed before it is approved) and "passive curating" (records can be displayed immediately, but will be presented to the curators, who can then remove them). We should encourage the App owner to build a community of curators, and have new records doled out to curators in some more or less reasonable way. (Ideally, based on how responsive each curator is, and how much they say they want to take on.) Curation requests likely should be considered a queue, where a curator simply gets told that there are new requests, and they can pull records off of that queue when they choose to do so.