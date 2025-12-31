### What is the purpose of the log stream in the first place and why do I need it?
Logging stream is a general feature in every program,
which shows the interpreter/compiler logical path followed
when various conditions are met during the execution.
It is often used to show status and/or output data flow of
an [API](https://en.wikipedia.org/wiki/Application_programming_interface)
function and it represents a bunch of messages that are sent to various
stream outputs ( [console](https://www.computerhope.com/jargon/s/stdout.htm)
or [file](https://en.wikipedia.org/wiki/Log_file) ), displaying the program
current status. It must not affect the logical execution path of the program
or data flow. This means your tracks will be connected the same way with
or without logs enabled.  
***Note: Logging stream will impact the tool performance, so make sure you disable the feature if you do not need to check or debug something out. Only the admin will have access to enable or disable the logging steam control.***

### Which are the variables controlling the logging stream?
***Note: You can also control these values from the utilities admin panel.***  
This is done using the console variables below:
 * `trackassembly_logsmax` This contains the maximum value of the message counter updated
   on every log call. The value is incremented after every message displayed. A proper value for this
 log control variable is `10000` to `30000`, keeping the stream in a reasonable length.  
   ***Note: When you enable the file stream, it tells the logging feature how many message lines to
   output before the log file gets deleted by applying the length control keeping it in reasonable size.***
 * `trackassembly_logfile` This controls whenever the log stream should be printed in
  the console when `0` is written or the stream should go to [`data/trackassembly/trackasmlib_log.txt`][ref-format-log]
  when `1` is written. The value is converted to boolean and cached automatically.

### How to enable the logging stream *for debug purposes*?
 1. Open [the console][ref-en-con] using the `` ` `` under the `ECS` key.
 2. Paste `trackassembly_logsmax 10000` and hit enter to set the maximum log lines in the file
 3. Paste `trackassembly_logfile 1` and hit enter to enable [this log file][ref-format-log] to stream into.
 4. Paste `trackassembly_devmode 1` and hit enter to enable the developer mode
 6. On the server in-game hit `RELOAD` on the world ( def. `R` ) for multiplayer or the `Memory settings` button in the `Utilities` tab
 7. On the client in-game while you are in the menu, shift-right-click the `Memory settings` button in `Utilities` administrator menu
 8. Paste `trackassembly_devmode 0` and hit enter to disable the developer mode

### How to disable the logging stream *for faster execution*?
 1. Open [the console][ref-en-con] using the `` ` `` under the `ECS` key.
 2. Paste `trackassembly_logsmax 0` and hit enter to set the maximum log lines in the file
 3. Paste `trackassembly_logfile 0` and hit enter to disable [this log file][ref-format-log] to stream into.
 4. Paste `trackassembly_devmode 1` and hit enter to enable the developer mode
 6. On the server in-game hit `RELOAD` on the world ( def. `R` ) for multiplayer or the `Memory settings` button in `Utilities` tab
 7. On the client in-game while you are in the menu, shift-right-click the `Memory settings` button in `Utilities` administrator menu
 8. Paste `trackassembly_devmode 0` and hit enter to disable the developer mode

### What will the log stream show when it is enabled?
It will just print a bunch of log messages in [the following format][ref-format-log]:  
`<ID> [<date> <time>] <message_instance> > <tool_name> [<database_mode>] <function_name>: <message>`

### How can the user control which log messages can show up and which will not?
You can easily do that by creating settings for the logs. These are nothing more than  
text files, where contents are matched to the logs you want to skip. The path that you  
must create these files in is located here: [`data/trackassembly/set`][ref-set]`/trackasmlib_sl<suffix>.txt`  
There are the types of logging settings, where the file `<suffix>` matches it with down casing:  
  * `skip` (`trackasmlib_slskip.txt`): If a log message is found persisting in this list,
                                   it won't show in the output (a.k.a blacklisted).
                                   This is good when a function is called many times and floods
  * `only` (`trackasmlib_slonly.txt`): All other log messages will be blocked besides the ones
                                   in this list (a.k.a only ones whitelisted)
                                   This is good when you want to see only one single thing

These are [mine][ref-mine] if you want to take a look at how to create one.

[ref-en-con]: https://steamcommunity.com/sharedfiles/filedetails/?id=627640216
[ref-set]: https://github.com/dvdvideo1234/TrackAssemblyTool/tree/master/data/trackassembly/set
[ref-mine]: https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/set/trackasmlib_slskip.txt
[ref-format-log]: https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/trackasmlib_log.txt
[ref-res-var]: https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/trackassembly/tools/pictures/screenshot.jpg
[ref-screenshot]: https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/trackassembly/tools/pictures/screenshot.jpg
