Level JSON is a bit more unique, and is the meat and bones of any custom song. A very short example of a level JSON file with explaination can be found below.

- **Version** - Internal versioning used by the game. Leave this set to `1`.
- **MusicInfoName** - The `ID` that is set in your `song.json`.
- **Level** - The difficulty category that this map is. Must be `1`, `3`, `4`, or `5`. (Level `2` is currently unused by the game)
- **MusicPath** - The **name** of the song that this map uses. Unused by the game, but used by the modloader to allow per-map music, if desired.
- **ScoreOffset** - The offset (in seconds) before the game begins ticking. Can be used for songs with long intros, or even be made negative if you want the map to begin before the song starts.
- **InitBpm** - The initial BPM that the song starts at.
   - **Tick** - The tick that the BPM will change. Can usually be left as `0`.
   - **Bpm** - The BPM to use.
- **InitTimeSignature** - The initial time signature the map uses. Can usually be left to its default values:
   - **Tick** - The tick that the time signature will change. Can usually be left as `0`.
   - **Numerator** - The numerator of the time signature. Can usually be left as `4`.
   - **Denominator** - The denominator of the time signature. Can usually be left as `4`.
- **BpmChangeEvents** - Times throughout the song where the BPM changes.
   - **Tick** - The tick that the BPM will change.
   - **Bpm** - The new BPM to use.
- **TimeSignature** - Times throughout the song where the time signature changes.
   - **Tick** - The tick that the time signature will change.
   - **Numerator** - The numerator of the new time signature.
   - **Denominator** - The denominator of the new time signature.
- **PhaseChangeEvents** - Times throughout the song where the game triggers a phase change.
   - **Tick** - The tick that the phase will change.
- **SingleNotes** - An array of single notes. If your song has no single notes, leave this as an empty array `[]`.
   - **Tick** - The tick that the note will appear.
   - **Lane** - The lane the note appears in. Can be `2` (Left), `3` (Middle Left), `4` (Middle Right), or `5` (Right)
   - **Type** - Currently unused by the game, but still required. Can always be `0`.
- **HoldNotes** - An array of hold notes. If your song has no hold notes, leave this as an empty array `[]`.
   - **Tick** - The tick that the note will appear.
   - **Lane** - The lane the note appears in. Can be `2` (Left), `3` (Middle Left), `4` (Middle Right), or `5` (Right)
   - **Type** - Currently unused by the game, but still required. Can always be `0`.
   - **Duration** - The duration (in ticks) that this note must be held for.
- **ShiftNotes** - Currently unused but required. Can be left as an empty array `[]`. Takes the same parameters as a `SingleNote` if you want to try it out.
- **RushNotes** - An array of rush notes. If your song has no rush notes, leave this as an empty array `[]`.
   - **Tick** - The tick that the note will appear.
   - **Lane** - The lane the note appears in. Can be `2` (Left), `3` (Middle Left), `4` (Middle Right), or `5` (Right)
   - **Type** - Currently unused by the game, but still required. Can always be `0`.
   - **Duration** - The duration (in ticks) that this note can be rushed.

Full example:
```
{
	"Version": 1,
	"MusicInfoName": "ExampleSong",
	"Level": 1,
	"MusicPath": "example",
	"ScoreOffset": 0.032,
	"InitBpm": {
	   "Tick": 0,
	   "Bpm": 120.0
	},
	"InitTimeSignature": {
       "Tick": 0,
	   "Numerator": 4,
	   "Denominator": 4
	},
	"BpmChangeEvents": [
           {
              "Tick": 3000,
              "Bpm": 150.0
           }
        ],
	"TimeSignature": [
           {
              "Tick": 5123,
              "Numerator": 6,
              "Denominator": 4
           }
        ],
	"PhaseChangeEvents": [
           {
              "Tick": 10000
           }
        ],
	"SingleNotes": [
		{
			"Tick": 1400,
			"Lane": 3,
			"Type": 0
		},
                {
			"Tick": 3200,
			"Lane": 5,
			"Type": 0
		}
	],
	"HoldNotes": [
		{
			"Tick": 2700,
			"Lane": 4,
			"Type": 0,
            "Duration": 300
		},
                {
			"Tick": 5523,
			"Lane": 2,
			"Type": 0,
            "Duration": 600
		}
	],
	"ShiftNotes": [],
	"RushNotes": [
		{
			"Tick": 8888,
			"Lane": 3,
			"Type": 0,
            "Duration": 1200
		}
	]
}