This page is the index list for all of the Features we plan to build. To get onto this list, a Feature must be required by at least one Use Case, preferably at least several. (Eventually, we will move all of this into Querki proper, where it will be vastly easier to track the relationships.)

For now, the list is simply in alphabetical order.

* **Authentication by Email Invite:** The weakest form of authentication is simply by invitation. I can send emails to people through the system with customized URLs; clicking on the URL essentially implies authentication of that email address. This form of Person is fairly weak, and is scoped to the Space when the invitation was sent.

* **Automated Email:** (tied into workflow)

* **Comments:** This will get a document unto itself, because it is so potentially huge a project in the long run. But I am determined that Querki will *gradually* develop a truly state-of-the-art comments system. This *may* eventually get pulled out as a separate product that other sites can use, at which point we will have rebooted CommYou. Remember to start small, get the data structures right from the beginning, and evolve. The first comments can be simple and flat-threaded in UI, but it should move on from there.

* **Community Ratings:**  In socially oriented Apps (where the App defines a community of instances of that App), there are easy mechanisms for finding Things based on their Rating, and getting the average and modality of the Ratings for a given Thing. (For extra credit, the community system would do smart groupings of the statistics, so that I see the ratings skewed towards how it was rated among people whose ratings are similar to mine. That requires some more serious data mining, but is potentially quite powerful.)

* **Creation Date:** For the [[Use Case Blog]], we need to track the creation timestamp of each Thing, probably as a pseudo-Property that can be read and not modified. (We likely also want modification timestamp as a similar Property.) This allows it to be used in QL expressions.

* **CSS:** Any Space should be able to include one or more optional CSS files. There should be a base CSS for the Space; you might also be allowed to have a CSS per Thing, based on the usual Model inheritance. (Implying that CSS is a heritable Property.) CSS can also be inherited from ancestor Apps. There should be a simple default CSS page in System, which all Spaces get if they don't declare otherwise.

* **Email:** This is a powerful and dangerous feature, which will need to be strictly limited to paid members, but is so useful that it must be provided. I can define an email template and a list of Person objects (each of whom has an email address); as an action, I can send that email to those Persons. There must be limits to how much you can do this without getting responses. This is closely related to the Authentication by Email Invite feature.

* **External APIs:** (librarything, event announcement submission)

* **Form Filling:** One of the most common operations of the system, this will evolve gradually over the course of many Use Cases.

* **Giving:** This is from the [[Use Case Restaurant List]]. A friend with an instance of App A can give me an object from it. I receive this as a notification with a pointer to the object, and an optional comment from the friend. If I don't have App A yet, I get offered to install it; if I do, I can accept or reject the offered Thing. 

   Thought of this way, it's vaguely similar to some of the current social games, done in a more useful way. It is a *great* way for an App to go viral. And while the Restaurant List is the initial Use Case, it could potentially apply to almost any public App. (Indeed, it makes it much more useful for me to lift a Space into an App, even if it's just for me and friends.) Any App's Models could be automatically shareable, so any App is automatically somewhat social. That's delightful.

   (An important extension of that: if we allow you to offer Things to people who *don't* yet have Querki, via email address, that becomes a staggeringly great way for Querki itself to go viral. That's dangerous, and we'd have to be careful to prevent it being abused, but the potential is glorious.)

* **Homepage:** Not backed up by a Use Case per se, but necessary in order to enable Notifications, and probably a good idea regardless. As a user, when I log into Querki I get my Home screen. By default, this shows me any Notifications -- it's basically my Inbox -- and a list of my Spaces.

   While I expect most users to leave it alone, it is, of course, customizeable. The layout of my Home screen is simply a Text Property on *me*, referencing a couple of other Properties on me. (Notifications and Spaces.) Advanced users can customize this page to their heart's content, including adding additional Properties on themselves.

* **Images:** Pages need to be able to include Images from the get-go -- this is needed for the [[Use Case Wedding Invitation]]. This implies at least a primitive mechanism for uploading and storing Images in a Space, and a WikiText syntax to show an Image.

* **Links:** A very basic feature, needed for the Wedding App. It should be trivially easy to link from a Text field to another Thing, by Name. This basically means that the most trivial QL expression, \[\[Page Name]], works as expected. (Note that this is a QL expression, *not* a WikiText one.)

* **Mixins:** This has always been part of the plan, that the Space inheritance scheme allows for multiple inheritance. The [[Use Case Whats New]] is the first proper example.

* **Mobile:** Almost more a feature category than a feature, but to keep track of it -- Querki is going to live or die partly on how well it does Mobile. There are many sub-features, such as being able to define mobile-specific UIs, and being able to link directly to a specific Space or specific Form from a widget on a smartphone.

* **Notifications:** (initially for Giving)

* **Ratings:** Many Apps have a concept of wanting to be able to "rate" something, so we may as well build that as an easy-to-use common Type. A Rating is 1-5 stars, as you see in many online applications.

* **RSS:** The RSS Feature is likely encapsulated by the [[Use Case Whats New]] Mixin. Any App or Space that mixes What's New in, automatically defines an RSS feed by doing so. We might eventually make this fancy enough to define *multiple* RSS feeds from a single Space (by having multiple properties that define multiple display templates), but first things first.

* **Sort Order:** Needed for the [[Use Case Blog]], we need a QL function to sort a List by a specified Property.

* **Wiki Page:** One of the things that distinguishes Querki from a database system is that it is *also* a Wiki, to its core. The most basic Model, built into the System, is Page. This has a single PageText Property, which contains all of the textual contents of the page in WikiText.

* **Workflow:** (event workflow)