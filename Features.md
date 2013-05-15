This page is the index list for all of the Features we plan to build. To get onto this list, a Feature must be required by at least one Use Case, preferably at least several. (Eventually, we will move all of this into Querki proper, where it will be vastly easier to track the relationships.)

For now, the list is simply in alphabetical order.

* **Authentication by Email Invite:** The weakest form of authentication is simply by invitation. I can send emails to people through the system with customized URLs; clicking on the URL essentially implies authentication of that email address. This form of Person is fairly weak, and is scoped to the Space when the invitation was sent.

* **Automated Emails/Notifications:** A subfeature of Workflow, really. One thing you can do in a workflow is cause Emails and Notifications to be sent out, using a specified template. As usual with emails, this needs to be carefully managed, to prevent abuse.

* **Bookmarks:** Suggested by Schuldy in the context of Tags, but turns out to be key for [[Use Case Blog]]. Often, what I want isn't to see what *other* people have tagged a thing; instead, I want to be able to assign my own private tags, using my own categorization, to keep track of stuff.

   This isn't trivial to implement, since these private tags probably don't want to be Space-scoped. Instead, we would need a separate table of these, indexed by user, with a bag associating tags with Things. For each Thing, we would need to record the full info -- SpaceId, ThingId *and* stuff like Name and/or DisplayName, along with optional commentary about the Thing.

   It might be best to think of this as a "favorites" feature, or "bookmarks". That is nicely distinguished from Tags, and expresses the intent. This is sort of like an internal version of Diigo, and that might inspire some functionality.

   In the Blog case, we will use this very literally as Bookmarks. We have a single-valued Property that says what the most recent Entry we've read is. (Set automatically by default, but the user can specific a particular Entry.) When the user comes back, we use the Parameterized Pages feature to display the entry in oldest-first order from there, to make it easier to catch up with the blog.

* **Comments:** This will get a document unto itself, because it is so potentially huge a project in the long run. But I am determined that Querki will *gradually* develop a truly state-of-the-art comments system. This *may* eventually get pulled out as a separate product that other sites can use, at which point we will have rebooted CommYou. Remember to start small, get the data structures right from the beginning, and evolve. The first comments can be simple and flat-threaded in UI, but it should move on from there.

* **Community Ratings:**  In socially oriented Apps (where the App defines a community of instances of that App), there are easy mechanisms for finding Things based on their Rating, and getting the average and modality of the Ratings for a given Thing. (For extra credit, the community system would do smart groupings of the statistics, so that I see the ratings skewed towards how it was rated among people whose ratings are similar to mine. That requires some more serious data mining, but is potentially quite powerful.)

* **Complexity:** This is the first use and motivating case for the Preferences Feature. Complexity is intended to be a very simple, one-dimensional way to turn large blocks of features on or off. Basically, it is a statement by the user of what level of complexity they want from Querki. It has three levels as currently envisioned; each level is a superset of the one above it.

   Complexity **Easy** is the iPod-ified version of Querki. It is intended for the purely non-technical user: it will be the default when you sign up, and I expect that well over half of all users will never change it. In Easy, only the most essential Things and Properties are shown to the user. It is designed for people who are mostly using Apps, and creating very simple Spaces. It should be **very** minimal.

   Complexity **Standard** adds a bunch more features. The target user here is someone who isn't a programmer per se, but who has enough rigor of thought for it, and who might want to make use of the fancier stuff. You should be able to build an ordinary but decently thorough App in Standard.

   Complexity **Advanced** is the full system, showing absolutely everything. I will work in Advanced, as will other serious programmers. It gives you all of the power, at the cost of a lot more to wade through.

   We should probably have the ability to break out to a higher level ad hoc in appropriate places. For example, the main use of Complexity is to filter which Properties show up when you are creating a Model -- each Property will be marked with its Complexity. If I am in Easy, there should be a small-print way to display the Standard and Advanced Properties.

   Apps should be encouraged to use Complexity themselves -- my current theory is that this will be a guiding principle for Querki, and all complicated Apps should use Complexity to help users find their sweet spot.

* **Creation Date:** For the [[Use Case Blog]], we need to track the creation timestamp of each Thing, probably as a pseudo-Property that can be read and not modified. (We likely also want modification timestamp as a similar Property.) This allows it to be used in QL expressions.

* **Crowdsourcing:** This is a grab-bag Feature Area for the [[Use Case Crowdsourcing]]. I expect that to turn into a fair number of Features and Stories.

* **CSS:** Any Space should be able to include one or more optional CSS files. There should be a base CSS for the Space; you might also be allowed to have a CSS per Thing, based on the usual Model inheritance. (Implying that CSS is a heritable Property.) CSS can also be inherited from ancestor Apps. There should be a simple default CSS page in System, which all Spaces get if they don't declare otherwise.

* **Curation:** This is essentially moderation at the Thing level, and is particularly for [[Use Case Crowdsourcing]]. The notion is that, if I have a community-maintained Space that people can add Things to, it *must* be moderated in one way or another. We should take this seriously, and learn from the existing conversation-moderation systems (as well as the ideas of CommYou) -- the problem is extremely similar to moderation of discussions.

   See the Use Case for more ideas.

* **Email:** This is a powerful and dangerous feature, which will need to be strictly limited to paid members, but is so useful that it must be provided. I can define an email template and a list of Person objects (each of whom has an email address); as an action, I can send that email to those Persons. There must be limits to how much you can do this without getting responses. This is closely related to the Authentication by Email Invite feature.

* **Embedded External Pages:** This is motivated by the [[Use Case Period Games Page]]. Basically, if we have a Space that is largely a list of external links, we want to be able to display those links inside of an iframed Querki shell, so that Querki can easily be used to discuss the external page.

   The external URL should be *extremely* obvious, and it should be simple to copy that URL, and to navigate to the un-framed page. Let's play nice with the people we are linking to. And we'll need to be careful about any potential legal issues here.

   Are there any security issues involved here? There aren't any obvious ones, but pay attention for, eg, any cookie-theft risks or anything like that.

* **Export:** Not required by any Use Case, but likely to be demanded by users -- as a user, I should be able to Export the contents of any Space of mine, quickly and easily. This will help give people confidence that they own their data, which should in turn help drive acceptance of Querki.

   Export is almost trivially easy, provided that we do the exporting in JSON format. Folks are likely to be fine with that, and since it is the native internal format, it should be a matter of hours to implement the feature.

   From a UI perspective, Export will initially hang off of the Space's page. It should likely be behind a menu somewhere, since I don't expect folks to do it very often.

* **External APIs:** This has been repeatedly suggested, and is potentially vague and fluffy, but I'm starting to see some good Use Cases. The general concept is that, given an external API (probably just well-formed Web Services to begin with), I can get a UI that lets me design interactions with that API.

   The [[Use Case Event Workflow]] is a fine one. If, say, the East Kingdom website has a Web Service for submitting event announcements (which I suspect it doesn't, but for the sake of argument), it would be great if the Event App could do that automatically. So I'd like to be able to say "build me an Interface", give it the URL, get a form that shows me what I can submit and get back, create a Thing from that, and build my workflow to feed things into that.

   Another example that I do *not* plan to do is the Book List. I'm not planning on implementing this because I really like LibraryThing and don't want to compete with it, but the way they do book entry is excellent: you can just feed in some info, tell it what data sources to query, and it lets you enter a book from that. So in our case, I would (say) give the URL for the Library of Congress Web Service; create a Thing that represents that; and I'd build a UI that takes a search string, feeds it into that, and displays the results. (This might be worth building as an example, even if we don't build the app.)

* **Form Filling:** One of the most common operations of the system, this will evolve gradually over the course of many Use Cases.

* **Geocoding**: Best motivated by [[Use Case Site Book]]. This is a lat/long datatype, probably called Location, specifically compatible with Google Maps. We want to be able to have a geocode Property on a Model; when you create a new Thing from that Model, and you are on the Querki smartphone app, it asks whether to attach your current location to the entry.

   Similarly, you should be able to fill the geocode from a location chosen in a Google Maps interface, or something like that.

   You should be able to display a set of Things on Google Maps, based on their Locations -- "show me all of the Sites in the following area".

   Internally, the most important operator for Geocoding is the Near() method. I should be able to take a geocode or a Thing with a Location property, and say "what in this Space is Near this Location?". This will return a list of Things that are near here, sorted by distance. You should probably be able to restrict the query to a specific Model, and limit the distance away to look.

* **Giving:** This is from the [[Use Case Restaurant List]]. A friend with an instance of App A can give me an object from it. I receive this as a notification with a pointer to the object, and an optional comment from the friend. If I don't have App A yet, I get offered to install it; if I do, I can accept or reject the offered Thing. 

   Thought of this way, it's vaguely similar to some of the current social games, done in a more useful way. It is a *great* way for an App to go viral. And while the Restaurant List is the initial Use Case, it could potentially apply to almost any public App. (Indeed, it makes it much more useful for me to lift a Space into an App, even if it's just for me and friends.) Any App's Models could be automatically shareable, so any App is automatically somewhat social. That's delightful.

   (An important extension of that: if we allow you to offer Things to people who *don't* yet have Querki, via email address, that becomes a staggeringly great way for Querki itself to go viral. That's dangerous, and we'd have to be careful to prevent it being abused, but the potential is glorious.)

* **Homepage:** Not backed up by a Use Case per se, but necessary in order to enable Notifications, and probably a good idea regardless. As a user, when I log into Querki I get my Home screen. By default, this shows me any Notifications -- it's basically my Inbox -- and a list of my Spaces.

   While I expect most users to leave it alone, it is, of course, customizeable. The layout of my Home screen is simply a Text Property on *me*, referencing a couple of other Properties on me. (Notifications and Spaces.) Advanced users can customize this page to their heart's content, including adding additional Properties on themselves.

* **Images:** Pages need to be able to include Images from the get-go -- this is needed for the [[Use Case Wedding Invitation]]. This implies at least a primitive mechanism for uploading and storing Images in a Space, and a WikiText syntax to show an Image.

   The more interesting and powerful application of this Feature comes in [[Use Case Inventory]]. For that, we need a first-class Photo Type, so that I can have a Property of type List[Photo]. Upload needs to be easy, and it should be trivial to display thumbnails of each photo from a QL expression. (Note that thumbnails are essential early on.)

   This really gets stressed in [[Use Case Crafts Gallery]], where Images are the front-and-center *point* of the thing.

   From a business perspective, we will need to closely monitor how expensive it is to store photos. They could easily swamp the rest of our storage, so free accounts will need to get a very limited amount of photo space.

* **Like:** Probably useful for the [[Use Case Projects]], this is a simple mechanism for being able to say you "Like" something. Probably shows as a thumbs-up, like so many other places. Might have an optional "dislike" variant also available. Requires the Userlinks Feature in order to implement this, I believe.

* **Links:** A very basic feature, needed for the Wedding App. It should be trivially easy to link from a Text field to another Thing, by Name. This basically means that the most trivial QL expression, \[\[Page Name]], works as expected. (Note that this is a QL expression, *not* a WikiText one.)

* **Mixins:** This has always been part of the plan, that the Space inheritance scheme allows for multiple inheritance. The [[Use Case Whats New]] is the first proper example.

* **Mobile:** Almost more a feature category than a feature, but to keep track of it -- Querki is going to live or die partly on how well it does Mobile. There are many sub-features, such as being able to define mobile-specific UIs, and being able to link directly to a specific Space or specific Form from a widget on a smartphone.

* **Multi-Column:** Motivated by the [[Use Case Cookbook]] but generally applicable -- I want to be able to render a List of Things as a multi-column section. This should be handled as a QL phase, probably *after* you format your list into Wikitext -- you then feed it into "columns(2)" or something like that.

   Not entirely clear how this would work -- see [this article](http://www.alistapart.com/articles/multicolumnlists/) for some hacks -- but likely it wants to use [CSS3 multicolumn](http://www.alistapart.com/articles/css3multicolumn/). See [this page](http://jsfiddle.net/hwzpy/) for various workarounds and an illustration of how we probably have to tackle it. The short version is that you wrap the list in a div whose CSS specifies four properties -- -webkit-column-count, -moz-column-count, -o-column-count and column-count -- to cope with different browsers.

* **Notifications:** This is motivated by the Giving Feature, and will be displayed in the Homepage one. The core notion, though, is that we will need a decent Notification system. This probably can and should be built in more or less native Querki. The Notification Model is defined in System, and is essentially an internal email: it contains a recipient Person, a Read flag, a Subject and a Text. Internal system events can generate Notifications, and they can likely also be sent by App Workflows (within limits). They are specifically generate when you Give a Thing.

* **Parameterized Pages:** Needed to make [[Use Case Blog]] really hum. The notion is that a page (a Thing, that is) can specify one or more runtime parameters, that feed into its display. These are essentially pseudo-Properties that don't exist until the Thing is displayed.

   The parameters should be specified in at least two different ways. First, I should be able to specify them in the URL, probably as query parameters in the URL. Each would be "name=value", where the name is a ThingId of the Property in question (either by Name or OID), and the value is the user-format value to use. This allows us to specify embeddable links that give particular parameters. In the Blog case, this combines with Bookmarks, letting us track the most recent entry read, and passing that as a parameter so that we can show everything after that.

   Second, the page should be able to ask for the parameter before displaying. This can be optional if the parameter is. This lets us handle the "Display from Date" case, where we ask the user when to begin the display, and show everything after that.

   This is very likely a powerful feature for building complex, interesting Spaces. I doubt I've even begun to understand the implications, but it is worth building right and seeing what folks do with it.

* **Photographs:** Related to Images, but specifically with a connotation of being able to snap a picture while entering a new record on a phone, and have that picture automatically uploaded and associated with the record. Very powerful feature, likely to be useful in many Apps. Current likely examples include [[Use Case Inventory]] (to take a picture of an item as you inventory it); [[Use Case Cooks]], where we like to take a picture of a newly-reconstructed dish to associate with the recipe; and [[Use Case Site Book]], where we want to be able to add photos about a Site to its record. 

   Note that the latter example is very much about annotating an *existing* record with a picture, probably even more than creating a new one. (I would guess that we will typically include a picture or two with a new record, but add many more in a formal site walk-through later.)

   Note that these cases will often generate quite a number of pictures for a Space, so we should strongly encourage careful use of resolution, to keep the disk space requirements within reason. For most of these use cases, we only need web resolution, not multi-megapixel.

* **Preferences:** A Preference is a special sort of Property, although the special-ness may be defined mainly by context.

   What makes a Preference interesting is the way that its inheritance hierarchy works. Preferences are primarily defined on a *Person*, and System-wide Preferences are stored in the relationship table between the System Space and Persons. That can be overridden or defined on a particular Space, and that can be further overridden on a particular Thing. (The Apps of the current Space probably also factor in there somewhere.)

   The initial use for Preferences is the Complexity Feature. But we should write the mechanism in a general way, so that Querki and its Apps can easily define user-settable preferences.

* **Querki Panel:** Motivated by [[Use Case Wish List]], this is actually an *external* feature. It is a piece of Javascript that other sites can use (by adding a small button with parameters) that slides a narrow Querki window over the other site. The site specifies an App, Thing and other parameters that lets Querki display a page or form, with fields pre-populated by the site. This way, external sites can easily work with Querki to make information available, and to pass info into Querki quickly and easily, so long as the user agrees.

   Security is a potential issue here, so it needs to be handled carefully. But done right, this is hugely powerful as an integration point.

* **Ratings:** Many Apps have a concept of wanting to be able to "rate" something, so we may as well build that as an easy-to-use common Type. A Rating is 1-5 stars, as you see in many online applications.

* **RSS:** The RSS Feature is likely encapsulated by the [[Use Case Whats New]] Mixin. Any App or Space that mixes What's New in, automatically defines an RSS feed by doing so. We might eventually make this fancy enough to define *multiple* RSS feeds from a single Space (by having multiple properties that define multiple display templates), but first things first.

* **Scriptlets:** Inspired by the [[Use Case Cookbook]], but likely very broadly applicable: Apps should be able to define scriptlet buttons/bookmarks. As a user of the App, with my own Space, I can choose to install the scriptlet. When I'm on a page and I press the button, the basic elements of the page get fed to the scriptlet as parameters. Most often, I expect this to be used to populate new entries, but I could also see, eg, looking up info about this page.

* **Sets:** In other words, instead of only having ordered Lists, we should also have a Set Collection Type. It looks like they're a bit of an edge case -- Lists are more useful most of the time -- but Sets are proper for cases where we want to combine potentially-overlapping groups. See [[Use Case SCA Packing List]] for a good, simple motivating example where we clearly want Sets instead of Lists.

* **Sort Order:** Needed for the [[Use Case Blog]], we need a QL function to sort a List by a specified Property.

* **Tagging:** Technically a data type, but an unusual and powerful one. Tags are going to be a broadly applied concept, and we need to get them right.

   Tags should be arbitrarily hierarchical -- you can have whatever levels you desire.

   Tags are usually done as Set[Tag], and the UI should probably be optimized for that. It is not clear that you ever want a singleton Tag. talvinamarich suggests a possible way of thinking about this is that it is a TagSet where you can set a meta-property of the number of Tags allowed in it. (Which could sometimes be 1.) That has the nice quality that I can add it to TagSet after the fact.

   Tags are associated with a specific Property. You can have multiple Tag properties in a Thing, but the overall tag cloud is joined within the Space -- that is, we don't keep the values distinct by Property.

   Each Tag is conceptually a Thing. We don't necessarily create a real Thing, but each Tag is clickable, and by default it displays a list of the Things that use that Tag. You can edit that page, which reifies the Tag as a Thing and lets you add additional information about it.

   dsrtao suggests that we will want a Tag Merge operation. This is probably correct: the curator of a public Space will periodically need to clean up the tags to make them more consistent. Think about how to implement this functionality, keeping in mind that raw Tag Merge isn't really the goal -- Tag Management is. So we're probably talking about a Space-wide UI that gives you a broad view of its Tags, and lets you rename them relatively easily.

* **Test Mode:** More a functional requirement than a Use Case driven one; we'll see when we add it. The notion is that development frequently requires being able to "kick the tires". So I want to be able to use my Space in a "test mode" (possibly "development mode"). This creates a transient shadow copy of the Space State. While I'm in Test Mode, any changes I make to *structure* -- the Models and Properties -- get recorded in both the real state and the shadow, but creating and editing *Things* only gets recorded in the shadow.

   When I exit Test Mode, the shadow gets discarded. Ideally, the user gets a sanity-check of, "The following changes will be discarded" first.

   While in Test Mode, there should be a strong visual indicator -- a red background or some such -- and each page should have a clear header of, "Changes to this Thing will/won't be recorded". The user should be able to change that flag on an ad-hoc basis, since the boundary between structure and data is fuzzy.

   We might conceivably also want to have a more-extreme "Experiment Mode", where *all* changes are discarded. This would allow you to play around in a Sandbox that is explicitly temporary. Let's see if there is desire for this. (Of course, *I* might want that, but we'll see.)

* **Units of Measure:** The initial example for this is [[Use Case Watch Inventory]], with its funny little "lignes" unit.

   The general concept, though, is that Querki should be measurement-smart. By and large, it should understand concepts like Length, Volume and Weight natively, and have an extensible mechanism for describing them in various units. A Unit says what type of unit it is, and how it relates to at least one other unit of the same type; this should always be eventually traceable back to Metric. The system should provide tools for automatic conversion of measurements, probably user-controllable. (The Ailish "I prefer to see things in Metric" example.) Users should be grouped into Systems (Metric, English, Ancient Arabic, etc). Ideally, the system should understand that some Unit Types are based on others -- for instance, Speed is Distance/Time. If a Property is for a particular Type, you should be able to declare the default Unit to use. (Meters, Teaspoons, Hours.) 

   The system needs to be flexible enough to understand that something is *optionally* Typed -- the Ingredient example is canonical here, where there may be no Type, or Volume, or Weight. We need to be able to cope with serious inconsistency, since, eg, Flour is measured by Weight *or* Volume.

* **Userlinks:** This is a generally-needed concept, which will show up early to implement the Like Feature for [[Use Case Projects]]. The heart of the problem is that Users exist outside of a Space, so there is no straightforward way to create a Link from a User to a Thing. So we should add some fairly specialized machinery that lets a Thing, in create/edit modes, defines Links from the *current* User to itself. These Links have an underlying Type (potentially a complex Type), which represents the metadata of the Link.

   So for example, the Like Feature is implemented as a Userlink with an underlying YesNo type. When you click on the thumbs-up, it creates a Userlink thing from the current User to the Thing showing the thumb, with a Yes; if you click on thumbs-down, that becomes a No. Similarly, a Rating has an underlying Int type, restricted to 0-5.

   This might well be implemented as a separate Table for each Space, for efficiency. Each User gets a record in the table, indexed by User ID; we load that record when the User makes queries into the Space. That has some nice benefits, but does raise the question of how we aggregate these records; it may not be worth it.

   Userlinks are rather like Things, but probably shouldn't count towards anybody's quota -- that will just piss folks off.

* **Veil of Privacy:** A key feature for semi-public Spaces such as [[Use Case Projects]]. See [[Veil of Privacy]] for details.

* **Views:** Particularly for [[Use Case Crowdsourcing]], but generally valuable for any case where I am inheriting from an App that contains Things as well as structure. I should be able to define Views on those Things -- likely a default View as well as others.

   A View probably consists of a reasonably quantitative Property -- a YesNo, a Rating, something like that -- and a Filter that runs over that. Every time I look at my Space, the Filter runs on top of my queries, so I see a limited version of it. In the case of personal Views, that should be explicit, visible and changeable; in the case of a curated Crowdsourced App, it might be automatic.

   Note that this feature is probably visible even for private Spaces. For example, in my Road Music database, I might want to set a View so that I only see tracks that are four stars or better. Traditionally, we do this with explicit QL expressions on a page, but the ability to turn a QL expression into a View is potentially *very* powerful.

* **Wiki Page:** One of the things that distinguishes Querki from a database system is that it is *also* a Wiki, to its core. The most basic Model, built into the System, is Page. This has a single PageText Property, which contains all of the textual contents of the page in WikiText. We might use [Pegdown](https://github.com/sirthias/pegdown) as the underlying language, since that seems nicely powerful.

* **Workflow:** Initially for the [[Use Case Event Workflow]], but likely to be generally useful. We will need *simple* workflow capabilities -- basically gates and events. In the Event case, this means that, for example, sending the Event Announcement is gated on all the necessary fields being filled, and the Seneschal giving approval. When a set of criteria are satisfied, it triggers an event (probably a QL script). Events likely are one-time by default, but might potentially want to be repeatable.

   This one is incredibly dangerous simply because it is a bloody morass; I know from much experience how long one can spend building a workflow engine. So we'll need to keep it simple and concrete, focused on the problems before us, and iterating to make it more powerful.

## Other Miscellaneous Features

These are features that are not *demanded* by any particular Use Case, but which have come up in conversation and are intriguing enough to track for maybe getting implemented sometime.

* **iCal:** Suggested by metageek in the context of the [[Use Case Wedding]] and it being rather eVite-like -- we could take appropriate fields in the data, build an iCal object, and expose that in the UI. Essentially, a quick way to have an "Add to Google Calendar" button based on your data. Probably fairly easy to do, and useful for any scheduling-oriented App.