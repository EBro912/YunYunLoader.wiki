## Song Structure
Songs are currently structured into various JSON configuration files, grouped under a parent folder or `.zip` file. The following files are usually found in a custom song folder/zip file:

**Required Files**

`song.json` - Holds all the necessary song data that the mod uses to load custom metadata and maps. This file **MUST** be named `song.json` or the mod will be unable to load your song.

`music.ogg` - The music that your song uses. Can be named anything, but **must** be in the `.ogg` format.

**Optional Files (at least 1 required)**

`level.json` - The actual map data of your song, including BPM, tick data, note types, and other relevant data. While these can also be named anything, you must have at least 1 and at most 3 of these files in your custom song, as songs in Yunyun Syndrome!? can have at most 3 difficulties (as of writing).

You can read about these files in detail in the proceeding Wiki pages.

### Example Layout
The following is an example folder layout of a custom song with 3 difficulties:
```
Songs /
| MyCustomSong /
   | song.json
   | mymusic.ogg
   | difficulty1.json
   | difficulty3.json
   | difficulty5.json
```