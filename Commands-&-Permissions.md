# Player commands
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
| /biome  | `biomemastery.player` | Negate this to stop the command showing in tab complete | true |
| /biome  | `biomemastery.player.command` | Negate this to remove access to all of the following commands | true |
| /biome info [page] | | Shows your biome levels | |
| /biome info [biome] | | Shows more in-depth details about a particular biome | |
| /biome info [player] [page] | `biomemastery.player.others` | Shows biome levels of the specified player | true |
| /biome info [biome] [player] | `biomemastery.player.others` | Shows in-depth details about a particular biome of the specified player | true |
| /biome reward [biome] [level] | | Toggles a reward (Used for the multi-use rewards) | |

# Admin commands
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
| /abiome | `biomemastery.admin` | Allows access to the command | op |
| /abiome version | | Returns the current plugin version | |
| /abiome list worlds | | Lists all the enabled worlds | |
| /abiome enable\|disable [world] | | Adds/Removes the world from the config. The server must be restarted for it to take effect | |
| /abiome list biomes | | Lists all the enabled biomes | |
| /abiome enable\|disable [biome] | | Adds/Removes the biome from the config. The server must be restarted for it to take effect | |
| /abiome setlevel [player] [biome] [amount] | | Set a players biome level | |
| /abiome addlevel[player] [biome] [amount] | | Add a whole level to a players biome level | |
| /abiome removelevel [player] [biome] [amount] | | Remove a whole level a players biome level | |
| /abiome setprogress [player] [biome] [amount] | | Set the players progress for the specified biome | |
| /abiome addprogress [player] [biome] [amount] | | Add to the players progress for the specified biome | |
| /abiome removeprogress [player] [biome] [amount] | | Remove from the players progress for the specified biome| |
| /abiome reload | `biomemastery.reload` | Reloads the plugin | op |
| /abiome reset [player] | `biomemastery.reset` | Resets all of the players data | op |
| /abiome reset [player] [biome] | `biomemastery.reset` | Clears all of the players data for a specified biome | op |