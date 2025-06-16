# FactionsChat

Welcome to the FactionsChat Wiki! 

FactionsChat is a Minecraft Spigot/Paper server plugin that integrates with Factions to provide advanced chat channels for faction-based servers.

Below you will find useful instructions on how to setup/configure the FactionsChat plugin, as well as lists of commands and other useful resources that will help you successfully run FactionsChat on your Factions Minecraft server.

---

## Features

- Multiple chat channels: Ally, Truce, Faction, Enemy, Neutral, Local, Global, Staff, World
- Channel-specific permissions
- Quick messaging and channel switching
- Customizable prefixes and colors
- EssentialsX SocialSpy and DiscordSRV integration
- Per-player chat mode persistence
- Configurable local chat range

---

## Commands

### Player Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/f c <channel>` | Switch your active chat channel | `/f c ally` |
| `/f c <channel> <message>` | Send a one-off message to a channel (without switching to it) | `/f c truce Hello!` |

### Operator/Server Commands

| Command | Description |
|---------|-------------|
| `/f c reload` | Reloads the plugin configuration (requires permission) |

---

## Permissions

### Player Permissions

| Permission Node | Description |
|-----------------|-------------|
| `factionschat.ally` | Use Ally chat |
| `factionschat.truce` | Use Truce chat |
| `factionschat.faction` | Use Faction chat |
| `factionschat.enemy` | Use Enemy chat |
| `factionschat.neutral` | Use Neutral chat |
| `factionschat.local` | Use Local chat |
| `factionschat.global` | Use Global chat |
| `factionschat.world` | Use World chat |

### Operator/Server Permissions

| Permission Node | Description |
|-----------------|-------------|
| `factionschat.staff` | Use Staff chat (usually for moderators/admins) |
| `factionschat.reload` | Allows reloading the plugin configuration |

---

## Configuration

All configuration is handled in the `config.yml` file generated in your plugin folder after first run.

Below is an example configuration with explanations:

```yaml
# Determines the range (in blocks) for local chat visibility
LocalChatRange: 1000

# Chat prefixes for each channel - use the Section Symbol for color and formatting codes
ChatPrefixes:
  Ally: '§e[<fcolor>ALLY§e]§r '
  Truce: '§e[<fcolor>TRUCE§e]§r '
  Faction: '§e[<fcolor>FACTION§e]§r '
  Enemy: '§e[<fcolor>ENEMY§e]§r '
  Neutral: '§e[<fcolor>NEUTRAL§e]§r '
  Local: '§e[§rLOCAL§e]§r '
  Global: '§e[§6GLOBAL§e]§r '
  Staff: '§e[§4STAFF§e]§r '
  World: '§e[§3WORLD§e]§r '

# Text color for each channel (can use Minecraft color codes or <fcolor> for faction color, set in the factions config files)
TextColors:
  Ally: '<fcolor>'
  Truce: '<fcolor>'
  Faction: '<fcolor>'
  Enemy: '<fcolor>'
  Neutral: '<fcolor>'
  Local: '§r'
  Global: '§6'
  Staff: '§4'
  World: '§3'

# DiscordSRV integration (optional)
DiscordStaffChannel: '000000000000000000' # Replace with your Discord channel ID for staff chat relay
```

### Configuration Options

- **LocalChatRange:**  
  Sets how far (in blocks) local chat messages can be seen from the sender.

- **ChatPrefixes:**  
  Customize the prefix shown before messages in each channel.  
  Use `<fcolor>` to automatically use the faction color based on the current faction relationship that channel represents.

- **TextColors:**  
  Set the color of the message text for each channel.  
  Use Minecraft color codes (e.g., `§6` for gold) or `<fcolor>` for faction color.

- **DiscordStaffChannel:**  
  If using DiscordSRV, set this to your Discord staff channel's ID to relay staff chat.

After making changes, use `/factionschat reload` to apply them.

For more details on formatting and color codes, see the [Minecraft Formatting Codes](https://minecraft.wiki/w/Formatting_codes) page in the Minecraft Wiki.

---

## Supported Integrations

- **EssentialsX:** SocialSpy support for monitoring private channels
- **DiscordSRV:** Optional relay for staff chat to Discord

---

## Requirements

- MassiveCore
- Factions
- (Optional) [EssentialsX](https://essentialsx.net/)
- (Optional) [DiscordSRV](https://modrinth.com/plugin/discordsrv)

---

## Troubleshooting

- Ensure all dependencies are installed and up to date.
- Use `/factionschat reload` after editing `config.yml`.
- Check permissions if users cannot access certain channels.

---

## Credits

Based on [Factions3Chat by eirikh1996](https://github.com/eirikh1996/Factions3Chat), rewritten and extended in Java.