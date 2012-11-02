## Use Case: SCA Packing Lists

From Rosina on LiveJournal:

> So, one of the Small Data projects I have is SCA packing lists. No one packing list works for all events, because daytripping, hotel/crashing, cabin camping, tent camping, and Pennsic all have different lists of things that need to go. After continually forgetting certain items, I did at one point start a Microsoft Access database, but never kept up with it. For one thing, I started it when Greg and I started going to events together, and that caused my needs to change significantly. Our packing has been pretty stable for the last couple of years, so it's time for me to start the project again.

That makes good sense, and in simple form it's fairly trivial. But it does raise the interesting question -- how could we build something more modular?

## Analysis

My gut reaction was to do this with Mix-Ins, but then I realized that was silly:

> Actually, I'm over-thinking this -- Mix-Ins just over-complicate it. Instead, you could do it with trivial Querki operations, like this.

> Your Packing Space is mainly an inventory of your SCA stuff, with one Thing per item. These Things have the basic useful info: Name, Location, Number, possibly a photo if that's helpful.

> Then you have several Things which are Sets of the items for particular categories of event. The Camping Set would include Tent, Ropes, Camp Stove. The Feast Set would include Napkins, Plates, Goblets. The Court Set would include Cushions, Handwork, and so on. (These are pointers to the actual Things, and overlap would be allowed, which is why we use Sets.)

> Finally, for each event you create a trivial page that concatenates the Sets you want and turns them into a checklist.

> Still kind of interesting technically: it's finally a motivation for me to implement Sets (which are more correct than Lists in this case), and it'll be interesting to figure out how to make it trivial to set up an event page.

## Features

* **Feature -- Sets:** This is, finally, a Use Case for Sets. We want each "facet" to contain a Set, and we want to allow those Sets to overlap with proper Set logic when they get combined.