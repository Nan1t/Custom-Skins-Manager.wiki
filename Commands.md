##### Content page
1. [Skins](#skins)
2. [Skulls](#skulls)
3. [Preview](#preview)
4. [Admin commands](#admin)

### <a name="skins">General skin commands</a>

`/skin` - Get help

**Permission**: none

`/skin player <player>` - Set skin using the name of the premium account  

**Permission**: `csm.skin.player`

`/skin url <link to image> [slim]` - Set skin using the link to the image. A slim model is optional  

**Permission**: `csm.skin.url`

`/skin reset` - Reset skin and set to default  

**Permission**: `csm.skin.reset`

`/skin menu` - Open a skins menu

**Permission**: `csm.skin.menu`

### <a name="skulls">Get a player skull</a>

`/skull player <player>` - Get the player’s head with skin

**Permission**: `csm.skull.player`

`/skull url <player>` - Get the player’s head with skin by the link to image

**Permission**: `csm.skull.url`

`/skull to from <player> <name>` - Give the player's skull with skin by name to another player  
`/skull to url <player> <url>` - Give the player's skull with skin by image to another player

**Permission**: `csm.skull.to`

### <a name="preview">Skin preview</a>

`/skin preview <player> <texture> <signature> [permission]` - Show skin preview for <player>. You can specify some permission to allow or disallow player use this skin.

**Permission**: `csm.skin.preview`

### <a name="admin">Admin commands</a>


`/skin to from <player> <name>` - Set skin from name to <player>.  
`/skin to url <player> <url> [slim]` - Set skin from image to <player>. Slim model is optional.  
`/skin to set <player> <texture> <signature>` - Set skin from texture/signature to <player>. This command is more quick that previous, because does not uses queue.  
`/skin to reset <player>` - Reset player's skin to default

**Permission**: `csm.skin.to`
