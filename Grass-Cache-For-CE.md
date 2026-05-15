# Overview
When changing terrain meshes or placing new objects in exterior cells, the grass in the cell will not immediately conform to the changes. This is because grass placement is cached, this cache needs to be updated whenever an exterior cell is changed significantly. Since CE only changes a few places, it only ships the grass cache for those cells, otherwise regular GTS grass is used.

Grass cache is generated with [No Grass In Objects](https://www.nexusmods.com/skyrimspecialedition/mods/42161) (NGIO). Generating grass is a computationally expensive process, so GTS and CE cache the grass to prevent performance issues. The output cache files have the extension '.cgid', and I'll refer to the output files by that extension. After NGIO generates the cgid files, [Grass Cache Helper NG](https://www.nexusmods.com/skyrimspecialedition/mods/101095)  is used to properly show them in-game.

**You should not have Grass Cache Helper NG and NGIO enabled at the same time.**

The cgid files are named according to the worldspace and cell they're in, `{worldspace}{x}{y}.cgid`. The worldspace is just it's editor ID, but the cell part uses coordinates. If the target cell is in Skyrim (Tamriel) and has the coordinates x = 2 and y = 14, then the file will be named `Tamrielx0002y0014.cgid` There is always four characters that comprise a coordinate. The first zero gets swapped for a minus if the cell has negative coordinates. If the cell has the coordinates x = -2 and y = 1, then the file will be `Tamrielx-002y0001.cgid`. If it's x = -10 and y = -3, then it will be `Tamrielx-010y-003.cgid`

To easily find the coordinates of the cell you're in, open the console, hit Tab to switch to the cell view, and there you will find the cell coordinates. If you want an easy way to see cell borders, the [Debug Menu](https://www.nexusmods.com/skyrimspecialedition/mods/136456) mod has an option to display them.

CE only makes use of partial generation, and all the cells that have their grass changed are listed [here.](https://github.com/Hexanode0x0/GTS-Community-Edition/wiki/Cells-With-New-Grass)

# Seasons

NGIO does not support [Seasons Of Skyrim](https://www.nexusmods.com/skyrimspecialedition/mods/62861), which is what GTS uses for seasonal changes. Grass Cache Helper NG is what implements the seasonal functionality. If the cell doesn't have seasonal grass, the standard cgid file will be used.

To generate grass for a specific season, force the season in `data\SKSE\Plugins\po3_SeasonsOfSkyrim.ini`, then generate the grass with NGIO. When generating without a season, force the season to none.

Once you have all the files, you can either rename them manually or with a simple command. The naming format follows standard Seasons Of Skyrim format mixed with the cgid naming described above: `{worldspace}{x}{y}.{season}.cgid`. For winter, which is the only seasonal grass GTS has, this is `{worldspace}{x}{y}.WIN.cgid`. Winter grass for a cell in Skyrim with coordinates x = 1 and y = 2 would have the name, `Tamrielx0001y0002.WIN.cgid`

To quickly rename all files in a folder to winter, you can run `ren *.cgid *.WIN.cgid` in the command prompt. You can swap .WIN for '.SUM', '.AUT', or '.SPR' to rename for those seasons.

# NGIO Settings

When you first start the game with NGIO enabled, it will generate a GrassControl.ini file. All NGIO settings live inside that file. Single cell generation needs the following settings:
* Use-grass-cache = true
* Only-load-from-cache = false
* Updating-cache = true
* Ray-cast-texture-forms = `112D5520:Northern Roads.esp;112D5521:Northern Roads.esp;1148E3C8:Northern Roads.esp;110425FE:Northern Roads.esp;1105190C:Northern Roads.esp;110A7B23:Northern Roads.esp;112C6203:Northern Roads.esp;112D551F:Northern Roads.esp;112DA624:Northern Roads.esp;112DF729:Northern Roads.esp;112DF72A:Northern Roads.esp;112DF72B:Northern Roads.esp;113684BB:Northern Roads.esp`

Ray-cast-texture-forms is used to prevent grass from generating on certain terrain textures. GTS uses Northern Roads, so we must tell NGIO to not generate grass on the road textures.

The Max-Failures setting is used to tell NGIO how may times it should try generating grass, as it's not always successful. When NGIO fails, it will leave a .fail file behind. You can safely remove it if the corresponding cgid file exists.

# Generating

Once NGIO settings are set up, and Grass Cache Helper NG is disabled, go into `data\grass\` and delete the outdated cgid files. Afterwards, start the game, and load into the cell to generate the grass. You don't need to load a save or make a character. Simply run `cow {worldspace} {x} {y}`. For a cell in Skyrim with the coordinates x = 2 and y = 14, the command would be `cow tamriel 2 14`.

When generating seasonal grass, the grass outside the target cell will appear to be incorrect grass for the season. This is because Grass Cache Helper NG is what handles seasonal swaps for already generated grass, and it needs to be disabled for NGIO. You only should care about the grass in the cell you're updating.

For GTS and CE, you need one generation with no seasons, and another with forced winter. Only the winter files should be renamed, the none case should be left as plain cgid.

The output cgid files will be stored in `data\grass\`. Copy them to your patch, and rename them if it's seasonal grass.

# Full Generation

CE does not make use of full grass generation, only partial. Unless you're making a full graphical overhaul, you should also stick to single cell generation. If you wish to regenerate all grass, you need to set the following settings for NGIO:
* Use-grass-cache = true
* Only-load-from-cache = true
* Updating-cache = false
* Ray-cast-texture-forms = `112D5520:Northern Roads.esp;112D5521:Northern Roads.esp;1148E3C8:Northern Roads.esp;110425FE:Northern Roads.esp;1105190C:Northern Roads.esp;110A7B23:Northern Roads.esp;112C6203:Northern Roads.esp;112D551F:Northern Roads.esp;112DA624:Northern Roads.esp;112DF729:Northern Roads.esp;112DF72A:Northern Roads.esp;112DF72B:Northern Roads.esp;113684BB:Northern Roads.esp`

To massively speed up generation, you can fill in the Only-pregenerate-world-spaces setting with the worldspaces that need the grass. The 'List worldspaces with grass' xEdit script, which can be found on Nexus, will give you the needed string for this setting.

To start full generation, create an empty file named 'PrecacheGrass.txt' in the folder where SkyrimSE.exe is. This will tell NGIO to generate all grass when you next start Skyrim. Unlike single cell, this is all automatic. However, the game will crash during generation, this is entirely expected. Simply start Skyrim again and NGIO will resume where it left off.