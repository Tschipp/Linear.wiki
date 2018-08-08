Linear can be configured using Crafttweaker

# Methods
```
/**
 * Enables the given BuildMode for the specified player. 
 * Doesn't do anything if the BuildMode is already enabled.
 */
mods.linear.enableBuildMode(IPlayer player, String buildMode)
```
```
/**
 * Enables the given BuildMode for the specified player. 
 * Doesn't do anything if the BuildMode is already disabled.
 */
mods.linear.disableBuildMode(IPlayer player, String buildMode)
```
```
/**
 * Clears all enabled BuildModes for the player and sets the current BuildMode to null.
 */
mods.linear.clearBuildModes(IPlayer player)
```
```
/**
 * Enables all BuildModes for the player.
 */
mods.linear.enableAllBuildModes(IPlayer player)
```
```
/**
 * Sets the player's current BuildMode.
 */
mods.linear.setCurrentBuildMode(IPlayer player, String buildMode)
```
```
/**
 * Gets the player's current BuildMode.
 * returns currentBuildMode (String)
 */
mods.linear.getCurrentBuildMode(IPlayer player)
```
```
/**
 * Sets the player's usesConfigValues value.
 * Is used to reset the player's data to default config values.
 */
mods.linear.setUsesConfigValues(IPlayer player, boolean usesConfigs)
```
```
/**
 * Sets the player's placement range for the specified gamemode.
 * The gamemode can either be "survival" or "creative".
 */
mods.linear.setPlacementRange(IPlayer player, String gamemode, double range)
```
```
/**
 * Gets the player's placement range for the specified gamemode.
 * The gamemode can either be "survival" or "creative".
 * returns placementRange (double)
 */
mods.linear.getPlacementRange(IPlayer player, String gamemode)
```
```
/**
 * Specifies whether or not the player can place blocks in midair in the specified gamemode.
 * The gamemode can either be "survival" or "creative".
 */
mods.linear.setCanPlaceInMidair(IPlayer player, String gamemode, boolean canPlace)
```
```
/**
 * Gets whether or not the player can place blocks in midair in the specified gamemode.
 * The gamemode can either be "survival" or "creative".
 * returns canPlace (boolean)
 */
mods.linear.getCanPlaceInMidair(IPlayer player, String gamemode)
```
```
/**
 * Sets the maximum amount of blocks that can be placed at once (in survival).
 */
mods.linear.setMaxBlocksPlaced(IPlayer player, int maxPlaced)
```
```
/**
 * Gets the maximum amount of blocks that can be placed at once (in survival).
 * returns maxPlaced (int)
 */
mods.linear.getMaxBlocksPlaced(IPlayer player)
```
```
/**
 * Sets the maximum placement distance for blocks (in survival).
 */
mods.linear.setMaxPlacementDistance(IPlayer player, double maxDistance)
```
```
/**
 * Gets the maximum placement distance for blocks (in survival).
 * returns maxDistance (double)
 */
mods.linear.getMaxPlacementDistance(IPlayer player)
```

# What is the difference between placementRange and placementDistance?
PlacementRange refers to the reach distance of the player, whereas
placementDistance refers to the maximum distance that the player can have to a block
for that block to get placed.

# BuildModes
These are the names for the BuildMode variables used in the commands.
```
Line (3 Axes): "line_3_axes"
Line (2 Axes): "line_2_axes" 
Line (1 Axis): "line_1_axis"  
Wall (3 Axes): "wall_3_axes" 
Wall (2 Axes): "wall_2_axes" 
```

# Examples
```
events.onPlayerCrafted(function(event as crafttweaker.event.PlayerCraftedEvent){
    var player = event.player;
	var name = event.output.definition.id;
		
	if(name == "minecraft:crafting_table")
	{
		mods.linear.setMaxPlacementDistance(player, 50);
	}
	else if(name == "minecraft:wool")
	{
		mods.linear.clearBuildModes(player);
	}
	else if(name == "minecraft:planks")
	{
		mods.linear.setPlacementRange(player, "survival", mods.linear.getPlacementRange(player, "survival") + 10);
	}
	else if(name == "minecraft:sandstone")
	{
		mods.linear.setPlacementRange(player, "creative", mods.linear.getPlacementRange(player, "creative") + 20);
	}
	else if(name == "minecraft:clay")
	{
		mods.linear.setCanPlaceInMidair(player, "creative", false);
	}
	else if(name == "minecraft:snow")
	{
		mods.linear.setCanPlaceInMidair(player, "survival", true);
	}
});
```


