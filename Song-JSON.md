An example `song.json` with explaination can be found below. **All fields are required** and must not be left blank. If you don't know what to put in a field, simply put something like "Unknown" or "N/A".

- **ID** - The unique ID of your song, used internally to differentiate modded songs.
- **Audio** - The path to the .ogg file your song uses, relative to your song's root folder.
- **Icon** - The path to the .png/.jpg icon file your song uses, if any, relative to your song's root folder.
- **Title, ListArtist, Artist, Lyricist, etc.** - Song metadata that will appear when your song is clicked on in-game.
- **Levels** -  A JSON array containing each difficulty of your song. Internally, Yunyun defines these as Levels 1, 3, 4, and 5, (Level 2 is unused) so the below example uses that notation in its file names.
   - **Editor** - The person who edited the map. Usually your own name or whoever worked on it.
   - **Difficulty** - A number displaying the level's difficulty on the in-game lightning bolt meter.
   - **Path** - The path to the that level's map data, relative to your song's root folder.

Note: While the `Icon` field is optional, it still must be present in your `song.json` file. If you do not want your song to have an icon, simply set the value as an empty string like so: `"Icon": "",`

Full example:
```
{
	"ID": "ExampleSong",
	"Audio": "example.ogg",
    "Icon": "my_icon.png",
	"Title": "Example Title",
    "ListArtist": "Example List Artist",
	"Artist": "Example Artist",
	"Lyricist": "Example Lyricist",
	"Composer": "Unknown",
	"Arranger": "Unknown",
	"Levels": [ 
		{
			"Editor": "John Editor",
			"Difficulty": 1,
			"Path": "level1.json"
		},
		{
			"Editor": "John Editor",
			"Difficulty": 5,
			"Path": "level3.json"
		},
		{
			"Editor": "Joe Editor",
			"Difficulty": 10,
			"Path": "level5.json"
		}
	]
}