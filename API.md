##### Content page
1. [Basic concepts](#basic)
2. [Spigot side](#spigot)
3. [BungeeCord side](#bungee)
4. [Events](#events)

## <a name="basic">Basic concepts</a>

Each player in the plugin is stored by an object `SkinPlayer`. This interface contains methods for installing, updating, refreshing the skin, and also has all the getters and setters for checking some data.
Skin exists as an object of the class `Skin`.
You can create a new skin object, use constructor:

```java
new Skin(String value, String signature);
```
or using static method
```java
Skin.of(String value, String signature);
```

> **Note**: `Skin` is immutable. Once you define it, you cannot change it in the future.

`SkinsAPI` is the general interface for interacting with the API. It contains many methods. There is description of most useful:

`getPlayer` - Get SkinPlayer object by name or UUID  
`setCustomSkin` - Set the player a self-created skin  
`setSkinFromImage` - Set player skin by nickname  
`setSkinFromName` - Set the player skin by the image link  
`resetSkin` - Reset skin to player  
`getPlayerHead` - Get a player’s head with a skin. Convert it to ItemStack can be a utility `Heads.toItemStack(Head head)`  
`savePlayer` - Save player to database  
`buildPlayer` - Create a new SkinPlayer wrapper for the native (spigot or bungeecord) player.  
`showPreview` - Show skin preview using NPC.

Installing skins in the plugin is implemented using queues. Every time you run the skin installation method, your request is added to the queue. The queue manager once a certain time takes a request from the queue and processes it. It should be known to understand why it takes 2-5 seconds between calling the method and updating the skin.

The method `setCustomSkin` does not use the queue and just apply and save the skin for the player.

## <a name="spigot">Spigot side</a>

You can get the object of the SkinsAPI class through the Bukkit service manager:

```java
getServer().getServicesManager().getRegistration(SkinsAPI.class).getProvider();
```

#### Code example for setting skin to player
```java
SkinsAPI api = getSkinsAPI();

SkinPlayer player = api.getPlayer("vasya");
Skin skin = new Skin("<texture here>", "<signature here>");
api.setCustomSkin(player, skin);
```

This example does not use a queue manager, because in this case, the skin texture and signature are known, and do not require requests for the Mojang server.

## <a name="bungee">BungeeCord side</a>

If you what to use CSM API in BungeeCord plugin, you need to get SkinsAPI instance using the next code:

```java
BungeeSkinsManager plugin = (BungeeSkinsManager) getProxy().getPluginManager().getPlugin("CustomSkinsManager");
SkinsAPI<ProxiedPlayer> api = plugin.getApi();
```

All the next actions are similar.

```java
SkinsAPI<ProxiedPlayer> api = getSkinsAPI();
SkinPlayer player = api.getPlayer("Player");
Skin skin = new Skin("<texture here>", "<signature here>");
api.setCustomSkin(player, skin);
```

## <a name="events">Events</a>

There are special events to control skin changing process.

* `SkinChangeEvent` - Called before skin change. You can change skin that will be applied for player. Also can be cancelled.
* `SkinChangedEvent` - Called after skin change. This just signal event. Cannot be cancelled. Contains old and new player's skins.
* `SkinResetEvent` - Called before skin reset. Contains old player's skin. Can be cancelled.

This events available on all platforms that CSM supports (Spigot/BungeeCord/Velocity).