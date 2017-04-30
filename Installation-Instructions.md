### Forge 1.10.2 (Single Player)

1. Download and install the latest recommended for [forge ](http://files.minecraftforge.net/maven/net/minecraftforge/forge/index_1.7.10.html) 1.10.2 and run Minecraft once to make sure everything works.

2. Download [Biome Bundle](https://minecraft.curseforge.com/projects/biome-bundle) and put the .jar (along with the [OpenTerrainGenerator.jar](https://minecraft.curseforge.com/projects/open-terrain-generator)) in the .minecraft/mods folder.

3. Now that everything is installed you can create a new world, simply choose 'Biome Bundle' on the normal world creation screen.


### Forge 1.10.2 (Server)

1. Ensure Forge is installed on the server and that both Biome Bundle and Open Terrain Generator's .jar files are in the mods folder inside the server directory.
2. Go to the server.properties file and set level-type to OTG and ensure level-name is set to Biome Bundle.

If you have already generated any chunks with vanilla or other world settings, delete the level.dat of your main world to get one with the correct level type. 


### CraftBukkit, Spigot and Cauldron servers (1.10.2)

Tutorial for setting up a Spigot server [here](http://minecraft.gamepedia.com/Tutorials/Setting_up_a_Spigot_server).
1. Set up the server in the normal way.
2. Download and put the [Open Terrain Generator .jar](https://minecraft.curseforge.com/projects/open-terrain-generator) into the server's plugins folder.
3. Run the server once to create the /plugins/OpenTerrainGenerator/worlds folder (delete the world afterwards).
4. Download Biome Bundle from the github link [here](https://github.com/BiomeBundle/BiomeBundle/releases/tag/Bukkit5.0) and put the Biome Bundle folder into your /plugins/OpenTerrainGenerator/worlds folder.

After you have installed it, you must then activate it for your world. If you don't have a multiworld management plugin like Multiverse, add the following to your bukkit.yml to enable Open Terrain Generator and Biome Bundle for the default world:
***
      worlds:

        Biome Bundle:

          generator: OpenTerrainGenerator
***

Other Tips
OTG doesn't require your players to have the singleplayer (forge) version installed (meaning vanilla clients can connect), but they will get some more features if they have it. (See [FAQ](https://sites.google.com/site/biomebundle/faq) for more details).