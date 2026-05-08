The installation of YunYunLoader is pretty straightforward, but varies between systems.

# Prerequisites (All Systems)
1. The latest release of [YunYunLoader](https://github.com/EBro912/YunYunLoader/releases). Make sure to download the `.dll` file and NOT the source code `.zip` files.
2. The latest stable release of [BepInEx](https://github.com/BepInEx/BepInEx/releases).

# Windows
1. Navigate to the game's root folder. This can be reached by right-clicking on the game in Steam and selecting `Manage > Browse local files`. The directory should be along the lines of `.../steamapps/common/Yunyun_Syndrome/`, you should see the `Yunyun_Syndrome.exe` file here.

2. Extract the contents of the BepInEx zip file to this folder. Your game folder should now look something like this:
```
BepInEx/
Yunyun_Syndrome_Data/
MonoBleedingEdge/
D3D12/
UnityPlayer.dll
Yunyun_Syndrome.exe
UnityCrashHandler64.exe
winhttp.dll
doorstop_config.ini
```

3. Run the game once, then close it. Navigate back to the game's folder, and open the `BepInEx` folder, which should now look like this inside:
```
config/
plugins/
patchers/
cache/
core/
LogOutput.log
```

4. Place the `YunYunLoader.dll` file into the `plugins` folder.
5. (Optional) If you want a console, you can open the `config` folder and open the `BepInEx.cfg` file in a text editor. Navigate to the `[Logging.Console]` section and set the `Enabled` flag to `true`:
```
[Logging.Console]

## Enables showing a console for log output.
# Setting type: Boolean
# Default value: false
Enabled = true
```
Otherwise, you can simply open the `LogOutput.log` file to read console output.

6. Launch the game again. You should now see a `Songs` folder appear in the game's root directory. This is the folder you will place your custom song in:
```
BepInEx/
Songs/
Yunyun_Syndrome_Data/
MonoBleedingEdge/
```

7. Install any custom songs you want to add. Each song should be in it's own subfolder, like so:
```
Songs/
   Song1/
      song.json
      song.ogg
      level1.json
   Song2/
      song.json
      song.ogg
      level1.json
// etc...
```
8. Restart the game again. You should now see the custom songs available in the song list. Congratulations!

# Linux / Steam Deck
For Linux users, the step is mostly the same as Windows. Follow the Windows tutorial, then afterward, follow these steps (Note: These steps are also detailed on the [BepInEx Docs](https://docs.bepinex.dev/articles/advanced/proton_wine.html)). These steps also only have to be ran once.

## Steam Deck
If you are on a Steam Deck, some nice people over at NexusMods have precompiled BepInEx for Steam Deck users. Simply download the file from [here](https://www.nexusmods.com/bombrushcyberfunk/mods/20?tab=files) and extract it into the game's root directory. You will also have to add the `WINEDLLOVERRIDES="winhttp=n,b" %command%` launch option by right-clicking on the game, clicking "Properties", and pasting the line into the launch options section.

## Prerequisites
1. [protontricks](https://github.com/Matoking/protontricks). If you use a gaming oriented distro or already use Proton, chances are you may already have this installed.

## Steps
1. Run `protontricks --gui` in your terminal
2. Select `YunYun Syndrome` from the list of games
3. Select `Select the default wineprefix` in the pop-up menu
4. Select `Run winecfg` and click OK
5. In the new `Wine configuration` window, select the `Libraries` tab
6. Select `winhttp` from the dropdown list, and click Add
7. Click Apply, and run the game. The game should now launch BepInEx
8. Continue with the YunYunLoader installation as described in the Windows steps