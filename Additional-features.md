### Physgun snapping feature
This is used to include the same functionality from an addon called [`Rollercoaster assistant`](https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/pictures/rollercoaster_assist.jpg). It was very old and I used to love it, however, the author is nowhere to be found just like the addon itself. That's why I coded my own personal version for the same thing. You can see it in action here: 

[![](http://img.youtube.com/vi/BxMlZMMGHrs/1.jpg)](http://www.youtube.com/watch?v=BxMlZMMGHrs "")
[![](http://img.youtube.com/vi/BxMlZMMGHrs/2.jpg)](http://www.youtube.com/watch?v=BxMlZMMGHrs "")
[![](http://img.youtube.com/vi/BxMlZMMGHrs/3.jpg)](http://www.youtube.com/watch?v=BxMlZMMGHrs "")

### Ray intersection snapping feature
When building a track layout, the user cannot place the curve piece precisely to obtain a smooth transition between two snapped pieces. For 45 or 90 degree curves eye-balling the track, is very hard because the user is looking at a projection of a 3D world over a flat 2D screen. This sometimes results in bad depth perception and hard to connect two segments with freezing them in place. That's why a script was made to do just that. You can see it in action here:

[![](http://img.youtube.com/vi/1rsDHU79J50/1.jpg)](http://www.youtube.com/watch?v=1rsDHU79J50 "")
[![](http://img.youtube.com/vi/1rsDHU79J50/2.jpg)](http://www.youtube.com/watch?v=1rsDHU79J50 "")
[![](http://img.youtube.com/vi/1rsDHU79J50/3.jpg)](http://www.youtube.com/watch?v=1rsDHU79J50 "")

### Dealing with track pieces additions
Additions are generally entities that have to be created and attached to the track piece spawned. They are often used as track needles, switching levers and additional scenery. This is not to be mistaken with the [bodygroups](https://developer.valvesoftware.com/wiki/$bodygroup) which are visuals for an entity. A good example for additions database is `Shinji's track pack` and his switchers:

[![](http://img.youtube.com/vi/jKGBUNDMN6A/1.jpg)](http://www.youtube.com/watch?v=jKGBUNDMN6A "")
[![](http://img.youtube.com/vi/jKGBUNDMN6A/2.jpg)](http://www.youtube.com/watch?v=jKGBUNDMN6A "")
[![](http://img.youtube.com/vi/jKGBUNDMN6A/3.jpg)](http://www.youtube.com/watch?v=jKGBUNDMN6A "")

### Button controlled slider panels
These items are introduced in the tool major update derived from [merge request matrix POA](https://github.com/dvdvideo1234/TrackAssemblyTool/pull/9). Their main purpose is for the user to be able to interact with the slider faster.
This panel also includes a snap increment/decrement, where the angular amount is controlled by the
convar `trackassembly_incsnpang` and the liner amount is controlled by `trackassembly_incsnplin`
Here are the dedicated button functionalities and what they do:
```
+     : Performs a snap-incremental adjustment to the slider
-     : Performs a snap-decremental adjustment to the slider
+/-   : Reverses the sign of the slider if its value is different than zero
@90   : Snaps the sider to 90 degrees magnitude when its value is different than zero
@180  : Snaps the sider to 180 degrees magnitude when its value is different than zero
@M    : Stores the slider into the user clipboard
@0    : Resets the only the chosen slider amount and does not touch others
```

[![](http://img.youtube.com/vi/f14tG4MtP50/1.jpg)](http://www.youtube.com/watch?v=f14tG4MtP50 "")
[![](http://img.youtube.com/vi/f14tG4MtP50/2.jpg)](http://www.youtube.com/watch?v=f14tG4MtP50 "")
[![](http://img.youtube.com/vi/f14tG4MtP50/3.jpg)](http://www.youtube.com/watch?v=f14tG4MtP50 "")

### Matrix-based interpolation snap and dynamic translations
The matrix class in Garry's mod gives astonishing functionality related to [translation](https://en.wikipedia.org/wiki/Translation_(geometry)) and [rotation](https://en.wikipedia.org/wiki/Rotation_matrix). They can be represented in this case by a matrix, and so transforming a matrix is done by multiplying the source matrix to the rotation/translation matrix. In this case when snapping the tool solves the [matrix equation for the new basis](https://en.wikipedia.org/wiki/Transformation_matrix) `Spawn * Holder = Trace` where `Spawn`, `Holder` and `Trace` are matrices with dimensions `4x4`. The spawn matrix `Spawn` then becomes equal to `Spawn = Trace * Holder⁻¹`. When the equation is solved by the Gmod Lua API, the translation and rotation can get easily extracted. If you are searching for how to translate the script or anything related to the translations, you better see the [following page](https://github.com/dvdvideo1234/TrackAssemblyTool/wiki/Translations).

[![](http://img.youtube.com/vi/LOcPInCF5FU/1.jpg)](http://www.youtube.com/watch?v=LOcPInCF5FU "")
[![](http://img.youtube.com/vi/LOcPInCF5FU/2.jpg)](http://www.youtube.com/watch?v=LOcPInCF5FU "")
[![](http://img.youtube.com/vi/LOcPInCF5FU/3.jpg)](http://www.youtube.com/watch?v=LOcPInCF5FU "")