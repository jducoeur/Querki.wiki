## Use Case: Restaurant List, with Social Recommendations

This is a suggestion from Kate, closely related to Charley's [Wine List](Use-Case-Wine-List) one. It is a Space that keeps track of restaurants and how much I like them, and more importantly of restaurants I want to *try*.

The heart of Kate's point is that this could be a social engine. I can optionally allow my friends to recommend restaurants to me; those get put on to my "To Try" list, including the person who recommended it and optional comments.

## Analysis

The fields are different, but the broad structure and comments are the same as the Wine List, and they should share a common Social Likes Engine App. Doing both of them at once would help us derive a really powerful common App, that can be applied to a zillion different things.

The recommendation side is really interesting from a technical POV. A recommendation is a very focused and weird UI from my friend's Space to my own -- that is, they are invoking it from their Space (where they have the restaurant), but it should create a Thing *or* possibly just a Link in my Space. Getting security for this correct will be paramount, especially because it should be optional whether to allow friends to do this at all, and I might want to only allow a specific list of friends to do so.

## Features

* **Feature - Limited Friend Thing Creation:** That is, a Friend can create a Thing in my Space, from their instance of the same App that I have.