If you need a clean copy of the config, get it [here](https://github.com/Soapiee/BiomeMastery/blob/master/core/src/main/resources/config.yml)

# Database intergration (MySQL)

    database:
      enabled: true
      host: "localhost"
      port: 3306
      database: "biomemastery"
      username: "username"
      password: "password"

To use file storage, set "enabled" to false:  
`enabled: false`

# Settings
    settings:
      update_interval: 360
      command_cooldown: 5
      plugin_update_notification: true
      language: lang_en
      levelup_sound: BLOCK_AMETHYST_CLUSTER_BREAK

___
### Update interval
    update_interval: 360 
Default: 60  
Specify how often you want players data to be updated. Basically how often they are checked for being inside a valid biome, and how often they are checked for levelling up.
The lower the time, the less delay in rewards being given, but the more pressure of your server.  
This will also set the update delay for PAPI placeholders.

___
### Command cooldown
    command_cooldown: 10  
Default: 3  
There needs to be a cooldown applied to the following commands:  
`/biome info` + `/biome info [biome]` + `/biome info [player]` + `/biome info [biome] [player]`  
Define what you want the cooldown to be, in seconds.

___
### Update Notification
    plugin_update_notification: false  
Default: true  
Do you want there to be notifications when there is an update available?  
This includes one sent in console on server startup, and one sent to admins when they log in.

___
### Language
    language: lang_nl
Default: `lang_en`  
Valid languages: `lang_en`, `lang_es`, `lang_nl`, `lang_fr`, `lang_de`  
[Added in version 1.0.8]

___
### Level Up Sound
    levelup_sound: BLOCK_AMETHYST_CLUSTER_BREAK
Default: null  
If you would like a sound to be played when a player levels up in a biome, set one here. If you do not want a sound, set to `null`.  
Find valid sounds here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html

___
### Biomes per page
    biomes_per_page: 10
Default: 5  
How many biomes would you like to be displayed per page, when using the `/biome info` command.

# Default Biome Settings:
    enabled_worlds:
      - 'world'

    use_blacklist_as_whitelist: false
    biomes_blacklist:
      - PLAINS

    levels:
      '1':
        type: singular # Valid types: singular or multi-use (Only needed for potion + effect reward types)
        target_duration: 60 # seconds
        reward_type: potion # Valid types: potion, effect, item, permission, command, experience, currency, null
        reward_item: jump:2 #potion effect:amplifier:duration
      '2':
        target_duration: 60
        reward_type: item
        reward_item: # can be a list or singular
        - oak_planks:64 
        - golden_apple:1

___
### Enabled worlds
    enabled_worlds:
      - 'world'
      - 'the_nether'
Does what it says on the tin. List the worlds you want the plugin to work in.  

___
### Use Blacklist as Whitelist
    use_blacklist_as_whitelist: false
Default: false  
If you want to use the list as a whitelist, switch this to true

___
### Biome (Black/White) List
    biomes_blacklist:
      - PLAINS
      - NETHER_WASTES
      - FOREST
If you want an empty list, format it this way: `biomes_blacklist: []`  
When the "_Use Blacklist as Whitelist_" (above) setting is **false** > List all of the biomes you want to disable here.  
When the "_Use Blacklist as Whitelist_" (above) setting is **true** > List all of the biomes you want to enable here.  

___
### Levels
Define the default levels for every biome that is not defined in the "biome" section (below).
Any Biome that is not specifically defined, will have the rewards that you configure here.

# Biomes
<details><summary>Biomes config.yml section</summary>
    <pre>
    biomes:
      FOREST:
        '1':
          type: multi-use # Valid types: singular or multi-use (Only needed for potion + effect reward types)
          target_duration: 60 # seconds
          reward_type: potion # Valid types: potion, effect, item, permission, command, experience, currency, null
          reward_item: jump:2 #potion effect:amplifier:duration
        '2':
          target_duration: 60
          reward_type: item
          reward_item: apple:5 # material:quantity
      PLAINS:
        '1':
          target_duration: 60 # seconds
          reward_type: item
          reward_item: apple:5
        '2':
          target_duration: 60
          reward_type: currency
          reward_item: 2000 # Amount
        '3':
          target_duration: 60
          reward_type: command
          reward_item: give %player% apple 2 # use placeholder %player%
          reward_description: '&dCustom &6command' # 'reward_description' only valid on command reward types
        '4':
          target_duration: 60
          reward_type: experience
          reward_item: 10 # How many experience levels to give
      FLOWER_FOREST:
        '1':
          type: singular
          target_duration: 60
          reward_type: potion
          reward_item: jump:2</pre>
   </details>

## General Format
      FLOWER_FOREST:
        '1':
          target_duration: 60
          reward_type: potion
          reward_item: jump:2
| Field  | Description |
| ------------- | ------------- |
| `FLOWER_FOREST:` | This must be a [valid Bukkit Biome](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html) |
| `'1'` | The level number |
| `target_duration:` | Threshold to achieve this level/reward (in seconds) |
| `reward_type:` | Valid Types: `potion`, `effect`, `command`, `permission`, `item`, `currency`, `experience`, and `null` |
| `reward_item:` | The actual reward. The format is different here, depending on the reward_type |

## Rewards
### Potion
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          type: multi-use
          target_duration: 60
          reward_type: potion
          reward_item: jump:2</pre>
   </details>
<details><summary>Example 2</summary>
    <pre>
      PLAINS:
        '1':
          type: singular
          target_duration: 60
          reward_type: potion
          reward_item: strength:1</pre>
   </details>  

| Field  | Description |
| ------------- | ------------- |
| `type:` | Valid options: `multi-use` or `singular` |
| `reward_item:` | `POTION:AMPLIFIER` Find valid [1.16 - 1.20 Potions here](https://helpch.at/docs/1.16.5/org/bukkit/potion/PotionType.html) or [1.21+ Potions here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html) |

___  
### Effect
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          type: multi-use
          target_duration: 900
          reward_type: effect
          reward_item: </pre>
   </details>
<details><summary>Example 2</summary>
    <pre>
      PLAINS:
        '1':
          type: singular
          target_duration: 600
          reward_type: effect
          reward_item: </pre>
   </details>  

| Field  | Description |
| ------------- | ------------- |
| `type:` | Valid options: `multi-use` or `singular` |
| `reward_item:` | See [effects](https://github.com/Soapiee/BiomeMastery/wiki/Effects) for valid options |

___
### Command
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 180
          reward_type: command
          reward_description: '&dCustom &6Description'
          reward_item: give %player% apple 2</pre>
   </details>
<details><summary>Example 2</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 3600
          reward_type: command
          reward_description: '#D13F21Custom'
          reward_item: 
          - give %player% apple 2
          - give %player% apple 2</pre>
   </details>  

| Field  | Description |
| ------------- | ------------- |
| `reward_description:` | This description will be shown in the reward activation message. Colour code + hex codes will work here |
| `reward_item:` | Use the placeholder `%player%` to use the players name (Can be a list) |

___
### Item
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 7200
          reward_type: item
          reward_item: apple:5</pre>
   </details>
<details><summary>Example 2</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 600
          reward_type: item
          reward_item: 
          - dirt:64
          - oak_plank:32</pre>
   </details>  

| Field  | Description |
| ------------- | ------------- |
| `reward_item:` | `MATERIAL:QUANTITY` Find valid [Materials here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) (Can be a list) |

___
### Experience
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 240
          reward_type: experience
          reward_item: 5</pre>
   </details>
<details><summary>Example 2</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 60
          reward_type: experience
          reward_item: 20</pre>
   </details>  

| Field  | Description |
| ------------- | ------------- |
| `reward_item:` | Amount in levels |

___
### Currency
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 200
          reward_type: currency
          reward_item: 200</pre>
   </details>
<details><summary>Example 2</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 300
          reward_type: currency
          reward_item: 1000.50</pre>
   </details>  
You need to have Vault installed for Currency rewards to work.

___
### Permission
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 3600
          reward_type: permission
          reward_item: permission.one</pre>
   </details>
<details><summary>Example 2</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 7200
          reward_type: permission
          reward_item:
          - permission.one
          - permission.two</pre>
   </details>  

| Field  | Description |
| ------------- | ------------- |
| `reward_item:` | (Can be a list) |  

You need to have Vault installed for Permission rewards to work.

___
### No reward
<details><summary>Example 1</summary>
    <pre>
      PLAINS:
        '1':
          target_duration: 7200
          reward_type: null</pre>
   </details>  
Use this if you do not want to give a reward for this level
