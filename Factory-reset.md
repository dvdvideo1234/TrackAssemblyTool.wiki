### Reseting the internal console variable state of the tool
1. Enable the developer mode via `trackassembly_devmode 1`
2. Navigate to script administrator control tweaks (`Utilities` > `Admin`)
3. Click the `Apply factory settings` button to reset convar values
```
sbox_maxasmtracks        = 1500
trackassembly_weld       = 1 
trackassembly_mass       = 25000 
trackassembly_model      = "models/props_phx/trains/tracks/track_1x.mdl" 
trackassembly_nextx      = 0 
trackassembly_nexty      = 0 
trackassembly_nextz      = 0 
trackassembly_freeze     = 1 
trackassembly_anchor     = "N@X" 
trackassembly_igntype    = 0 
trackassembly_spnflat    = 0 
trackassembly_angsnap    = 15 
trackassembly_sizeucs    = 20 
trackassembly_pointid    = 1 
trackassembly_pnextid    = 2 
trackassembly_nextpic    = 0 
trackassembly_nextyaw    = 0 
trackassembly_nextrol    = 0 
trackassembly_spawncn    = 0 
trackassembly_bgskids    = "0/0" 
trackassembly_gravity    = 1 
trackassembly_adviser    = 1 
trackassembly_elevpnt    = 0 
trackassembly_activrad   = 50 
trackassembly_pntasist   = 1 
trackassembly_surfsnap   = 0 
trackassembly_exportdb   = 0 
trackassembly_forcelim   = 0 
trackassembly_ignphysgn  = 0 
trackassembly_ghostcnt   = 1 
trackassembly_stackcnt   = 5 
trackassembly_maxstatts  = 3 
trackassembly_nocollide  = 1 
trackassembly_nocollidew = 0 
trackassembly_physmater  = "metal"
trackassembly_enpntmscr  = 1 
trackassembly_engunsnap  = 0 
trackassembly_workmode   = 0 
trackassembly_appangfst  = 0 
trackassembly_applinfst  = 0 
trackassembly_enradmenu  = 0 
trackassembly_incsnpang  = 5 
trackassembly_incsnplin  = 5
trackassembly_logsmax    = 0 
trackassembly_logfile    = 0 
trackassembly_modedb     = "LUA"
trackassembly_devmode    = 0 
trackassembly_maxtrmarg  = 0.02 
trackassembly_timermode  = "CQT@1800@1@1/CQT@900@1@1/CQT@600@1@1"
trackassembly_maxmass    = 50000 
trackassembly_maxlinear  = 250 
trackassembly_maxforce   = 100000 
trackassembly_maxactrad  = 150 
trackassembly_maxstcnt   = 200 
trackassembly_enwiremod  = 1 
trackassembly_enctxmall  = 0 
trackassembly_bnderrmod  = "LOG"  
trackassembly_maxfruse   = 50 
```

**Note: Actual string values are in [double-quotes](https://en.wikipedia.org/wiki/Quotation_mark)!**

**Note: This same page can be opened from the GUI in-game when right-clicking the `factory reset` button from the tweak utilities panel**

**Note: This will also disable the developer mode!**

### Deleting the external database
1. Enable the database exporter mode via `trackassembly_exportdb 1`
2. Point to the world and hit `USE + RELOAD` ( Def: `E + R`)
3. A form will appear showing you the external database files in tabs for every table
4. There will be a button for every database unique key prefix
5. Use `IN_ATTACK2` ( Def: Right-click) on the desired button to open the context menu
6. Select `Delete database entry` to delete the external database file

**Note: This deletes the external databases only on the local machine the user is running!**
