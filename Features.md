This page is the index list for all of the Features we plan to build. To get onto this list, a Feature must be required by at least one Use Case, preferably at least several. (Eventually, we will move all of this into Querki proper, where it will be vastly easier to track the relationships.)

For now, the list is simply in alphabetical order.

* **CSS:** Any Space should be able to include one or more optional CSS files. There should be a base CSS for the Space; you might also be allowed to have a CSS per Thing, based on the usual Model inheritance. (Implying that CSS is a heritable Property.) CSS can also be inherited from ancestor Apps. There should be a simple default CSS page in System, which all Spaces get if they don't declare otherwise.

* **Images:** Pages need to be able to include Images from the get-go -- this is needed for the [Wedding Invitation](Use-Case-Wedding-Invitation) case. This implies at least a primitive mechanism for uploading and storing Images in a Space, and a WikiText syntax to show an Image.

* **Wiki Page:** One of the things that distinguishes Querki from a database system is that it is *also* a Wiki, to its core. The most basic Model, built into the System, is Page. This has a single PageText Property, which contains all of the textual contents of the page in WikiText.