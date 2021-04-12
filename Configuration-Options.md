### WIP
<!--
#### Scale Type toggles

Option: `scaledFallDamage`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent fall damage from being affected by the `pehkui:motion` scale type.

Option: `scaledMotion`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent movement speed from being affected by the `pehkui:motion` scale type.

Option: `scaledReach`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent reach distance from being affected by the `pehkui:reach` scale type.

Option: `scaledAttack`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent attack damage from being affected by the `pehkui:attack` scale type.

Option: `scaledDefense`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent damage resistance from being affected by the `pehkui:defense` scale type.

Option: `scaledHealth`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent health from being affected by the `pehkui:health` scale type.

Option: `scaledItemDrops`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent dropped items from being affected by the scale of the entity that dropped them.

Option: `scaledProjectiles`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent projectiles from being affected by the scale of the entity that shot them.

Option: `scaledExplosions`  
Type: `true`/`false`  
Default: `true`  
Description: Set to false to prevent explosions from being affected by the scale of the entity that exploded.

#### Respawning

Option: `keepAllScalesOnRespawn`  
Type: `true`/`false`  
Default: `false`  
Description: Set to true and dying will not reset a player's scales.

Option: `scalesKeptOnRespawn`  
Type: Array of scale type ID `string`s  
Default: `[]`  
Description: Add a scale type ID to this array and it won't be reset when a player respawns.
Example: `[ "pehkui:height", "pehkui:width" ]` will not reset the player's width and height scales upon respawning.

#### Collision

Option: `accurateNetherPortals`  
Type: `true`/`false`  
Default: `true`  
Description: Setting this to true will make Nether Portals require an entity to be inside the portal block itself to be teleported instead of inside the block space.

Option: `largeScaleCollisionThreshold`  
Type: Floating point number  
Default: `26.0`  
Description: If the scale of an entity is (approximately) above this value, certain types of collision-related operations are disabled to help with performance.

#### Rendering

Option: `minimumCameraDepth`  
Type: Floating point number  
Default: `0.001`  
Description: Depth of the camera's view box matrix. Affects how small one can be before things stop rendering.

->