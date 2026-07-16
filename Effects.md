# Available Effects  
1. `FREEFOOD` [🔗](https://github.com/Soapiee/BiomeMastery/wiki/Effects#freefood)
2. `SPEEDSWIMMER` [🔗](https://github.com/Soapiee/BiomeMastery/wiki/Effects#speedswimmer)
3. `LAVASWIMMER` [🔗](https://github.com/Soapiee/BiomeMastery/wiki/Effects#lavaswimmer)

# General Format
If you need a clean copy of the file, get it [here](https://github.com/Soapiee/BiomeMastery/blob/master/core/src/main/resources/effects.yml)  

    FREEFOOD:
      friendly_name: "&aFree Food"
      activation_sound: BLOCK_ANVIL_LAND
      effect_conflicts:
        - LAVASWIMMER
| Field  | Description |
| ------------- | ------------- |
| `FREEFOOD:` | This must be a valid type, in CAPITALS |
| `friendly_name` | You may use Minecraft colour codes, and hex codes here (`"#01d54aHello World"`). This is the name that players will see, name it whatever you want. |
| `activation_sound` | If you would like a sound to be played when the effect is activated, enter it here. Set to `null` if you do not want one. Find valid [sounds here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) |
| `effect_conflicts:` | Leave it empty if you do not want any `effect_conflicts: []`. You must list valid effects here |

## Effect Specific Formats
### FREEFOOD
Restores food to the player. You can set the amount of food to be given, and how often it should be applied.  

    FREEFOOD:
      friendly_name: "&aFree Food"
      activation_sound: null
      cooldown: 10 #
      hunger_to_restore: 1
      effect_conflicts: []
  
| Field  | Description |
| ------------- | ------------- |
| `cooldown:` | in Seconds. Minimum is 1. Default = 10 |
| `hunger_to_restore:` | A whole number between 1 and 20. Default = 1 |

___
### SPEEDSWIMMER
This allows the player to swim faster in **water** only.  

    SPEEDSWIMMER:
      friendly_name: "&bSpeed Swimmer"
      activation_sound: null
      speed: 0.4
      effect_conflicts: []
  
| Field  | Description |
| ------------- | ------------- |
| `speed:` | Between 0.1 and 1.0. Default = 0.4 |

___
### LAVASWIMMER
This allows the player to swim faster in **lava**.  

    LAVASWIMMER:
      friendly_name: "&6Lava Swimmer"
      activation_sound: null
      speed: 10
      effect_conflicts: []
  
| Field  | Description |
| ------------- | ------------- |
| `speed:` | A whole number between 10 and 50. Default = 10 |