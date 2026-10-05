### Frequent pieces list access frame `ATTACK2` ( Def: Hit world. Right mouse button )
![AddonScriptAdd][ref-freequent]

This frame is designed so that the user can access the most frequent pieces
on the server every time they are needed. In multiplayer, many users will
populate this list rather than only one user in a single-player game. Sorting the list
can be performed by clicking the top of the column where the name is displayed. You can copy
any value in this list except for the model, which is copied by selecting a line from
the list. To close it, just click the form `[X]` like in a normal window button or use the shortcut `[ALT + E]`.
You can see what each panel element is used for in the list below:
  1. **Database export button.**  
Left-click is used to export the client-side generic database as an external file. The file's unique prefix starts with `[generic]_` and the result data is [located here][ref-dir-exp]. You can also press `SHIFT` while issuing the export to generate an auto-run configuration file for the
type selected. When no line is chosen, the script will use the type of the holder model. Right-click is used to open the [`external DSV manager`](https://github.com/dvdvideo1234/TrackAssemblyTool/wiki/Additional-features#external-dsv-databases-panel-use--attack2--def-hit-world-e--right-mouse-button-). 
Keep in mind that the user has to set `trackassembly_exportdb 1` for this to work.
  2. **This combo box contains a list of columns for which a search can be made**  
Using the [Lua pattern](https://www.lua.org/pil/20.2.html) written in `(3)`. The result is displayed in the list view columns database below `(5)`, `(6)`, `(7)` and `(8)` containing the matched records.
  3. **The text field entry**  
Accepts [Lua pattern](https://www.lua.org/pil/20.2.html) from the user input, and when `ENTER` is pressed, searches in the list view column selected by `(3)` to match the pattern. The result will populate the list view only with the matched data rows in `(5)`, `(6)`, `(7)` or `(8)`. 
  4. **This is the title of the frame.**  
It contains the user nickname and the current tool version the client is running. You can check for the version here.
  5. **The `Used` column**  
Contains the amount of time, in seconds, the piece stays in the cache, taken as the difference between the cache read request and the
panel open invoke request.
  6. **The `End` column**  
Contains the number of active track ends available on the piece for snapping. This will always be larger than zero.
  7. **The `Type` column**  
Contains the type of each piece persisting in the cache, and has a grouping string that contains a bunch of models under the same category.
  8. **The `Name` column**  
Contains the track piece name, usually auto-generated from the model or directly inserted into the database.
  9. **The tool hint for each row**   
It will display the actual track model path.
  10. **This is the current model**  
Quickly retrieved from the cache. Selecting this will switch the model `(9)` to be used in the track building process.
  11. **Model display**  
This displays the currently selected model from the cache for the current line `(10)` the user has clicked on.
  12. **The context menu**  
It is generally used to perform various tasks, but in this case, it will copy and export data

### External DSV databases panel. Right-click the `ExportDB` button.
![AddonScriptAdd][ref-dsv-mgr]

This frame is designed so that the user can access the external [DSV pluggable databases][ref-dsv-dir] list on the local machine the game instance is running on. It is opened via right-clicking the [`ExportDB` button](https://github.com/dvdvideo1234/TrackAssemblyTool/wiki/Additional-features#frequent-pieces-list-access-frame-attack2--def-hit-world-right-mouse-button-) ( when `trackassembly_exportdb` is set to `1` ) and is a direct representation of the [DSV external database list located here][ref-dsv]. It contains all the currently available external database information and whether they are active or not. To close it, just click the form `[X]` like in a normal window button or use the shortcut `[ALT + E]`. The elements are explained below, along with what they do:
  1. **The active column**  
This shows whether a given database unique prefix is active or not. If it's active, then it is not commented out in the file using the `#` token.
  2. **This database prefix column**  
This stores the unique prefix key for every attached database. They are for the external database sent to the system and must be sequential and mandatory.
  3. **This is the current line source**  
It will display the origin file that is responsible for attaching the external database prefix given in `(2)`
  4. **This is the title of the frame**  
It contains the user nickname and the current tool version the client is running. You can check for the version here.
  5. **This is the current database**  
Selecting this will mark it for further context manipulation
  6. **This displays the current mouse-hovered line**  
Derived from the DSV file for the unique database prefix. You can right-click on it to open the context menu `(7)` and show various options related to its DSV management.
  4. **This is the context menu being shown when the line `(6)` gets right-clicked**  
It is generally used to perform various tasks. Its task list includes, but is not limited to:
     * Toggle the DSV source ON/OFF to activate it
     * Copy various values, like the box data, for example
     * Current selected line manipulation. Add, create, delete.
     * Move the selected line up/down, top/bottom
     * Manage the DSV attached table contents for each table present
  8. **Toggle manipulation**  
This text entry is used when you need to toggle ON/OFF the modified/created line. Enter `V` to enable and everything else to disable.
  9. **Unique prefix manipulation**  
This text entry is used when you need to change the unique prefix for the modified/created line. It is mandatory and does not contain spaces.
  10. **Source manipulation**  
This text entry usually contains some custom `source` marker indicating who or what has added the DSV. It is not mandatory and can even be empty.
  11. **Import button**  
Click on this button to automatically read the [DSV file][ref-dsv] and populate the list view with its contents
  12. **Export button**  
Click on this button to export the current state of the list view to the [DSV file list][ref-dsv]

[![](https://img.youtube.com/vi/iXpKELCzgHU/1.jpg)](http://www.youtube.com/watch?v=iXpKELCzgHU "")
[![](https://img.youtube.com/vi/iXpKELCzgHU/2.jpg)](http://www.youtube.com/watch?v=iXpKELCzgHU "")
[![](https://img.youtube.com/vi/iXpKELCzgHU/3.jpg)](http://www.youtube.com/watch?v=iXpKELCzgHU "")

### Choosing a desired DSV editor
![DSVEditor][ref-dsv-editor]

The default editor was set to Luapad, however, the user may prefer something else. That's why the following panel was
created, which helps the user see which editor is available, installed, and potentially be used for editing DSV
file contents. The default editor is controlled by the convar `trackassembly_texteditid`. When its value is set to zero,
it means that no editor has been selected yet, and when editing, it will open this panel here to choose one for you.
You can always open this panel via [`KEY_LSHIFT (Default SHIFT)`][ref-in-enum] by clicking the context menu when editing a table.
To close it, just click the form `[X]` like in a normal window button or use the shortcut `[ALT + E]`.
Here is the description of the elements by columns and what they do:
  1. **Selection status** The first column will store the status of the editor and whether it is currently enabled and used as the default
one. You can select only one default editor at a time. You cannot select two editors, as the previous one will be deselected.
  2. **Installed status** This column stores the installation status of the addon that supports the given editor. If the addon linked
to this editor is not installed, the activation checkbox `(1)` will be greyed out and cannot be interacted with.
  3. **Source link** This button is used to guide you to the addon that includes the given editor. Its name will display the
addon that includes the content editor in question. Left-click will open the dedicated addon page, right-click will copy the
page URL into the clipboard. Pressing [`KEY_LSHIFT (Default SHIFT)`][ref-in-enum] will use the development links instead of the install links
for both cases. Development links are used if you need to see the source code of the editor

### Physgun snapping feature

This is used to include the same functionality from an addon called
[`Rollercoaster assistant`][ref-rc-assist]. It was very old, and I used to love it, however, the author is
nowhere to be found, just like the addon itself. That's why I coded my own personal version for the same thing.
You can see it in action here: 

[![](http://img.youtube.com/vi/BxMlZMMGHrs/1.jpg)](http://www.youtube.com/watch?v=BxMlZMMGHrs "")
[![](http://img.youtube.com/vi/BxMlZMMGHrs/2.jpg)](http://www.youtube.com/watch?v=BxMlZMMGHrs "")
[![](http://img.youtube.com/vi/BxMlZMMGHrs/3.jpg)](http://www.youtube.com/watch?v=BxMlZMMGHrs "")

### Ray intersection snapping feature

When building a track layout, the user cannot place the curve piece precisely to obtain a smooth
transition between two snapped pieces. For `45` or `90` degree curves, eyeballing the track is very
hard because the user is looking at a projection of a 3D world over a flat 2D screen. This sometimes
results in bad depth perception and makes it hard to connect two segments by freezing them in place. That's
why a script was made to do just that. You can see it in action here:

[![](http://img.youtube.com/vi/1rsDHU79J50/1.jpg)](http://www.youtube.com/watch?v=1rsDHU79J50 "")
[![](http://img.youtube.com/vi/1rsDHU79J50/2.jpg)](http://www.youtube.com/watch?v=1rsDHU79J50 "")
[![](http://img.youtube.com/vi/1rsDHU79J50/3.jpg)](http://www.youtube.com/watch?v=1rsDHU79J50 "")

### Dealing with track piece additions

Additions are generally entities that have to be created and attached to the track piece spawned.
They are often used as track needles, switching levers, and additional scenery. This is not to be mistaken
for the [bodygroups](https://developer.valvesoftware.com/wiki/$bodygroup), which are visuals for an entity.
A good example for an additions database is `Shinji's track pack` and his switchers:

[![](http://img.youtube.com/vi/jKGBUNDMN6A/1.jpg)](http://www.youtube.com/watch?v=jKGBUNDMN6A "")
[![](http://img.youtube.com/vi/jKGBUNDMN6A/2.jpg)](http://www.youtube.com/watch?v=jKGBUNDMN6A "")
[![](http://img.youtube.com/vi/jKGBUNDMN6A/3.jpg)](http://www.youtube.com/watch?v=jKGBUNDMN6A "")

### Button-controlled slider panels

These items are introduced in the tool's major update derived from [merge request matrix POA][ref-pull-9].
Their main purpose is for the user to be able to interact with the slider faster.
This panel also includes a snap increment/decrement, where the angular amount is controlled by the
convar `trackassembly_incsnpang` and the linear amount is controlled by `trackassembly_incsnplin`
Here are the dedicated button functionalities and what they do:
```
<>    : Mouse left-click decrements the slider; right-click increments it
+/-   : Reverses the sign of the slider if its value is different than zero
@M    : Stores the slider into the user's clipboard. Left-click to paste and right-click to copy
@D    : Updates the slider value to the default. Left-click to update and right-click to copy
@45   : Snaps the slider to 45 degrees magnitude. Left-click for negative and right-click for positive
@90   : Snaps the slider to 90 degrees magnitude. Left-click for negative and right-click for positive
@135  : Snaps the slider to 135 degrees magnitude. Left-click for negative and right-click for positive
@180  : Snaps the slider to 180 degrees magnitude. Left-click for negative and right-click for positive
```

[![](http://img.youtube.com/vi/f14tG4MtP50/1.jpg)](http://www.youtube.com/watch?v=f14tG4MtP50 "")
[![](http://img.youtube.com/vi/f14tG4MtP50/2.jpg)](http://www.youtube.com/watch?v=f14tG4MtP50 "")
[![](http://img.youtube.com/vi/f14tG4MtP50/3.jpg)](http://www.youtube.com/watch?v=f14tG4MtP50 "")

### Matrix-based interpolation snap and dynamic translations

The matrix class in Garry's Mod gives astonishing functionality related to [translation][ref-translation] and
[rotation][ref-rotation]. They can be represented in this case by a matrix, and so transforming a matrix
is done by multiplying the source matrix by the rotation/translation matrix. In this case, when snapping, the tool solves the
[matrix equation for the new basis][ref-matrix] `Spawn * Holder = Trace` where `Spawn`, `Holder` and `Trace` are matrices
with dimensions `4x4`. The spawn matrix `Spawn` then becomes equal to `Spawn = Trace * Holder⁻¹`. When the equation is solved
by the Gmod Lua API, the translation and rotation can be easily extracted. If you are searching for how to translate the script
or anything related to the translations, you'd better see the [following page][ref-langtrans]

[![](http://img.youtube.com/vi/LOcPInCF5FU/1.jpg)](http://www.youtube.com/watch?v=LOcPInCF5FU "")
[![](http://img.youtube.com/vi/LOcPInCF5FU/2.jpg)](http://www.youtube.com/watch?v=LOcPInCF5FU "")
[![](http://img.youtube.com/vi/LOcPInCF5FU/3.jpg)](http://www.youtube.com/watch?v=LOcPInCF5FU "")

### Working mode radial menu selection

The working mode switch drop-down menu is used quite often by the player during the track building process. Every time
the user must [open the spawn menu](https://wiki.garrysmod.com/page/Opening_The_Spawnmenu) and click on the working mode
selection drop-down menu, then choose the working mode he/she needs. The radial menu is designed to be a micro-optimization
of that process. By enabling it via a [console variable](https://github.com/dvdvideo1234/TrackAssemblyTool/wiki/Convar-tweaks)
`trackassembly_enradmenu`, the player can press its action key ( Currently [Mouse-3 `MOUSE_MIDDLE`](https://wiki.garrysmod.com/page/Enums/MOUSE) )
and use a radial menu for working mode selection. You can see it in action below:

[![](http://img.youtube.com/vi/fSQF3XCi2Ak/1.jpg)](http://www.youtube.com/watch?v=fSQF3XCi2Ak "")
[![](http://img.youtube.com/vi/fSQF3XCi2Ak/2.jpg)](http://www.youtube.com/watch?v=fSQF3XCi2Ak "")
[![](http://img.youtube.com/vi/fSQF3XCi2Ak/3.jpg)](http://www.youtube.com/watch?v=fSQF3XCi2Ak "")

### Extended physics gun snap ghosting and general adviser

Sometimes the user cannot predict where exactly the physics gun snapped piece will go when adjusting the
additional position and angle offsets. That's why some kind of extended drawing was needed. The hook
`DRAW_PHYSGUN` automatically draws the spawn structure while extracting the position and angle from the
table to precisely show where the piece will go and what angle will be used when snapping.
When the user has enabled ghosting via `trackassembly_ghostcnt`, the hook will draw an additional ghost
stack filled with only one single prop client-side to assist the user in the 3D space.

[![](http://img.youtube.com/vi/pl12yIDPm3M/1.jpg)](http://www.youtube.com/watch?v=pl12yIDPm3M "")
[![](http://img.youtube.com/vi/pl12yIDPm3M/2.jpg)](http://www.youtube.com/watch?v=pl12yIDPm3M "")
[![](http://img.youtube.com/vi/pl12yIDPm3M/3.jpg)](http://www.youtube.com/watch?v=pl12yIDPm3M "")

### Context menu for entity direct value export and manipulation

The bodygroup/skin manipulation feature needed an upgrade, so the context menu was developed. Among these features,
I decided to slip in some others, which are decent to be controlled via the right-click. The option
related to the track assembly tool can be located using the name of the tool, depending on the current game
language. From there, the user can pick various options for value exports like the model, bodygroup/skin, and mass.
It also manipulates physgun-ignore, freeze, gravity, and attached constraints. That way, the user has additional
control over a single track piece.

[![](http://img.youtube.com/vi/mEEpO3w8BLs/1.jpg)](http://www.youtube.com/watch?v=mEEpO3w8BLs"")
[![](http://img.youtube.com/vi/mEEpO3w8BLs/2.jpg)](http://www.youtube.com/watch?v=mEEpO3w8BLs"")
[![](http://img.youtube.com/vi/mEEpO3w8BLs/3.jpg)](http://www.youtube.com/watch?v=mEEpO3w8BLs"")

### Server-based tasks for spawning/snapping

There was a huge problem when TA was attempting to stack many pieces in a single frame. This needed to be
changed somehow to reduce the server lag with `Connection problem 4000`. The server had to stall for a
bit until the stacking was completed, so the players could not move or do anything until the process was
finished. That's how this update was born, which basically adds TA-compliant tasks inside a queue list.
This list is later looped by the server to see if there are any tasks to be done and does them. When a player
has already submitted a queue task, he must wait for the server to do all the player requests that came
before him, and cannot start another task, as the items are registered per player, so it will return that
the server is busy because it is currently about to process his request, unless via `trackassembly_enmultask`
the multitasking is enabled. Every server-based task has a dedicated data place, player, and arguments.

### Curved track generation

This was a major tool update derived from pull request [`#23`][ref-pull-23]. Its major goal was to update TA,
so the user could do things with TA that he/she couldn't be able to do before. By using the curving option,
the user can create a server-based task that generates a curve passing through a bunch of control points.
This curve is later fitted with straight segments of the model, which are automatically fitted along it.

[![](https://img.youtube.com/vi/3Ws6Jh3JUew/1.jpg)](https://youtu.be/3Ws6Jh3JUew?t=201 "")
[![](https://img.youtube.com/vi/3Ws6Jh3JUew/2.jpg)](https://youtu.be/3Ws6Jh3JUew?t=201 "")
[![](https://img.youtube.com/vi/3Ws6Jh3JUew/3.jpg)](https://youtu.be/3Ws6Jh3JUew?t=201 "")

### Apply super-elevation while curving

This feature is used by all the interpolation curving modes. It is located in the user utilities and
controls how much dynamic tilt is applied among the generated curve tracks for each segment. When
the user places a node, it automatically updates the previous node's normal vector by calculating how
much the track is curving and tilts relative to the line defined between the current ( `N` ) 
node and the third one down the stack ( `N-2` )

[![](https://img.youtube.com/vi/GfbE3Re117k/1.jpg)](https://youtu.be/GfbE3Re117k?t=0 "")
[![](https://img.youtube.com/vi/GfbE3Re117k/2.jpg)](https://youtu.be/GfbE3Re117k?t=0 "")
[![](https://img.youtube.com/vi/GfbE3Re117k/3.jpg)](https://youtu.be/GfbE3Re117k?t=0 "")

### Flip over the normal position and angle

This was a major tool update derived from pull request [`#23`][ref-pull-23]. It was dedicated to
flipping over ( mirroring ) a bunch of tracks across a given position and normal vector.
If you have a track that is the same in some direction, you can just mirror it by right-clicking
its pieces and left-clicking on the origin you pick.

[![](https://img.youtube.com/vi/3Ws6Jh3JUew/1.jpg)](https://youtu.be/3Ws6Jh3JUew?t=1210 "")
[![](https://img.youtube.com/vi/3Ws6Jh3JUew/2.jpg)](https://youtu.be/3Ws6Jh3JUew?t=1210 "")
[![](https://img.youtube.com/vi/3Ws6Jh3JUew/3.jpg)](https://youtu.be/3Ws6Jh3JUew?t=1210 "")

### Tool dedicated con-var menu

This was a major tool update derived from pull request [`#23`][ref-pull-23]. I know it was crappy
to use the console, and it is more convenient to use an actual menu to set up stuff, so I made the
exact thing. The menu is divided into `user` and `admin` dedicated sections. The first ones are just
user preferences, and the second ones are only the server admins can manipulate.

[![](https://img.youtube.com/vi/3Ws6Jh3JUew/1.jpg)](https://youtu.be/3Ws6Jh3JUew?t=2023 "")
[![](https://img.youtube.com/vi/3Ws6Jh3JUew/2.jpg)](https://youtu.be/3Ws6Jh3JUew?t=2023 "")
[![](https://img.youtube.com/vi/3Ws6Jh3JUew/3.jpg)](https://youtu.be/3Ws6Jh3JUew?t=2023 "")

### Bezier curving for smooth transition turns

This feature is derived from [the following commit][ref-bezier-com]. This adds [Brazier][ref-bezier] curving to
produce smoother turns when cornering. The curve will use the control points as weighted stretch
marks when it generates the track, so your trains can enter and exit the curve more smoothly than
the regular quarter-circle arc that most of the track packs use nowadays.

[![](https://img.youtube.com/vi/_qcol4_-_ZQ/1.jpg)](https://youtu.be/_qcol4_-_ZQ "")
[![](https://img.youtube.com/vi/_qcol4_-_ZQ/2.jpg)](https://youtu.be/_qcol4_-_ZQ "")
[![](https://img.youtube.com/vi/_qcol4_-_ZQ/3.jpg)](https://youtu.be/_qcol4_-_ZQ "")

[ref-bezier]: https://en.wikipedia.org/wiki/B%C3%A9zier_curve
[ref-bezier-com]: https://github.com/dvdvideo1234/TrackAssemblyTool/commit/c84399661a4b500a58e49a36a5e7b7c7058c678f
[ref-pull-23]: https://github.com/dvdvideo1234/TrackAssemblyTool/pull/23
[ref-dsv-dir]: https://github.com/dvdvideo1234/TrackAssemblyTool/tree/master/data/trackassembly/dsv
[ref-dir-exp]: https://github.com/dvdvideo1234/TrackAssemblyTool/tree/master/data/trackassembly/exp
[ref-translation]: https://en.wikipedia.org/wiki/Translation_(geometry)
[ref-rotation]: https://en.wikipedia.org/wiki/Rotation_matrix
[ref-matrix]: https://en.wikipedia.org/wiki/Transformation_matrix
[ref-langtrans]: https://github.com/dvdvideo1234/TrackAssemblyTool/wiki/Translations
[ref-rc-assist]: https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/trackassembly/tools/pictures/rollercoaster_assist.jpg
[ref-pull-9]: https://github.com/dvdvideo1234/TrackAssemblyTool/pull/9
[ref-dsv]: https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/trackassembly/set/trackasmlib_dsv.txt
[ref-dsv-mgr]: https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/trackassembly/tools/pictures/dsv_manager.jpg
[ref-freequent]: https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/trackassembly/tools/pictures/frequent_pieces.jpg
[ref-dsv-editor]: https://github.com/dvdvideo1234/TrackAssemblyTool/blob/work-spiral/data/trackassembly/tools/pictures/dsv_editor.jpg
[ref-in-enum]: https://wiki.facepunch.com/gmod/Enums/KEY


