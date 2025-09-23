### May I become a volunteer to translate the script to my native language and how can I use translations?

Yes you may, though always make sure to use the abbreviation for the language codes provided
[here ( Column "ISO 639-1" )][ref-lang-code]. If you want to translate it into [Bulgarian][ref-lang-bg]
for example ( my [native][ref-native] ) you must create a dedicated translation [directory here][ref-lang-dir],
that corresponds to the code of your native language ( ex. [bg][ref-bg] ). You must populate that directory
with a [properties file][ref-localization] for the specified script containing language translations related
to the value of the [console variable][ref-var] `gmod_language` that stores the language code. The base menu
translations can be found in the [primary language file][ref-en] when tracking the internal function. Duplicate
the English translations file and replace the values with your native:
```
English  : tool.trackassembly.1=Assembles a prop-segmented track
Bulgarian: tool.trackassembly.1=Сглобява сегментно трасе от предмети
```
Make sure you use [UTF-8][ref-utf8-wiki] with [byte order mask][ref-utf8-wiki-bom] to
save your translations characters correctly and always leave the first row empty. Second
is actually a game bug and I admit it is pretty weird.
![UTF-8][ref-utf8-npp]

Please also, it is nice to keep the project convention and use two [spaces][ref-space] instead of
a [tab][ref-tab] and [Linux line endings][ref-newline] **LF** with [BOM][ref-utf8-wiki-bom] ( ex. [Notepad++][ref-npp] ).

![LF-BOM][ref-utf8-npp-bom]

Now, change the language used by the game ( cvar `gmod_language` ) to your native. Done!

### Translation credits. All the people helped by translating the script
![image][ref-cou-gb] [Deyan Dobromirov](https://www.facebook.com/profile.php?id=100000059826524)  
![image][ref-cou-bg] [Deyan Dobromirov](https://www.facebook.com/profile.php?id=100000059826524)  
![image][ref-cou-ru] [Deyan Dobromirov](https://www.facebook.com/profile.php?id=100000059826524)  
![image][ref-cou-fr] [Gedo789](https://github.com/Gedo789)  
![image][ref-cou-jp] [Petar Dimov](https://www.facebook.com/profile.php?id=100024029447115)  
![image][ref-cou-cn] [General Passing Neptune](https://steamcommunity.com/profiles/76561198424157615)  

[ref-cou-gb]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/gb.png
[ref-cou-bg]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/bg.png
[ref-cou-ru]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/ru.png
[ref-cou-fr]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/fr.png
[ref-cou-jp]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/jp.png
[ref-cou-cn]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/countries/cn.png
[ref-bg]: https://github.com/dvdvideo1234/TrackAssemblyTool/tree/master/resource/localization/bg
[ref-lang-dir]: https://github.com/dvdvideo1234/TrackAssemblyTool/tree/master/resource/localization
[ref-var]: https://wiki.garrysmod.com/page/ConVars_In_Garrysmod
[ref-en]: https://github.com/dvdvideo1234/TrackAssemblyTool/blob/master/resource/localization/en/trackassembly.properties
[ref-utf8-npp]: https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/trackassembly/tools/pictures/UTF-8.jpg
[ref-utf8-npp-bom]: https://raw.githubusercontent.com/dvdvideo1234/TrackAssemblyTool/master/data/trackassembly/tools/pictures/BOM.jpg
[ref-utf8-wiki]: https://en.wikipedia.org/wiki/UTF-8
[ref-utf8-wiki-bom]: https://en.wikipedia.org/wiki/Byte_order_mark
[ref-space]: https://en.wikipedia.org/wiki/Space_(punctuation)
[ref-tab]: https://en.wikipedia.org/wiki/Tab_key
[ref-newline]: https://en.wikipedia.org/wiki/Newline
[ref-npp]: https://notepad-plus-plus.org/
[ref-lang-code]: https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes
[ref-lang-bg]: https://en.wikipedia.org/wiki/Bulgarian_language
[ref-native]: https://en.wikipedia.org/wiki/First_language
[ref-localization]: https://wiki.facepunch.com/gmod/Addon_Localization
