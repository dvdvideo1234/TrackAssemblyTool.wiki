### May I become a volunteer to translate the script to my native language and how can I use translations?

Yes you may, though always make sure to use the abbreviation for the language codes provided
[here ( Column "ISO 639-1" )](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
If you want to translate it into [Bulgarian](https://en.wikipedia.org/wiki/Bulgarian_language) for example ( my [native](https://en.wikipedia.org/wiki/First_language) ) you must duplicate all the
translations like seen below. I took English translation and translated it to Bulgarian.
```
English  : asmlib.SetLocalify("en","tool."..gsToolNameL..".activrad_con" , "Active radius:")
Bulgarian: asmlib.SetLocalify("bg","tool."..gsToolNameL..".activrad_con" , "Активен радиус:")
```
Change the language used by the game ( cvar `gmod_language` ) to your native. Done !
