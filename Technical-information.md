### What do the tool versions represent?
The first number will get an increase when a new major update has arrived.
The second number is the commit number in the repository, related to
some smaller changes and fixes. For example rearranging the code, new features,
performance optimizations, doing the same thing, but in a more elegant
way and such.

### Does this script store the created queries for later use?
Yes. That way it performs faster statements generation with very little memory consumed.
Statement storage is based on caller name. A good example is `CacheQueryPiece` where
the program tries to retrieve the generated query, without going through the trouble to
concatenate all the fields. For the most expensive function `CacheQueryPiece`, the request
is done using the model, so in the statement it is substituted as an argument provided
to `SQLCacheStmt(<hash>, <stmt>, <arguments>)`. That way the base statement
is stored once and formatted every time it needs to be used.