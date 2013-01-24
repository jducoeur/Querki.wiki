## The Veil of Privacy

Okay, so here's a term I am introducing off the cuff. We'll see if the term sticks, but I think that something like the concept needs to exist.

### The Problem: Mixed Access

Querki is extremely unusual in the way that program and data are mixed together. Everything is a Thing in a Space. This means that, if you have a Space that is only *partly* public, access control becomes complex. The permutations are varied, but two are really significant:

* A mainly public Space that has some private Things in it.
* Conversely, a mainly private Space that has a few public Things (or more likely, public Pages) in it.

Either way, you can't simply say that the Space is public or private -- it is mixed.

The problem with this is QL Expressions. It is normal -- even usual -- for a Page to show a QL expression that includes data from many different Things. So what happens when my public Page includes a QL expression that touches on private Things? This is where the Veil of Privacy comes in.

### High Concept

The point is to keep this as simple as possible, while protecting against easy accidents. It should be easy to say, "Yes, I mean to show this data from private Things" -- but you should have to do so explicitly.

So we will treat access control as a taint when we are processing QL. The QLContext will build up a "veil" -- a description of who is allowed to see the data contained in the expression so far. When we finish building up the expression and get to rendering, if the viewer is not contained within the set of people allowed to see under that veil, they will instead get a simple markup expression that says that there is veiled data here.

As part of the QL expression, you'll be able to "unveil" the data, as a simple QL Stage.

### Veiling and Unveiling

This veil is technically the *intersection* of all of the access controls of the stages.