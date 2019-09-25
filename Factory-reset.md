### Reseting the internal console variable state of the tool
1. Enable the developer mode via `trackassembly_devmode 1`
2. Click the `Reset variables` button.
3. All the variables will accept the default values
```
sbox_maxasmtracks > 1500
weld              > 1 
mass              > 25000 
model             > "models/props_phx/trains/tracks/track_1x.mdl" 
nextx             > 0 
nexty             > 0 
nextz             > 0 
freeze            > 1 
anchor            > "N@X" 
igntype           > 0 
spnflat           > 0 
angsnap           > 15 
sizeucs           > 20 
pointid           > 1 
pnextid           > 2 
nextpic           > 0 
nextyaw           > 0 
nextrol           > 0 
spawncn           > 0 
bgskids           > "0/0" 
gravity           > 1 
adviser           > 1 
elevpnt           > 0 
activrad          > 50 
pntasist          > 1 
surfsnap          > 0 
exportdb          > 0 
forcelim          > 0 
ignphysgn         > 0 
ghostcnt          > 1 
stackcnt          > 5 
maxstatts         > 3 
nocollide         > 1 
nocollidew        > 0 
physmater         > "metal"
enpntmscr         > 1 
engunsnap         > 0 
workmode          > 0 
appangfst         > 0 
applinfst         > 0 
enradmenu         > 0 
incsnpang         > 5 
incsnplin         > 5
logsmax           > 0 
logfile           > 0 
modedb            > "LUA"
devmode           > 0 
maxtrmarg         > 0.02 
timermode         > "CQT@1800@1@1/CQT@900@1@1/CQT@600@1@1"
maxmass           > 50000 
maxlinear         > 250 
maxforce          > 100000 
maxactrad         > 150 
maxstcnt          > 200 
enwiremod         > 1 
enctxmall         > 0 
bnderrmod         > "LOG"  
maxfruse          > 50 
```

**Note: This will also disable the developer mode!**

### Deleting the external database
1. Enable the developer mode via `trackassembly_devmode 1`
2. Point to the world and hit IN_USE + IN_ATTACK2 ( Def: E + Right-click)
3. A form will appear showing you the external database files in tabs for every table
4. There will be a button for every database prefix
5. Use IN_ATTACK2 on the desired button ( Def: Right-click) to delete the database

**Note: This deletes the external databases only on the local machine the client is running!**
