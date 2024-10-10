This guide assumes that your familiar with [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool) and [GMLoader](https://github.com/Senjay-id/GMLoader/wiki/Modders-guide)

# Requirement
* data.win that's already been patched with xdelta
* [.NET runtime 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) - for the filediff and xxHash utility

## Converting xdelta mods

### Extracting vanilla resource files
* Run GMLoader.exe atleast once so that it generates a backup.win
* Open GMLoader's configuration file named **GMLoader.ini** then change the value of **ExportMode** to true.
* Copy and paste backup.win elsewhere, rename it to **export.win** then move it into the game folder.
* Run GMLoader.exe again to extract the game resource files, it will output them into a folder named **Export**.
* Rename the Export folder into vanilla_export.

### Extracting modded resource files
* Make sure you have the modded data.win that's already been patched with xdelta.
* Rename the modded data.win into export.win and move it to the game folder, overwrite the file if asked.
* Run GMLoader.exe again to extract the modded resource files, it will output them into a folder named **Export**.
* Rename the Export folder into modded_export.

Navigate to the game folder, then **GMLoader - Utility** then run **GMLoader - Filediff.exe**\
When asked for the vanilla folder, choose vanilla_export\
When asked for the modded folder, choose modded_export

After the process is complete it will dump the clean mod files into the **output** folder located inside the **GMLoader - Utility** folder.

### Converting the resource files to make GMLoader recognize them

**.GML files**\
Move all the .gml files from the Exported_Code into mods\code\
If you have collision file, you will need to move them into mods\code\collision

**GameObject files**\
This depends on whether your modifying an existing GameObjects or adding a new GameObjects.\
If your adding a new GameObjects then move the config files from Exported_GameObjects into mods\config\new_object\
If your modifying an existing GameObjects then move the config files into mods\config\existing_object

**Texture files**\
Copy all the content from Exported_Sprites into mods\textures\
Please exercise caution that sometimes Filediff will copy wrong texture files that's using the no-strip style.

**Audio files**\
[External Audio Framework](https://gamebanana.com/mods/547707) is required.\
Copy all the .wav or .ogg files into mods\sounds\
The filename without extension will be used, here's an example code of playing an audio file named **snd_jumping.wav**
```gml
var sound = ds_map_find_value(global.audio_map, "snd_jumping");
audio_play_sound(sound, 25, true);
```
WAV files are uncompressed(low cpu, high memory) and OGG files are compressed(high cpu, low memory)\
Use WAV files for sound that plays oftenly like footstep sound.\
Use OGG files for sound that's lengthy like stage music.

**Room files**\
TBA - the process is quite complex and requires C# Scripting, you may contact me for further details.

**.bank audio files**\
You can place all .xdelta bank files patches at mods\xdelta\
GMLoader will automatically make backup of the bank file and patch the bank files, make sure their filename is appended with ".xdelta" at the end of the filename.\
(for example: "music.bank.xdelta")

**After converting the files, don't forget to open the GMLoader.ini and switch the ExportMode to false.**\
**Then run GMLoader.exe to patch the game's data**

### Packaging mod files
A good practice to package the mod files is to package them as if they will work when the archive is extracted as is to the game folder.\
```
mymod.zip
├── mods
│   ├── code
│   │   ├── mycode.gml
│   │   └── myothercode.gml
│   └── textures
│       ├── mytexture_f1_x0_y0.png
│       └── myothertexture_f7_x59_y33.png
└── lang
    └── english.txt
```