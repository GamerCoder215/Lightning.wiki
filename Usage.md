# Usage
Learn how to use Lightning and the Lightning Developer API.

## Plugin Usage
Lightning is a reflection-based API, meaning you need to call methods from the [Spigot API](https://hub.spigotmc.org/javadocs/spigot/) formatted like a URL.

We will be using `localhost:30335` (default port) as an example IP (you can change the port/IP as you wish). 

### Example URLs & Response
Example URL #1

```
https://localhost:30335/class/org/bukkit/event/player/PlayerEvent
```

<details>
  <summary>Example Response #1</summary>

  ``` json

{
   "name": "PlayerEvent",
   "full_name": "org.bukkit.event.player.PlayerEvent",
   "methods": [
      {
         "name": "getPlayer",
         "parameters": [],
         "parameter_size": 0,
         "return_type": "org.bukkit.entity.Player",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerEvent",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": true,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      }
   ],
   "type": "class",
   "modifiers": {
      "synchronized": false,
      "static": false,
      "visibility": "public",
      "transient": false,
      "final": false,
      "volatile": false,
      "abstract": true,
      "strictfp": false
   },
   "annotations": [],
   "fields": [
      {
         "type": "org.bukkit.entity.Player",
         "name": "player",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "protected",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": [],
         "declaring_class": "org.bukkit.event.player.PlayerEvent"
      }
   ],
   "constructors": [
      {
         "parameters": [
            {
               "name": "arg0",
               "type": "org.bukkit.entity.Player"
            }
         ],
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": []
      },
      {
         "parameters": [
            {
               "name": "arg0",
               "type": "org.bukkit.entity.Player"
            },
            {
               "name": "arg1",
               "type": "boolean"
            }
         ],
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "package_private",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": []
      }
   ],
   "type_parameters": []
}
```
</details>

Example URL #2
```
https://localhost:30335/method/org/bukkit/Bukkit?method=methodThatDoesntExist&arg0=Hello
```

<details>
  <summary>Example Response #2</summary>
  
  ```json
  {
   "code": 400,
   "message": "No method methodThatDoesntExist"
  }
  ```

  (Of course this will work for methods that do exist)
</details>

### Class Information
You can fetch class & field information using the `/class` endpoint.

#### `field` parameter
The `field` parameter shows a specific field to get information of (if static, can show value).

#### `method` parameter
The `method` parameter shows a specific method to get information of.

The `field` parameter will be prioritized, only one or the other is permitted. If none are shown, will show entire class information.

`/class/org/bukkit/event/block/BlockEvent?field=block` 

```json
{
   "type": "org.bukkit.block.Block",
   "name": "block",
   "modifiers": {
      "synchronized": false,
      "static": false,
      "visibility": "protected",
      "transient": false,
      "final": false,
      "volatile": false,
      "abstract": false,
      "strictfp": false
   },
   "annotations": [],
   "declaring_class": "org.bukkit.event.block.BlockEvent"
}
```

`/class/org/bukkit/event/player/PlayerItemDamageEvent`
<details>
  <summary>Response</summary>


```json
{
   "name": "PlayerItemDamageEvent",
   "full_name": "org.bukkit.event.player.PlayerItemDamageEvent",
   "methods": [
      {
         "name": "getItem",
         "parameters": [],
         "parameter_size": 0,
         "return_type": "org.bukkit.inventory.ItemStack",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      },
      {
         "name": "getHandlers",
         "parameters": [],
         "parameter_size": 0,
         "return_type": "org.bukkit.event.HandlerList",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      },
      {
         "name": "isCancelled",
         "parameters": [],
         "parameter_size": 0,
         "return_type": "boolean",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      },
      {
         "name": "setDamage",
         "parameters": [
            {
               "name": "arg0",
               "type": "int"
            }
         ],
         "parameter_size": 1,
         "return_type": "void",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      },
      {
         "name": "getDamage",
         "parameters": [],
         "parameter_size": 0,
         "return_type": "int",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      },
      {
         "name": "getHandlerList",
         "parameters": [],
         "parameter_size": 0,
         "return_type": "org.bukkit.event.HandlerList",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "modifiers": {
            "synchronized": false,
            "static": true,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      },
      {
         "name": "setCancelled",
         "parameters": [
            {
               "name": "arg0",
               "type": "boolean"
            }
         ],
         "parameter_size": 1,
         "return_type": "void",
         "annotations": [],
         "type_parameters": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         }
      }
   ],
   "type": "class",
   "modifiers": {
      "synchronized": false,
      "static": false,
      "visibility": "public",
      "transient": false,
      "final": false,
      "volatile": false,
      "abstract": false,
      "strictfp": false
   },
   "annotations": [],
   "fields": [
      {
         "type": "org.bukkit.event.HandlerList",
         "name": "handlers",
         "modifiers": {
            "synchronized": false,
            "static": true,
            "visibility": "private",
            "transient": false,
            "final": true,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent",
         "value": {
            "handlerslots": {
               "LOWEST": [],
               "LOW": [],
               "NORMAL": [],
               "HIGH": [],
               "HIGHEST": [],
               "MONITOR": []
            }
         }
      },
      {
         "type": "org.bukkit.inventory.ItemStack",
         "name": "item",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "private",
            "transient": false,
            "final": true,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent"
      },
      {
         "type": "int",
         "name": "damage",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "private",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent"
      },
      {
         "type": "boolean",
         "name": "cancelled",
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "private",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": [],
         "declaring_class": "org.bukkit.event.player.PlayerItemDamageEvent"
      }
   ],
   "constructors": [
      {
         "parameters": [
            {
               "name": "arg0",
               "type": "org.bukkit.entity.Player"
            },
            {
               "name": "arg1",
               "type": "org.bukkit.inventory.ItemStack"
            },
            {
               "name": "arg2",
               "type": "int"
            }
         ],
         "modifiers": {
            "synchronized": false,
            "static": false,
            "visibility": "public",
            "transient": false,
            "final": false,
            "volatile": false,
            "abstract": false,
            "strictfp": false
         },
         "annotations": []
      }
   ],
   "type_parameters": []

}
```
</details>

### Formatting Arguments
To execute methods (`/method/` endpoint), you need to format the arguments as shown in HTTP.

Example URL: `/method/org/bukkit/entity/Player?method=sendMessage&instance=GamerCoder215&arg0=%26bSent%20From%20Lightning`

#### `method` parameter
The `method` parameter tells which method to execute.

#### `instance` parameter
The `instance` parameter tells a way of how to get the instance of the player. Most typical bukkit methods will have this pre-registered (i.e. Player object as name or UUID, World as world name), but you can register your own (see API Usage). In this case, we are sending a message to a player, so we supply the player's name. This argument is ignored if the method does not require an instance (i.e. `Bukkit.broadcastMessage`)

#### `arg[i]` parameter
The `arg[i]` parameter is the arguments inside of the method itself. In this case, the first parameter is a string to send the message, and in computer terms, 0 comes first, so the first argument is `arg0`, which is the message to be sent. This argument is not required for methods that do not required any parameters.

`%20` will be replaced with spaces, and `%26` will be replaced with `&` for Minecraft color codes.

Because this method returns `void`, the response will be null, but the response code `200` representing success.

## API Usage

### Parsing Parameters from URL
These objects/primitives are pre-registered within the plugin. See below on how to register your own types.

#### int / float / double / short / byte
`arg0=12` `arg3=19` `arg5=5F` `arg2=12D` `arg9=126`

Returns `12`, `19`, `5F` (float), `12D` (double) and `126`.

#### int[] / float[] / double[] / short[] / byte[]
`arg0=1%2012%205%2019` `arg2=5F%2012F%201023F`
(Separater is spaces or `%20`)

Returns `[1, 12, 5, 19]` and `[5F, 12F, 1024F].

#### boolean
`arg0=true` `arg2=false`

Returns `true` and `false`.

#### boolean[]
`arg1=true%20true%20false`

Returns `[true, true, false]`

#### char
`arg1=g` `arg3=l`
Returns `g` and `l`.

#### java.util.String / char[] / net.md_5.bungee.api.chat.BaseComponent / net.md_5.bungee.api.TextComponent
`arg0=ThisString` `arg6=Hello`

Returns `ThisString` and `Hello` or `[T, h, i, s, S, t, r, i, n, g]` and `[H, e, l, l, o]`. Can also return TextComponent/BaseComponent versions of this string.

Color coding formatting uses the `&` encoded in URL (%26).

Example: `arg3=%26aThis%20Is%20Green`

For spaces, use the `+` encoded character (%2B) (Case Sensitive).

Example: `arg1=This%2BHas%2BSpaces` `arg3=%26bColor%2BWith%2BSpaces`

#### java.util.UUID / org.bukkit.OfflinePlayer / org.bukkit.entity.Player
`arg1=6abb44a1-e7db-4f47-a055-ce3df830c789`

Returns `6abb44a1-e7db-4f47-a055-ce3df830c789` or the Player/OfflinePlayer with that UUID.

#### org.bukkit.entity.Player (2) / org.bukkit.command.CommandSender
`arg2=GamerCoder215` `arg3=NoobyJoob`

Returns the **online** player with this name.

#### org.bukkit.World
`arg3=world` `arg5=world_nether`

Returns the World from this World's Name.

#### org.bukkit.Material / org.bukkit.entity.SpawnCategory / org.bukkit.Particle
`arg5=GOLD_INGOT` `arg0=AIR` `arg2=AMBIENT` `arg4=BLOCK_DUST`

Returns the enum from this name.

#### org.bukkit.Location
`arg1=(world*world,x*12,y*63,z*-127)` `arg3=(world*world_nether,x*-56,y*23,z*10235,yaw*35F,pitch*40F)`

Returns the location with the given world, x, y, and z (yaw and pitch if given).

### Registering Custom Parameters
You can register custom parameters with the Lightning API. See `Setup` if you need to learn how to install it.

Example:

```java
public class Tea {
  
  private final String type;
  
  public Tea(String type) {
    this.type = type;
  }

  //...
}
```

To register your class (Example shown above), call `registerParameter()` in your onEnable() or any other initializer that would be before a request.

Your class has to be constructible from a formatted string. You can look above for examples.

```java
import me.gamercoder215.lightning.Lightning;

public void onEnable() {
  Lightning.registerParameter(Tea.class, s -> { return new Tea(s); });
}
```
In the example above, any methods that require the `Tea` argument or calling methods that require an instance of `Tea` will parse the string given into a Tea object.