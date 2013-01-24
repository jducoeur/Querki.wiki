## Use Case: Project Management

This is the most conspicuous bit of dogfooding currently planned. It's fairly big, but also well-suited to Querki: manage all of the Use Cases, Features and Stories in Querki itself.

While there are a lot of Agile Development tools out there, there aren't a lot of great ones, especially if you are neutral on Scrum as I am. Moreover, there aren't many that are specifically *social*, and I want that here. One of the key notions is that members of the community should be able to "vote" for which items they most care about, and our development will be partly driven by those opinions, especially once we have a critical mass of folks involved.

## Analysis

The primary Models are:

* Use Case
* Feature
* Story

These are related to each other many-to-many in all cases -- a Use Case contains a number of Features and Stories; a Feature should preferably apply to a number of Use Cases, and be implemented by many Stories; and a Story may apply to multiple Use Cases and Features. Not clear which direction the relationships run in, but it probably doesn't matter much -- indeed, these things might well best be first-class bidirectional Links.

Each item would have a level of effort associated with it, assigned by the developers. This would be very rough in the case of a Use Case, fairly precise in the case of a Story.

Each item would have associated comments/discussion.

Users can propose new items, by creating objects of that Model. These do *not* immediately become visible; they must be vetted by development staff, and effort estimates assigned to them.

Each user gets a pool of "votes" (say, 5 or 10 per user), indicating which of these items they are most interested in. We can tally those to see what's most popular. (To start with, we might well not bother limiting the voting pool, and it might not be worth worrying about at all -- it might be easier to just let folks Like anything they like.)

The developers can easily see the current state of the votes, probably with some aging applied; new votes should likely "weigh" a little more than older ones. Lists are probably often sorted by newness, not just popularity, to help mitigate against Like being self-reinforcing.

Votes are probably a specialized form of Link? Semantically, they are Links between a Person and a Thing. That said, it may be easiest to simply implement them as trivial object

This Use Case is likely to introduce some interesting requirements in terms of access control, because it is mostly but not entirely public. We're going to want to be able to manage projects and concepts that are *not* entirely public there. So we will need to introduce the Veil of Privacy and get that right.

## Features

* **Feature -- Like:** Users will be able to Like any Use Case, Feature or Story. We can easily see summaries of how many people have Liked given items. The system tracks which items each User has Liked.

* **Feature -- Userlinks:** I believe there is a general concept trying to break out here, of a datatype that links Users to Things with some sort of value. Like is a special case of this. It is similar to ordinary Links (probably), but deals with the special problem that Users exist outside the Space itself.

* **Feature -- Veil of Privacy:** This Space will be mainly Public, but with the ability to have Company-Private Things of pretty much every sort. This will require an easy way to mark something as public or not. It will require being able to filter a query based on the access control of the viewer. And it will require that we introduce the Veil, so that unfiltered queries automatically wind up veiled if somebody makes a mistake.