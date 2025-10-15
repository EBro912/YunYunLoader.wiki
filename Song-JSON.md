An example `song.json` with explaination can be found below. **All fields are required** and must not be left blank. If you don't know what to put in a field, simply put something like "Unknown" or "N/A".

- **ID** - The unique ID of your song, used internally to differentiate modded songs.
- **Audio** - The path to the .ogg file your song uses, relative to your song's root folder.
- **Title, Artist, Lyricist, etc.** - Song metadata that will appear when your song is clicked on in-game.
- **Levels** -  A JSON array containing each difficulty of your song. Internally, Yunyun defines these as Levels 1, 3, and 5, so the below example uses that notation in its file names.
   - **Editor** - The person who edited the map. Usually your own name or whoever worked on it.
   - **Difficulty** - A number between 1-10 displaying the level's difficulty on the in-game lightning bolt meter.
   - **Path** - The path to the that level's map data, relative to your song's root folder.

Full example:
```
{
	"ID": "ExampleSong",
	"Audio": "example.ogg",
	"Title": "Example Title",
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