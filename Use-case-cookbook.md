## Use Case: Cookbook

This is the basic Cookbook app. I will be the guinea pig for it; the theory is that it will replace the existing Waks Family Cookbook. It should be capable of everything in there.

## Analysis

This should probably be an ancestor App of the [[Use Case Cooks]] guild cookbook; think about how that works structurally.

This is the motivating Use Case for several features, including multi-column layout and units of measure. It may be the first Use Case that uses Tagging.

Ideally, this should be able to automatically scale up a recipe, to change the number served. (With caveats that not everything scales perfectly.)

## Features

* **Feature -- Units of Measure:** The system should be smart about units, and understand concepts like Volume, Weight and Time. To scale up a recipe implies that the "number served" is a magic field, linked to certain measures, and it understands that Volume and Weight are implicitly "per n people".

* **Feature -- Tagging:** Although [[Use Case Cooks]] will use Tags far more, this at least wants to be able to tag for things like App/Entree/Dessert, as well as more free-form tags like Pizza or Soup.

* **Feature -- Multi-Column:** Ingredient lists are one of the most obvious places where I really want to be able to render a List in multi-column. This should be implemented in a general way in QL.