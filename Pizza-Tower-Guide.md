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
TLDR the process is tedious but not impossible, It requires CSharpScripting.\
The script example below is a complete example of making a new room and adding things into the room.\
If your not sure on where to put the script files read [this](https://github.com/Senjay-id/GMLoader/wiki/Modders-guide#advanced-c-scripting) again.
<details>
  <summary>Script example</summary>
  
```csharp
if (Data is null)
    throw new ScriptException("No data file is currently loaded!");

//Room variables
const string room_name = "r_myspecialroom";
const uint room_width = 512;
const uint room_height = 512;

Log.Information($"Adding {room_name}");
var r_myspecialroom = new UndertaleRoom()
{
    Name = Data.Strings.MakeString(room_name),
    Caption = Data.Strings.MakeString(""),
    Width = room_width,
    Height = room_height
};

r_myspecialroom.Flags = (UndertaleRoom.RoomEntryFlags.EnableViews | UndertaleRoom.RoomEntryFlags.IsGMS2_3 | UndertaleRoom.RoomEntryFlags.IsGMS2); //Don't change this
r_myspecialroom.Views[0].ViewWidth = 1920;
r_myspecialroom.Views[0].ViewHeight = 1080;
r_myspecialroom.Views[0].PortWidth = 1920;
r_myspecialroom.Views[0].PortHeight = 1080;

//Attach creation code to the room
var ccode = Data.Code.ByName("gml_Room_r_hub_Create");
r_myspecialroom.CreationCodeId = ccode;

//Add the rooms
Data.Rooms.Add(r_myspecialroom);
Data.GeneralInfo.RoomOrder.Add(new UndertaleResourceById<UndertaleRoom, UndertaleChunkROOM>() { Resource = r_myspecialroom });

//Add the layers for GameObjects
UndertaleRoom.Layer instancesLayer = new UndertaleRoom.Layer();
instancesLayer.LayerName = Data.Strings.MakeString(room_name + "_GameObjects_Layer");
instancesLayer.LayerId = GetLastLayerID() + 1;
instancesLayer.LayerType = UndertaleRoom.LayerType.Instances;
instancesLayer.IsVisible = true;
instancesLayer.Data = Activator.CreateInstance<UndertaleRoom.Layer.LayerInstancesData>();
r_myspecialroom.Layers.Add(instancesLayer);

//Add the GameObjects
UndertaleRoom.GameObject room_object_1 = new UndertaleRoom.GameObject();
room_object_1.ObjectDefinition = Data.GameObjects.ByName("obj_player_room_spawn");
room_object_1.X = 250;
room_object_1.Y = 250;
room_object_1.InstanceID = Data.GeneralInfo.LastObj++; //Don't change this
r_myspecialroom.GameObjects.Add(room_object_1);
instancesLayer.InstancesData.Instances.Add(room_object_1);

UndertaleRoom.GameObject room_object_2 = new UndertaleRoom.GameObject();
room_object_2.ObjectDefinition = Data.GameObjects.ByName("obj_boss_arman");
room_object_2.X = 220;
room_object_2.Y = 250;
room_object_2.InstanceID = Data.GeneralInfo.LastObj++; //Don't change this
r_myspecialroom.GameObjects.Add(room_object_2);
instancesLayer.InstancesData.Instances.Add(room_object_2);

//Add the Tiles
var layerTilesData = new UndertaleRoom.Layer.LayerTilesData();
layerTilesData.Background = Data.Backgrounds.ByName("tile_floor"); // Initialize background if needed

//The values should be the sizes of the TileData in the X and Y directions
layerTilesData.TilesX = 100;
layerTilesData.TilesY = 100;

layerTilesData.TileData = new uint[layerTilesData.TilesY][];
for (int y = 0; y < layerTilesData.TilesY; y++)
{
    layerTilesData.TileData[y] = new uint[layerTilesData.TilesX];
}

// You can use Tiled generated csv
string tileDataCSVPath = "C:\\Users\\Senjay\\Desktop\\Tiles_1_tiledata.csv";
var importedTileData = importTileData(layerTilesData.TileData, layerTilesData.TilesX, layerTilesData.TilesY, tileDataCSVPath);
layerTilesData.TileData = importedTileData;

r_myspecialroom.Layers.Add(new UndertaleRoom.Layer()
{
    LayerName = Data.Strings.MakeString(room_name + "_Tiles_Grass"),
    Data = layerTilesData,
    LayerType = UndertaleRoom.LayerType.Tiles,
    LayerDepth = 10000,
    IsVisible = true,
    LayerId = GetLastLayerID() + 1
});

//Add the Background
UndertaleRoom.Layer newBackgroundLayer = new UndertaleRoom.Layer();
newBackgroundLayer.LayerName = Data.Strings.MakeString(room_name + "_Background_Black");
newBackgroundLayer.LayerDepth = 11000;
newBackgroundLayer.LayerType = UndertaleRoom.LayerType.Background;
newBackgroundLayer.IsVisible = true;
newBackgroundLayer.LayerId = GetLastLayerID() + 1;

var newBGLayerData = Activator.CreateInstance<UndertaleRoom.Layer.LayerBackgroundData>();
newBGLayerData.Visible = true;
newBGLayerData.Color = (uint)4278190080;
newBGLayerData.AnimationSpeed = 15;

newBackgroundLayer.Data = newBGLayerData;
r_myspecialroom.Layers.Add(newBackgroundLayer);







// No need to look below this
//
uint GetLastLayerID()
{
    uint a_last_layer_id = 0;
    foreach (UndertaleRoom Room in Data.Rooms)
    {
        foreach (UndertaleRoom.Layer Layer in Room.Layers)
        {
            if (Layer.LayerId > a_last_layer_id)
                a_last_layer_id = Layer.LayerId;
        }
    }
    return a_last_layer_id;
}

uint[][] importTileData(uint[][] tileData, uint tileDataX, uint tileDataY, string filePath)
{
    if (tileDataX == 0 || tileDataY == 0)
    {
        Log.Error("Each tileData size cannot be 0");
    }
    uint[][] tileDataNew = (uint[][])tileData.Clone();
    string[] tileDataLines = File.ReadAllLines(filePath);

    if (tileDataLines?.Length != tileDataNew.Length)
    {
        Log.Error("Error - selected file line count doesn't match tile layer height.");
    }

    char delimChar = ';';
    Func<string, uint> numParseFunc = (x) => UInt32.Parse(x);
    for (int i = 0; i < tileDataLines.Length; i++)
    {
        uint[] dataRow;

        dataRow = tileDataLines[i].Split(delimChar).Select(numParseFunc).ToArray();


        /*
        if (dataRow.Length != tileDataX)
        {
            Log.Information($"Length of line {i + 1} is not equal to the tile data width.");
        }
        */

        tileDataNew[i] = dataRow;
    }
    return tileDataNew;
}

//Layer Docs https://github.com/UnderminersTeam/UndertaleModTool/blob/f7f2e7a8be20a100698d95ec2788b06da2c798f6/UndertaleModLib/Models/UndertaleRoom.cs#L1317

/*
var tile_floor = Data.Backgrounds.ByName("tile_floor");
Log.Information(tile_floor.ToString());
r_myspecialroom.Tiles.Add(new UndertaleRoom.Tile()
{
    InstanceID = Data.GeneralInfo.LastTile++,
    BackgroundDefinition = tile_floor,
    X = 0,
    Y = 0,
    SourceX = 0,
    SourceY = 0,
    Width = 16,
    Height = 16,
    TileDepth = 0
});
*/
```
  
</details>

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