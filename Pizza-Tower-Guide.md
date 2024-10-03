This guide assumes that your familiar with [UndertaleModTool](https://github.com/UnderminersTeam/UndertaleModTool) and [GMLoader](https://github.com/Senjay-id/GMLoader/wiki/Modders-guide)

# Requirement
[.NET runtime 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) - for the filediff utility

## Converting xdelta mods

### Extracting modded files
Open the vanilla data.win and extract their resources using the resource unpackers scripts. The resources can either be code, textures, audio, etc.
put all their content in one directory that you can name them "VanillaFiles".

Open the modified data.win and extract their resources using the resource unpackers scripts. The resources can either be code, textures, audio, etc.
put all their content in one directory that you can name them "ModdedFiles".

[Filediff](https://github.com/user-attachments/files/17198723/Filediff.zip) Download and extract the Filediff utility tool then open the executable.\
Choose the first folder that you named VanillaFiles, then choose the second folder that you named ModdedFiles.

After the process is complete it will output the modified files into the output folder located at the Filediff folder.

### Converting the resource files to make GMLoader recognize them

**.GML files**\
Copy all the gml files from the output into Pizza Tower\mods\code

**Texture files**\
You will need to convert the sprite into [strip format](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Sprite_Properties/Sprite_Strips.htm) and assign the sprite properties manually, refer to [here](https://github.com/Senjay-id/GMLoader/wiki/Modders-guide#importtexture).\
Copy all the .png texture files into Pizza Tower\mods\textures\
Copy all the background/tilesets files into Pizza Tower\mods\backgrounds

**Audio files**\
I haven't made audio importer for GMLoader, please utilize [External Audio Framework](https://www.nexusmods.com/pizzatower/mods/6) at the moment

**Room files**\
TBA - the process is quite complex an requies C# Scripting, you can contact me if your really determined to convert them.

After adding the files, just run GMLoader to patch the data with the modded files.