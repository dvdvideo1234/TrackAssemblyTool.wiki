### What is the purpose of the log stream?
In the first place and why do I need it ?
Logging stream is a general feature in every program,
which shows the interpreter/compiler logical path followed
when various conditions are met during the execution.
It is often used to show status and/or output data flow of
an [API](https://en.wikipedia.org/wiki/Application_programming_interface)
function and it represents a bunch of messages that are sent to various
stream outputs ( [console](https://www.computerhope.com/jargon/s/stdout.htm)
or [file](https://en.wikipedia.org/wiki/Log_file) ), displaying the program
current status. This must not affect the logical execution path of the program
or the data flow. This means your tracks will be connected the same way with
or without logs enabled. Logging stream will just impact the tool performance,
so make sure you disable the feature if you do not need to check or debug something out.

### Which are the variables controlling the logging stream?
This is done using the console variables below:
 * `trackassembly_logsmax` This contains the maximum value of the message counter updated
on every log call. *Note: When you enable file stream, tells the logging
  stream how may message lines to output before the log file gets deleted.*
  A proper value for this control variable is `10000` to `30000`
 * `trackassembly_logfile` This controls whenever the log should be printed in
  the console when `0` is written or the stream should go to [`data/trackassembly/trackasmlib_log.txt`](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/trackasmlib_log.txt)
  when `1` is written. The value is converted to boolean a cached automatically.

### How to enable the logging stream *for debug purposes*?
 1. Open the console using the `` ` `` above the `ECS` key.
 2. Paste `trackassembly_logsmax 10000` and hit enter to set the maximin log lines in the file
 3. Paste `trackassembly_logfile 1` and hit enter to enable [this log file](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/trackasmlib_log.txt) to stream into.
 4. Paste `trackassembly_devmode 1` and hit enter to enable the developer mode
 6. On the server in-game hit `RELOAD` on the world ( def. `R` )
 7. On the client in-game while you are in the menu, click the [`Reset Offset Variables`](https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/pictures/screenshot.jpg) button
 8. Paste `trackassembly_devmode 0` and hit enter to disable the developer mode

### How to disable the logging stream *for faster execution*?
 1. Open the console using the `` ` `` above the `ECS` key.
 2. Paste `trackassembly_logsmax 0` and hit enter to set the maximin log lines in the file
 3. Paste `trackassembly_logfile 0` and hit enter to enable [this log file](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/trackasmlib_log.txt) to stream into.
 4. Paste `trackassembly_devmode 1` and hit enter to enable the developer mode
 6. On the server in-game hit `RELOAD` on the world ( def. `R` )
 7. On the client in-game while you are in the menu, click the [`Reset Offset Variables`](https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/pictures/screenshot.jpg) button
 8. Paste `trackassembly_devmode 0` and hit enter to disable the developer mode

### What will the log stream show when it is enabled?
It will just print a log message in [the following format](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/trackasmlib_log.txt):  
`[<date> <time>] <message_instance> > <tool_name> [<database_mode>] <function_name>: <message>`