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

### Is there any feature which can be used to control which log messages can show up and which will not?
You can easily do that by creating settings for the logs. These are nothing more than
text files, where contents are matched to the logs you want to skip. The path that you
must create these files in is located here: `data/trackassembly/trackasmlib_sl<suffix>.txt`
There are the types of logging settings, where the file `<suffix>` matches it with down casing:
  * `skip` (`trackasmlib_slskip.txt`): If a log message is found persisting in this list,
                                   it won't show in the output (a.k.a blacklisted).
                                   This is good when a function is called many times and floods
  * `only` (`trackasmlib_slonly.txt`): All other log messages will be blocked besides the ones
                                   in this list (a.k.a only ones whitelisted)
                                   This is good when you want to see only one single thing

These are [mine](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/trackasmlib_slskip.txt) if you want to take a look at how to create one.

### Why sometimes the tracks do not connect perfectly.
As you all may know the computer has a [finite data representation](https://msdn.microsoft.com/en-us/library/cc953fe1.aspx) inside the memory ( a.k.a. 32 for float and 64 bits for double in some languages long double is 80 or 96 bits ) and cannot multiply, divide, subtract and add without error.
That's why tiny offsets are to be expected when creating a track layout:

[![](http://img.youtube.com/vi/JLrB3mNzrP0/0.jpg)](http://www.youtube.com/watch?v=JLrB3mNzrP0 "")