### May I become a volunteer to translate the script to my native language and how can I use translations?

Yes you may, though always make sure to use the abbreviation for the language codes provided
[here ( Column "ISO 639-1" )](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
If you want to translate it into [Bulgarian](https://en.wikipedia.org/wiki/Bulgarian_language) for example ( my [native](https://en.wikipedia.org/wiki/First_language) ) you must create a dedicated translation [Lua file here](https://github.com/dvdvideo1234/TrackAssemblyTool/tree/master/lua/trackassembly/lang),
that corresponds to the code of your native language ( ex. [bg.lua](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/14443469571426882c9531a609d6fe12007a3cc3/lua/trackassembly/lang/bg.lua) ). You must populate that file with a function returning your language translations related to the value of console variable [`gmod_language`](https://wiki.garrysmod.com/page/ConVars_In_Garrysmod) that stores the language code. The original menu translations can be found in the assembly library when tracking the function [`InitLocalify`](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/14443469571426882c9531a609d6fe12007a3cc3/lua/trackassembly/trackasmlib.lua#L3576). Duplicate the English translations and replace them with your native:
```
English  : tSet["tool."..sTool..".1" ] = "Assembles a prop-segmented track"
Bulgarian: tSet["tool."..sTool..".1" ] = "Сглобява сегментно трасе от предмети"
```
Make sure you save your translation to [UTF-8](https://en.wikipedia.org/wiki/UTF-8) with [byte order mask](https://en.wikipedia.org/wiki/Byte_order_mark) to save your translations characters correctly.
![UTF-8](https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/pictures/UTF-8.jpg)

Please also, it is nice to keep the project convention and use two [spaces](https://en.wikipedia.org/wiki/Space_(punctuation)) instead of a [tab](https://en.wikipedia.org/wiki/Tab_key) and [Linux line endings](https://en.wikipedia.org/wiki/Newline) **LF** with BOM ( ex. [Notepad++](https://notepad-plus-plus.org/) ).
![LF-BOM](https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/data/pictures/BOM.jpg)
Now, change the language used by the game ( cvar `gmod_language` ) to your native. Done!

### Translation credits. All the people helped by translating the script
![image][ref-cou-gb] [Deyan Dobromirov](https://www.facebook.com/deian.vasilev.73)  
![image][ref-cou-bg] [Deyan Dobromirov](https://www.facebook.com/deian.vasilev.73)  
![image][ref-cou-ru] [Deyan Dobromirov](https://www.facebook.com/deian.vasilev.73)  
![image][ref-cou-fr] [Gedo789](https://github.com/Gedo789)  
![image][ref-cou-jp] [Petar Dimov](https://www.facebook.com/profile.php?id=100024029447115)

[ref-cou-gb]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/gb.png
[ref-cou-bg]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/bg.png
[ref-cou-ru]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/ru.png
[ref-cou-fr]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/fr.png
[ref-cou-jp]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/jp.png