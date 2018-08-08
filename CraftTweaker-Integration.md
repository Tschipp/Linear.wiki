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
 * Sets the player's current BuildMode
 */
mods.linear.setCurrentBuildMode(IPlayer player, String buildMode)
```


# BuildModes
```
Line (3 Axes): "line_3_axes"
Line (2 Axes): "line_2_axes" 
Line (1 Axis): "line_1_axis"  
Wall (3 Axes): "wall_3_axes" 
Wall (2 Axes): "wall_2_axes" 
```
