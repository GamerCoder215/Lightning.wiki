# Usage
Learn how to use Lightning and the Lightning Developer API.

## Plugin Usage
Lightning is a reflection-based API, meaning you need to call methods from the [Spigot API](https://hub.spigotmc.org/javadocs/spigot/) formatted like a URL.

We will be using `localhost:25565` as an example IP (you can change the port/IP as you wish). 

### Example URLs & Response
Example URL #1

```
https://localhost:25565/class/org/bukkit/event/player/PlayerEvent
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
https://localhost:25565/method/org/bukkit/Bukkit?method=methodThatDoesntExist&arg0=Hello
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

Example URL: `/method/org/bukkit/entity/Player?method=sendMessage&instance=GamerCoder215&arg0=Sent%20From%20Lightning`

#### `method` parameter
The `method` parameter tells which method to execute.

#### `instance` parameter
The `instance` parameter tells a way of how to get the instance of the player. Most typical bukkit methods will have this pre-registered (i.e. Player object as name or UUID, World as world name), but you can register your own (see API Usage). In this case, we are sending a message to a player, so we supply the player's name. This argument is ignored if the method does not require an instance (i.e. `Bukkit.broadcastMessage`)

#### `arg[i]` parameter
The `arg[i]` parameter is the arguments inside of the method itself. In this case, the first parameter is a string to send the message, and in computer terms, 0 comes first, so the first argument is `arg0`, which is the message to be sent. This argument is not required for methods that do not required any parameters.

Because this method returns `void`, the response will be null, but the response code `200` representing success.

## API Usage

### Registering Parameters

#### `java.util.String`
`arg0=ThisString`

Returns `ThisString`.

### Registering Custom Parameters
You can register custom parameters with the Lightning API. See `Setup` if you need to learn how to install.