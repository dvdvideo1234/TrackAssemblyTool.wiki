### Does this thing have any wire extensions and how can I control when my clients are abusing them?
Yes, it does. You can enable/disable the wire extension using the
convar `trackassembly_enwiremod` and set it to `0` to disable the wire
extension and `1` to enable it.

### I want to use custom tweaks for my server. Could you recommend appropriate convars?
Here is the list of the maximum value tweaks and settings to control the script:
```
  trackassembly_maxtrmarg - Controls the maximum time needed to perform a new player-cached trace
  trackassembly_maxmass   - Controls the mass upper limit of the piece spawned ( the lower bound is "1" )
  trackassembly_maxlinear - Controls the maximum offset that can be applied by next x,y,z linear offsets
  trackassembly_maxforce  - Controls the force limit upper border on the welds made between pieces
  trackassembly_maxactrad - Controls the vastness of the active point search area
  trackassembly_maxstcnt  - Controls the maximum pieces that can be spawned in stacking mode
  trackassembly_maxfruse  - Controls the maximum records that can be located under the frequent pieces list
  sbox_maxprops           - The maximum props on the server ( Gmod default control )
  sbox_maxasmtracks       - A variable for the maximum things spawned via TA
```
You can trigger these limits independently from one another. For example:
  * Value `maxprops` is `50` and `maxasmtracks` is `30` will trigger maxasmtracks
  * Value `maxprops` is `30` and `maxasmtracks` is `50` will trigger maxprops
  * Value `maxprops` is `50` and `maxasmtracks` is `50` will trigger maxasmtracks

*Note: If you want a server with many props and fewer tracks, then lower maxasmtracks
Default value is 1500 for `maxasmtracks` to rely on the props limit.*
