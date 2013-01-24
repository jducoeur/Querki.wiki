## The Veil of Privacy

Okay, so here's a term I am introducing off the cuff. We'll see if the term sticks, but I think that something like the concept needs to exist.

### The Problem: Mixed Access

Querki is extremely unusual in the way that program and data are mixed together. Everything is a Thing in a Space. This means that, if you have a Space that is only *partly* public, access control becomes complex. The permutations are varied, but two are really significant:

* A mainly public Space that has some private Things in it.
* Conversely, a mainly private Space that has a few public Things (or more likely, public Pages) in it.

Either way, you can't simply say that the Space is public or private -- it is mixed.

The problem with this is QL Expressions. It is normal -- even usual -- for a Page to show a QL expression that includes data from many different Things. So what happens when my public Page includes a QL expression that touches on private Things? This is where the Veil of Privacy comes in.

### High Concept

The point is to keep this as simple as possible, while protecting against easy accidents. It should be easy to say, "Yes, I mean to show this data from private Things" -- but you should have to do so explicitly. We need to err on the side of preventing viewers from being able to see Things they shouldn't.

So we will treat access control as a taint when we are processing QL. The QLContext will build up a "veil" -- a description of who is allowed to see the data contained in the expression so far. When we finish building up the expression and get to rendering, if the viewer is not contained within the set of people allowed to see under that veil, they will instead get a simple markup expression that says that there is veiled data here. The veil will be conservative: the more data is potentially disclosed, the more restrictive the veil will get. (In a complex Space, you could easily get to the point where nobody except the Owner is allowed to see the expression.)

As part of the QL expression, you'll be able to "unveil" the data, as a simple QL Stage.

### Veiling and Unveiling

While the simple case is just public/private, in reality a Space will often have more complex access control, where the privacy is to a specific list of people. Worse, we should think in terms of different sets of people being able to see different parts of the data.

So the veil is technically the *intersection* of all of the access controls of the stages. That is, say I am including Things A, B and C in my List of results being built up. A can be seen by persons X and Y; B can be seen by Y and Z; and C can be seen by anybody (public). The total veil can only be seen by Y -- if anybody else looks at this page, they will be shown only the Veil.

It should be easy but deliberate to open the access. If I add "-> _unveil" to my QL Phrase, that makes the data public. Precisely speaking, _unveil adds the *union* of the specified people to the Veil. By default, _unveil means public -- it makes the total Veil the union of the previous Veil and the public, which is everybody. In the medium term, _unveil will take as a parameter the list of people or groups for this to be unveiled to, so you can unveil only to particular people.

I believe that this approach provides a good balance of safety and ease of use. It takes only a moment to unveil some data that you want to show, but you do have to say so clearly.

### _filterByViewer

The other side of this equation is making it easy for a query to only include Things that the viewer can see.

Say for example we are in [[Use Case Projects]]. Some Stories are public; some are company-private. I want a page that displays all of the stories that *you*, the Viewer, are allowed to see. This doesn't want to be unveiled; instead, it wants to be *filtered*.

The answer here would seem to be a Method that operates on Lists of Links. The _filterByViewer method takes a List of Links, and returns that list with all Things stripped out that the current viewer isn't permitted to see. The resulting Veil should, therefore, allow that user to see the results without problems.

This isn't a perfect solution -- for example, it doesn't protect you from building up a Wikitext with illegal data explicitly. But that case should be Veil-blocked anyway. What this does do is make it extremely easy to build up the right data set for the current viewer, so long as you put the filter in the right places.

### Querki Explorer

QE should be smart about veiling. If I am building a Page using QE, it should look at the QL expressions contained therein, and whether their Veils match the access level of the Page itself. If the Veils are tighter than the Page, it should suggest that the expressions should either be unveiled or filtered, and should clearly explain what each of those concepts would do. A little handholding here should go a long ways towards helping users gets their privacy requirements right.

### Auto-Filtering

On some reflection, it seems like _filterByViewer is such a good answer for so many cases that it should probably be the default. That way, a naive Space builder will *generally* at worst wind up showing less information than they intend, rather than giving away stuff accidentally. And probably for most Apps, it's the right answer anyway.

So: Property._apply() will automatically apply _filterByViewer, so only appropriate information will go into the pipeline in the first place. If you *don't* want that behaviour, you will need to call Property.unfiltered() instead; this will return *all* values of the property, and veiling will come into effect -- you will then need to also call either _unveil or _filterByViewer later in the pipeline to get unveiled results.