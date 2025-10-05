![FactionsChat Logo](https://jeremyfail.dev/projects/plugins/factionschat/img/hero.png)

Welcome to the FactionsChat Wiki! 

FactionsChat is a Minecraft Spigot/Paper server plugin that integrates with Factions to provide advanced chat channels and formatting for faction-based servers.

Below you will find useful instructions on how to setup/configure the FactionsChat plugin, as well as lists of commands and other useful resources that will help you successfully run FactionsChat on your Factions Minecraft server.

# Features

- Configurable chat formatting
- Multiple chat channels: Ally, Truce, Faction, Enemy, Neutral, Local, Global, Staff, World
- Channel-specific permissions
- Quick messaging and channel switching
- Customizable prefixes and colors
- EssentialsX SocialSpy and DiscordSRV integration
- PlaceholderAPI integration (chat formatting)
- Per-player chat mode persistence
- Configurable local chat range

# Commands

### Player Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/f c <channel>` | Switch your active chat channel | `/f c ally` |
| `/f c <channel> <message>` | Send a one-off message to a channel (without switching to it) | `/f c truce Hello!` |

### Operator/Admin Commands

| Command | Description |
|---------|-------------|
| `/f c reload` | Reloads the plugin configuration (requires permission) |

# Permissions

### Channel Permissions

| Permission Node | Description |
|-----------------|-------------|
| `factions.chat.ally` | Use Ally chat |
| `factions.chat.truce` | Use Truce chat |
| `factions.chat.faction` | Use Faction chat |
| `factions.chat.enemy` | Use Enemy chat |
| `factions.chat.neutral` | Use Neutral chat |
| `factions.chat.local` | Use Local chat |
| `factions.chat.global` | Use Global chat |
| `factions.chat.world` | Use World chat |

### Chat Permissions

| Permission Node | Description |
|-----------------|-------------|
| `factions.chat.color` | Use color codes in chat (only works if config setting is also set) |
| `factions.chat.format` | Use format codes in chat (only works if config setting is also set) |
| `factions.chat.magic` | Use the magic format code in chat (only works if config setting is also set) |
| `factions.chat.rgb` | Use RGB (hex) color codes in chat (only works if config setting is also set) |
| `factions.chat.url` | Send URLs in chat (only works if config setting is also set) |

### Operator/Admin Permissions

| Permission Node | Description |
|-----------------|-------------|
| `factions.chat.staff` | Use Staff chat (usually for moderators/admins) |
| `factions.chat.reload` | Allows reloading the plugin configuration |

# Configuration

All configuration is handled in the `config.yml` file generated in your plugin folder after first run. This file will also be updated with new values when the plugin is updated with new features.

### Example

```yaml
##############################################
#                                            #
#         FactionsChat by Ymerejliaf         #
#        ----------------------------        #
#           Main Configuration File          #
#                                            #
##############################################
version: 1



#----------------- Chat Settings -----------------#
# Chat-related settings not specific to any channel
# https://github.com/JeremyFail/MassiveCraft/wiki/FactionsChat#configuration
ChatSettings:
  # The chat format for all messages. Supports PlaceholderAPI placeholders if PAPI is installed.
  # Supports color codes (ampersand or section sign, including hex codes).
  # Also supports modifiers such as |rp (right padding) or |lp (left padding), which 
  # conditionally add right/left padding (a space) if the placeholder is not empty.
  #
  # See the wiki for a list of built-in/supported tags, list of modifiers, and for more details:
  # https://github.com/JeremyFail/MassiveCraft/wiki/FactionsChat#placeholders
  ChatFormat: '%factions_chat_prefix|rp%&r&f<%rel_factions_relation_color%%factions_player_rankprefix%%factions_faction_name|rp%&r%DISPLAYNAME%> %factions_chat_color%%MESSAGE%'
  # If true, allows color codes/formatting in chat messages (if players also have permission to use them)
  AllowColorCodes: true
  # If true, allows clickable links in chat messages (if players also have permission to send them)
  AllowClickableLinks: true
  # If true, will underline clickable links in chat messages
  AllowClickableLinksUnderline: true
  # Determines the range (in blocks) for local chat visibility
  LocalChatRange: 1000



#---------------- Prefix Settings ----------------#
# Chat prefixes for each channel - controls what is displayed in the %factions_chat_prefix% placeholder.
# <fcolor> is a placeholder for the faction colors set in the factions config files
# Supports legacy color/format codes using the section sign (§)
# NOTE: This prefix will not actually be used in the message text unless the %factions_chat_prefix% placeholder is used.
ChatPrefixes:
  Ally: '§e[<fcolor>ALLY§e]§r'
  Truce: '§e[<fcolor>TRUCE§e]§r'
  Faction: '§e[<fcolor>FACTION§e]§r'
  Enemy: '§e[<fcolor>ENEMY§e]§r'
  Neutral: '§e[<fcolor>NEUTRAL§e]§r'
  Local: '§e[§rLOCAL§e]§r'
  Global: '§e[§6GLOBAL§e]§r'
  Staff: '§e[§4STAFF§e]§r'
  World: '§e[§3WORLD§e]§r'



#-------------- Text Color Settings --------------#
# Text colors for each channel - controls what color is returned from the %factions_chat_color% placeholder.
# <fcolor> is a placeholder for the faction colors set in the factions config files
# Supports legacy color/format codes using the section sign (§)
# NOTE: These colors will not actually be used in the message text unless the %factions_chat_color% placeholder is used.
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



#--------------- Discord Settings ----------------#
# Settings for the DiscordSRV integration (requires DiscordSRV to be installed).
# The channel ID for the channel in your discord guild to link staff chat to
# Right click the text channel, select "copy ID" and replace the current value with copied ID
DiscordSRV:
  StaffChannel: '000000000000000000'
```

### Options Explanation

- **ChatSettings:**  
  Controls various global chat-related settings

  - **ChatFormat:**
      Sets the format that all messages will conform to. Placeholders can be used which will be replaced with actual values.
      Supports PlaceholderAPI placeholders if PAPI is installed, otherwise supports built-in placeholders (see list below in the Placeholders section).

  - **AllowColorCodes:**
      Whether color/formatting codes (including RGB hex color codes) should be allowed.
      Note that players will still need the proper permission to use color/formatting codes in addition to this setting being enabled.

  - **AllowClickableLinks:**
      Whether to allow URLs to be sent in chat that players can click on.
      Note that players will still need the proper permission to be able to send links.

  - **AllowClickableLinksUnderline:**
      Whether to allow URLs that are sent in chat to be underlined or not.

  - **LocalChatRange:**
      Sets how far (in blocks) local chat messages can be seen from the sender.

- **ChatPrefixes:**  
  Customize the prefix shown before messages in each channel.
  Use `<fcolor>` to automatically use the faction color based on the current faction relationship that channel represents.

- **TextColors:**  
  Set the color of the message text for each channel.
  Use Minecraft color codes (e.g., `§6` for gold) or `<fcolor>` for faction color.

- **DiscordSRV:**  
  Controls integration settings with DiscordSRV.

  - **StaffChannel:**
      If using DiscordSRV, set this to your Discord staff channel's ID to relay staff chat.

After making changes, use `/f c reload` to apply them.

For more details on formatting and color codes, see the [Minecraft Formatting Codes](https://minecraft.wiki/w/Formatting_codes) page in the Minecraft Wiki.

### Placeholders

FactionsChat now supports placeholders to use in the chat format string! 

If you have PlaceholderAPI installed, FactionsChat will run all placeholders through PlaceholderAPI. You will be able to use any of the [Factions Placeholders](https://github.com/JeremyFail/MassiveCraft/wiki/Factions#placeholderapi-integration) in your chat format string, as well as any placeholders registered by other plugins.

If you don't have PlaceholderAPI installed, don't worry! We have built-in placeholder support for basic compatibility with Factions. The list of placeholders available without PlaceholderAPI is less, but does provide the main functionality that most servers need for usage in chat. Here is the list of supported built-in placeholders:

- `%factions_faction_name%` - The name of the faction the player is in (will be blank if they are not in a faction)
- `%factions_faction_nameforce%` - the name of the faction the player is in (even if they are not in a faction)
- `%factions_player_rank%` - The name of the rank the player holds (will be blank if they are not in a faction)
- `%factions_player_rankforce%` - The name of the rank the player holds (even if they are not in a faction)
- `%factions_player_rankprefix%` - The prefix of the rank the player holds (will be blank if they are not in a faction)
- `%factions_player_rankprefixforce%` - The prefix of the rank the player holds (even if they are not in a faction)
- `%factions_player_title%` - The title the player currently holds
- `%rel_factions_relation%` - The relationship name of the player compared to another player (example: if a player is an ally, will display the word "Ally")
- `%rel_factions_relation_color%` - The relationship color of the player compared to another player (example: if a player is an ally, will use the configured ally color from the Factions configuration)
- `%factions_chat_prefix%` - The chat prefix of the current chat mode (as defined in the FactionsChat `config.yml` file)
- `%factions_chat_color%` - The chat color of the current chat mode (as defined in the FactionsChat `config.yml` file)

We also have two special placeholders that are not part of PlaceholderAPI or part of the built-in placeholders. These are used to refer to the player's displayname and the message they are sending. Although they cannot be used by other plugins, they will work in the chat format string regardless of if you have PlaceholderAPI installed or not.

- `%DISPLAYNAME%` - The display name of the player
- `%MESSAGE%` - The message the player sent

#### Modifiers

In addition to the placeholders themselves, we also support several conditional modifiers, which work both with external placeholder integrations and with our internal placeholders (with one exception - they do not work with the display name or message). These modifiers only apply if the placeholder it's attached to actually resolves to a value.

For example, if you wanted to add a space to the right or left of a placeholder, but you only wanted to do that if the value that resolves for that placeholder actually contains text, you can add one of the padding placeholders listed below to do that. A common use-case for this is on the Faction name - the Faction name is blank if the player is not in a faction. So, if you wanted a space between the Faction name and some other text but you only want that space to be added **if** the player is in a Faction, you would want to use a modifier rather than an explicit/hard-coded space in your format.

To add a modifier to a placeholder, use the pipe delimiter `|` right before the closing percent sign, followed by your modifier (or modifiers - you can use more than one!).

**Example:**

- `%factions_faction_name|rp%` - this will add right padding (a space) directly after the Faction name, but only if the Faction name is not blank (i.e. if the player is in a Faction).

**Supported Modifiers:**

| Modifier | Description |
|-----------------|-------------|
| `lp`     | Left Padding - adds a space to the left of the placeholder value |
| `rp`     | Right Padding - adds a space to the right of the placeholder value |
| `bp`     | Both Padding - adds a space to both the left and right of the placeholder value |
| `trim`   | Removes any excess spaces from the beginning or end of the placeholder value |
| `upper`  | Converts the placeholder value into all uppercase characters |
| `lower`  | Converts the placeholder value into all lowercase characters |

# Supported Integrations

- **EssentialsX:** SocialSpy support for monitoring private channels
- **DiscordSRV:** Optional relay for staff chat to Discord
- **PlaceholderAPI:** Advanced placeholder support

# Requirements

- MassiveCore
- Factions
- (Optional) [EssentialsX](https://essentialsx.net/)
- (Optional) [DiscordSRV](https://modrinth.com/plugin/discordsrv)
- (Optional) [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)

# Troubleshooting

- Ensure all dependencies are installed and up to date.
- Use `/f c reload` after editing `config.yml`.
- Check permissions if users cannot access certain channels or use certain features.

# Credits

Based on [Factions3Chat by eirikh1996](https://github.com/eirikh1996/Factions3Chat), rewritten and extended in Java.