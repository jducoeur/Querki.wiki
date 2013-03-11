## The Purpose of QText

Each Thing in Querki, pretty much by definition, has one or more display-text properties. There is always a property named Display Text, which is what gets shown when you show this Thing by itself in a browser. There will also be context-specific properties like Mobile Text, as well as any other Text properties that the user wants to add.

These properties are all of type Text or Large Text (which are more or less the same thing); this type is internally referred to as QLText (with an L). That is, they are text that may optionally contain QL expressions. When we render these things, we begin by evaluating all of the QL expressions. But that is only half the process -- once we are done evaluating, the output of that is QText.

## QText and Markdown

QText is a "wikitext" language, semantically similar to HTML but with a highly simplified syntax. The idea is that it should be easier for end users to write and read than HTML is.

To that end, QText is adapted from [Markdown](http://daringfireball.net/projects/markdown/), one of the more popular and sensible wikitext languages. Markdown's explicit point is to provide a syntax that makes intuitive sense when you read it. We've tried to continue that approach.

## QText and HTML

That said, we have an additional goal that Markdown does not. Markdown is intended to *supplement* HTML -- you can always break out to explicit HTML for the hard stuff. QText, by contrast, is intended to largely *replace* HTML within the context of Querki.

That isn't so much because of HTML itself as because of Javascript. For security reasons, we are initially forbidding Javascript inside Querki Spaces. We may well soften that line later, using technologies like Caja to insulate the user from the risks, but we expect Javascript to generally not be common. It is rather complex to thoroughly prevent Javascript, though. The safest and easiest way is to neutralize all <'s and &'s, which means no HTML.

## QText Extensions

That being the case, we will be steadily extending QText, to cover more and more of the interesting functionality of HTML. We will be following two guiding principles there, along the lines of Markdown

* As far as possible, the syntax should be intuitive and obvious.
* The syntax should not conflict with other common ways that folks are likely to type.

We will take our inspirations from various sources, including the [extended MultiMarkdown language](http://fletcherpenney.net/multimarkdown/), which has some useful ideas in it. But we are explicitly thinking of this as a language focused on Querki's requirements, and we aren't going to worry too much about sticking to any one model.

