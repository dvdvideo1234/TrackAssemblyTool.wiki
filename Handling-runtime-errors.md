### Hey, how should I proceed when I am experiencing errors ?
First of all, if the error origin is not the TA,
 I can't pretty much help you with it, but I will do my best
 If the error is related to the TA then:
 1. Delete the external configurations in `..common/GarrysMod/garrysmod/data/trackassembly`
   * Delete database ( if any ) located in `dsv/*.txt`.
       Remember to back up your personal database if any !                 ( optional )
   * Delete the DSV auto-load list located in `trackasmlib_dsv.txt`
       Remember to back up your personal database if any !                 ( optional )
   * Delete the Lua exports ( if any ) located in `ins/*.txt`            ( optional )
   * Delete the Log program settings located in `set/trackasmlib_sl*.txt`    ( optional )
   * Delete the whole folder if necessary                                ( optional )
       Remember to back up your personal database!                        ( optional )
 2. Delete the TA's source `F:/Games/Steam/steamapps/workshop/content/4000/287012681`
 3. Delete the cache `../GarrysMod/garrysmod/cache`
 4. In the game library, right click on Gmod and select `Properties`
 5. Navigate to `Local Files` and click `Verify integrity of the game cache`
 6. Enter Gmod and while in-game open the console and paste `trackassembly_exportdb 0` ( without the quotes )
 7. Done! It all should work now. If not, proceed as below ( 8 - 14 )
 8. Enable the logs as [described here](https://github.com/dvdvideo1234/TrackAssemblyTool/wiki/How-to-control-the-logs-output-stream). Remember to disable the logs when you are done.
 9. Now the hardest part[.](https://mondomedia.com/embed/Vpbbbc) While in-game do some stuff and make it crash again.
10. Navigate to [`..Steam/steamapps/common/GarrysMod/garrysmod/data/trackassembly/trackasmlib_log.txt`](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/trackasmlib_log.txt)
11. Report the log and the errors [here](https://github.com/dvdvideo1234/TrackAssemblyTool/issues)
12. If you don't bother using the workshop ( Yeah, I hate it too ), then please use the
   [GitHub link](https://github.com/dvdvideo1234/TrackAssemblyTool/tree/master)
    or the [SVN](https://github.com/dvdvideo1234/TrackAssemblyTool/trunk) instead.
    Be sure to download only a stable [release version](https://github.com/dvdvideo1234/TrackAssemblyTool/releases)