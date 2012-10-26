Okay, let's tackle the great architectural heresy right off the bat. Querki is, at least to start with, highly *stateful*. That is, the user isn't interacting directly with the database most of the time; instead, she is working primarily with an in-memory representation of the data.

## Why?

Part of my response is, "Why not?" While "statelessness" has some real benefits, it has been turned a bit too much into a religion in recent years, and is often a knee-jerk requirement without careful thought. But let's take the question seriously. There are several interlocked reasons why I'm doing things this way.

### There is no such thing as "stateless"

"Stateless" apps usually aren't anything of the sort. Nearly every app has *oodles* of state, ranging from user sessions to history to the information you're trying to serve.

What the shorthand of "stateless" usually means is, "stateless front end". Every web server is an equal peer, able to handle any request with aplomb. There's something very attractive to that, but it's misleading to call that "stateless". What it really means is that you've kicked the state can down the road to the database.

### It's lovely when the database is well-suited to serving all of your state...

... but that's really not the case for Querki. Our data isn't tabular, like a conventional RDBMS wants, but it's also not a bunch of relatively simple, discrete documents like most of the NoSQL databases want. Instead, our data is *hierarchical* and *mapped*, cross-linked in ways that are poorly mapped to any of the major databases.

Mind, that doesn't mean we can't represent that data: storage is fairly easy. But that brings us to the real rub:

### Performance

I want Querki to be lightning-fast; indeed, I think it's necessary for commercial success. Doing all of the (fairly complex) queries that I anticipate for Querki is likely to be just plain *slow* on any of the databases I know, because they just aren't designed for it. Nothing's really designed to handle complex joins across heterogeneous data, and that's essentially what we're doing. The data will be fairly small, but still, I expect very slow response times -- prohibitively slow for some of the interactive features we have designed.

## Write-Through Cache

