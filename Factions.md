# Factions

**_UNDER CONSTRUCTION_**

Welcome to the Factions wiki! 

Below you will find useful instructions on how to setup/configure the Factions Spigot/Paper plugin, as well as lists of commands and other useful resources that will help you successfully run a Factions Minecraft server.

## Commands
Here is a list of all the Factions commands. Each command will be explained in further detail below.
* **/f ?,h,help [page=1]** - lists all factions commands in-game
* **/f list [page=1]** - lists all factions
* **/f f,faction [faction=you]** - displays faction information
* **/f player [player=you]** - displays player information
* **/f status [page=1] [faction=you] [sort=time]** - display faction status
* **/f join <faction>** - join a faction
* **/f leave** - leave your current faction
* **/f warp** - use faction warps
    * **/f warp go <warp> [faction=you]** - teleport to a specific faction warp
    * **/f warp list [faction=you] [page=1]** - list all faction warps
    * **/f warp add,create <name> [faction=you]** - add a new faction warp
    * **/f warp remove <warp> [faction=you]** - remove a faction warp
* **/f map [on/off=once]** - show faction territory/claims map
* **/f create,new <name>** - create a new faction
* **/f name <new name> [faction=you]** - set your faction's name
* **/f description <desc>** - change your faction's description
* **/f motd [new=read]** - see the faction motd (message of the day)
* **/f sethome [faction=you]** - set your faction home
* **/f unsethome [faction=you]** - unset your faction home
* **/f invite** - manage faction invites
* **/f kick** - kick a player from your faction
* **/f title [title=none]** - set a player's faction title
* **/f rank** - manage faction ranks
    * **/f rank set <player><rank>** - set a player's faction rank
    * **/f rank show <player>** - display a player's faction rank
    * **/f rank list [page=1][faction=you]** - list faction ranks
    * **/f rank edit** - edit faction ranks
        * **/f rank edit create <name> <priority> [prefix=none] [faction=you]** - create a new faction rank
        * **/f rank edit delete <rank> [faction=you]** - delete a faction rank
        * **/f rank edit name <rank> <new name> [faction=you]** - set a faction rank's name
        * **/f rank edit prefix <rank> <new prefix> [faction=you]** - set a faction rank's prefix
        * **/f rank edit priority <rank> <new priority> [faction=you]** - set a faction rank's priority
* **/f money** - manage faction money
    * **/f money balance [faction=you]** - display faction money
    * **/f money deposit <amount> [faction=you]** - deposit money into the faction bank
    * **/f money withdraw <amount> [faction=you]** - withdraw money from the faction bank
    * **/f money ff <amount> <faction> <faction>** - transfer money between factions
    * **/f money fp <amount> <faction> <player>** - transfer money from faction to player
    * **/f money pf <amount> <player> <faction>** - transfer money from player to faction
* **/f top <Topcategory> [page=1]** - display a list of top factions
* **/f seeChunk,sc [active=toggle]** - display faction info about the chunk you're in
* **/f seeChunkOld,sco** - display faction info about the chunk you're in (old)
* **/f territorytitles,tt [on|off=toggle]** - toggle faction territory titles (when entering/leaving a faction's territory)
* **/f claim** - claim faction territory
* **/f unclaim** - unclaim faction territory
* **/f access** - manage faction access
* **/f relation** - manage faction relations
* **/f perm** - manage/change faction permissions
* **/f flag** - manage faction flags
* **/f unstuck** - teleport to the nearest wilderness
* **/f override,admin [on/off=flip]** - toggle faction override/admin mode
* **/f disband [faction=you]** - disband a faction
* **/f powerBoost** - manage faction powerboosts
* **/f setpower,sp** - set a faction's power
* **/f config** - modify faction config
* **/f clean** - clean the factions database
* **/f v,version** - display plugin version


## Command Permissions
Below is a list of all permission nodes that must be assigned in order for a player to use the corresponding faction commands. Note that this only gives them overall server permission to run the command (meaning they can type it into the chat). Even if they have that permission, some commands also require permission _within their faction_ to actually use that command, as some commands are still limited to only specific ranks within the faction.

### General Player Permissions
* `factions.basecommand`: {description: use factions base command, default: false}
* `factions.access`: manage faction access (if the player also has permission within the faction)
    * `factions.access.deny`: deny faction access
        * `factions.access.deny.one`: deny access in a single chunk
        * `factions.access.deny.fill`: deny access by filling
        * `factions.access.deny.square`: deny access by square and radius
        * `factions.access.deny.circle`: deny access by circle and radius
    * `factions.access.grant`: grant faction access
        * `factions.access.grant.one`: grant access in a single chunk
        * `factions.access.grant.fill`: grant access by filling
        * `factions.access.grant.square`: grant access by square and radius
        * `factions.access.grant.circle`: grant access by circle and radius
    * `factions.access.inspect`: inspect where someone has access
    * `factions.access.view`: view access
* `factions.chunkname`: {description: set chunk name, default: false}
* `factions.claim`: {description: claim faction territory, default: false}
    * `factions.claim.one`: {description: claim a single chunk, default: false}
    * `factions.claim.auto`: {description: claim as you walk around, default: false}
    * `factions.claim.fill`: {description: claim by filling, default: false}
    * `factions.claim.square`: {description: claim by square and radius, default: false}
    * `factions.claim.circle`: {description: claim by circle and radius, default: false}
    * `factions.claim.all`: {description: claim all faction land, default: false}
* `factions.create`: {description: create new faction, default: false}
* `factions.description`: {description: change faction description, default: false}
* `factions.disband`: {description: disband faction, default: false}
* `factions.documentation`: {description: show documentation, default: false}
    * `factions.documentation.flags`: {description: show flag documentation, default: false}
    * `factions.documentation.power`: {description: show power documentation, default: false}
    * `factions.documentation.perms`: {description: show perms documentation, default: false}
    * `factions.documentation.ranks`: {description: show rank documentation, default: false}
    * `factions.documentation.tax`: {description: show tax documentation, default: false}
    * `factions.documentation.warps`: {description: show warp documentation, default: false}
* `factions.expansions`: {description: list expansions, default: false}
* `factions.faction`: {description: show faction information, default: false}
* `factions.flag`: {description: manage faction flags, default: false}
    * `factions.flag.list`: {description: list flags, default: false}
    * `factions.flag.set`: {description: set flags, default: false}
    * `factions.flag.show`: {description: show flags, default: false}
* `factions.fly`: {description: faction fly, default: false}
    * `factions.fly.other`: {description: set faction fly for others, default: false}
* `factions.invite`: {description: manage invites, default: false}
    * `factions.invite.list`: {description: list invited players, default: false}
        * `factions.invite.list.other`: {description: list invited players of another factions, default: false}
    * `factions.invite.add`: {description: invite player, default: false}
    * `factions.invite.remove`: {description: revoke an invite, default: false}
* `factions.join`: {description: join faction, default: false}
* `factions.join.others`: {description: have another player join faction, default: false}
* `factions.kick`: {description: kick player from faction, default: false}
* `factions.leave`: {description: leave your faction, default: false}
* `factions.list`: {description: list all factions, default: false}
* `factions.map`: {description: show territory map, default: false}
* `factions.money`: {description: manage faction money, default: false}
    * `factions.money.balance`: {description: show faction money, default: false}
    * `factions.money.balance.any`: {description: show another factions money, default: false}
    * `factions.money.deposit`: {description: deposit to faction, default: false}
    * `factions.money.f2f`: {description: transfer f --> f, default: false}
    * `factions.money.f2p`: {description: transfer f --> p, default: false}
    * `factions.money.p2f`: {description: transfer p --> f, default: false}
    * `factions.money.withdraw`: {description: withdraw from faction, default: false}
* `factions.motd`: {description: faction motd, default: false}
* `factions.open`: {description: set if invitation is required to join, default: false}
* `factions.perm`: {description: change faction permissions, default: false}
    * `factions.perm.list`: {description: list perms, default: false}
    * `factions.perm.set`: {description: set perms, default: false}
    * `factions.perm.show`: {description: show who has perm, default: false}
    * `factions.perm.view`: {description: view perms given to, default: false}
    * `factions.perm.viewall`: {description: view all perms held by, default: false}
* `factions.player`: {description: show player information}
* `factions.rank`: {description: manage/show ranks, default: false}
    * `factions.rank.show`: {description: show rank, default: false}
    * `factions.rank.set`: {description: set rank, default: false}
    * `factions.rank.list`: {description: list ranks, default: false}
    * `factions.rank.edit`: {description: edit ranks, default: false}
    * `factions.rank.edit.create`: {description: create rank, default: false}
    * `factions.rank.edit.name`: {description: set rank name, default: false}
    * `factions.rank.edit.prefix`: {description: set rank prefix, default: false}
    * `factions.rank.edit.priority`: {description: set rank priority, default: false}
    * `factions.rank.edit.delete`: {description: delete rank, default: false}
* `factions.relation`: {description: manage faction relations, default: false}
    * `factions.relation.list`: {description: list all factions with certain relation, default: false}
    * `factions.relation.set`: {description: set relation wish to another faction, default: false}
    * `factions.relation.wishes`: {description: list the relation wishes, default: false}
* `factions.seechunk`: {description: see the chunk you stand in, default: false}
* `factions.seechunkold`: {description: see the chunk you stand in, default: false}
* `factions.status`: {description: show status, default: false}
* `factions.tax`: {description: manage taxes, default: false}
    * `factions.tax.faction`: {description: show faction tax, default: false}
    * `factions.tax.player`: {description: show player tax, default: false}
    * `factions.tax.run`: {description: run a tax collection, default: false}
    * `factions.tax.set`: {description: set taxes, default: false}
* `factions.name`: {description: set faction name, default: false}
* `factions.title`: {description: set player title, default: false}
    * `factions.title.color`: {description: set player title with color, default: false}
* `factions.territorytitles`: {description: toggle territory titles, default: false}
* `factions.top`: {description: show faction top, default: false}
* `factions.unclaim`: {description: unclaim faction territory, default: false}
    * `factions.unclaim.one`: {description: unclaim a single chunk, default: false}
    * `factions.unclaim.auto`: {description: unclaim as you walk around, default: false}
    * `factions.unclaim.fill`: {description: unclaim by filling, default: false}
    * `factions.unclaim.square`: {description: unclaim by square and radius, default: false}
    * `factions.unclaim.circle`: {description: unclaim by circle and radius, default: false}
    * `factions.unclaim.all`: {description: unclaim all faction land, default: false}
* `factions.vote`: {description: vote in faction votes, default: false}
    * `factions.vote.do`: {description: do vote, default: false}
    * `factions.vote.list`: {description: list votes, default: false}
    * `factions.vote.show`: {description: show vote result, default: false}
    * `factions.vote.create`: {description: create a vote, default: false}
    * `factions.vote.remove`: {description: remove a vote, default: false}
* `factions.warp`: {description: use warps, default: false}
    * `factions.warp.go`: {description: go to a warp, default: false}
    * `factions.warp.list`: {description: list warps, default: false}
    * `factions.warp.add`: {description: add new warp, default: false}
    * `factions.warp.remove`: {description: remove warp, default: false}
* `factions.unstuck`: {description: teleport to nearest wilderness, default: false}
* `factions.config`: {description: edit the factions config, default: false}
* `factions.version`: {description: see plugin version, default: false}

### Server Operator/Admin Permissions
* `factions.override`: enable admin override mode
* `factions.clean`: clean the factions database
* `factions.moneyconvert`: {description: convert to the new money system, default: false}
* `factions.powerboost`: manage powerboosts
    * `factions.powerboost.faction`: {description: manage faction powerboost, default: false}
        * `factions.powerboost.faction.add`:add faction powerboost
        * `factions.powerboost.faction.multiply`: multiply faction powerboost
        * `factions.powerboost.faction.set`: set faction powerboost
        * `factions.powerboost.faction.show`: show faction powerboost
        * `factions.powerboost.faction.take`:take faction powerboost
    * `factions.powerboost.player`: manage player powerboosts
        * `factions.powerboost.player.add`: add player powerboost
        * `factions.powerboost.player.multiply`: multiply player powerboost
        * `factions.powerboost.player.set`: set player powerboost
        * `factions.powerboost.player.show`: display player powerboost
        * `factions.powerboost.player.take`: take player powerboost
* `factions.setpower`: set a faction or player's power

---

## Configuration


### Faction Flags

You can change the defaults of faction flags. These configuration files are located at `/mstore/factions_mflag/*.json`. 

**NOTE**: Comments have been added to the below to explain the values in these files, but these comments should not be added to your actual configuration file as it will cause errors.
```javascript
{
  // The sort priority. Low values appear first in sorted lists.
  // 1 is high up, 99999 is far down.
  // Standard Faction flags use "thousand values" like 1000, 2000, 3000 etc to allow adding new flags inbetween.
  // So 1000 might sound like a lot but it's actually the priority for the first flag.
  "priority": 1000,
 
  // The name of the flag. According to standard it should be fully lowercase just like the flag id.
  // In fact the name and the id of all standard flags are the same.
  // I just added the name in case anyone feel like renaming their flags for some reason.
  "name": "open",
 
  // The flag function described as a question.
  "desc": "Can the faction be joined without an invite?",
 
  // The flag function described when true.
  "descYes": "An invite is required to join.",
 
  // The flag function described when false.
  "descNo": "Anyone can join. No invite required.",
 
  // What is the standard (aka default) flag value?
  // This value will be set for factions from the beginning.
  "standard": false,
 
  // Is this flag editable by players?
  // With this we mean standard non administrator players.
  // All flags can be changed using /f admin.
  "editable": true,
 
  // Is this flag visible to players?
  // With this we mean standard non administrator players.
  // All flags can be seen using /f admin.
  // Some flags can be rendered meaningless by settings in Factions or external plugins.
  // Say we set "editable" to false and "standard" to true for the "open" flag to force all factions being open.
  // In such case we might want to hide the open flag by setting "visible" false.
  // If it can't be changed, why bother showing it?
  "visible": true
}
```

### Faction Permissions

You can change the defaults of faction permissions. These configuration files are located at `/mstore/factions_mperm/*.json`. 

**NOTE**: Comments have been added to the below to explain the values in these files, but these comments should not be added to your actual configuration file as it will cause errors.
```javascript
{
  // The sort priority. Low values appear first in sorted lists.
  // 1 is high up, 99999 is far down.
  // Standard Faction perms use "thousand values" like 1000, 2000, 3000 etc to allow adding new perms inbetween.
  // So 1000 might sound like a lot but it's actually the priority for the first perm.
  "priority": 1000,
 
  // The name of the perm. According to standard it should be fully lowercase just like the perm id.
  // In fact the name and the id of all standard perms are the same.
  // I just added the name in case anyone feel like renaming their perms for some reason.
  "name": "build",
 
  // The perm function described as an "order".
  // The desc should match the format:
  // "You are not allowed to X."
  // "You are not allowed to edit the terrain."
  "desc": "edit the terrain",
 
  // Is this a territory perm meaning it has to do with territory construction, modification or interaction?
  // True Examples: build, container, door, lever etc.
  // False Examples: name, invite, deposit, withdraw, warp, etc.
  "territory": true,
 
  // Is this perm editable by players?
  // With this we mean standard non administrator players.
  // All perms can be changed using /f admin.
  "editable": true,
 
  // Is this perm visible to players?
  // With this we mean standard non administrator players.
  // All perms can be seen using /f admin.
  // Some perms can be rendered meaningless by settings in Factions or external plugins.
  // Say we set "editable" to false.
  // In such case we might want to hide the perm by setting "visible" false.
  // If it can't be changed, why bother showing it?
  "visible": true
}
```

---

## Supported Integrations

Factions supports several integrations with external plugins. Additionally, plugins can integrate directly with Factions using the Factions and MassiveCore API. If you are a developer and want more details on integrating Factions with your plugin, see the developer integration guide. Integrations built directly into Factions include:

- [Dynmap](https://www.spigotmc.org/resources/dynmap%C2%AE.274/)
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)

### Dynmap Integration

Factions supports displaying faction claims on Dynmap.

**MORE DETAILS TO COME**

### PlaceholderAPI Integration

Factions supports placeholders for use with other plugins via PlaceholderAPI. The following placeholders exist:

- `%factions_faction_name%` - The name of the faction the player is in (will be blank if they are not in a faction)
- `%factions_faction_nameforce%` - the name of the faction the player is in (even if they are not in a faction)
- `%factions_player_rank%` - The name of the rank the player holds (will be blank if they are not in a faction)
- `%factions_player_rankforce%` - The name of the rank the player holds (even if they are not in a faction)
- `%factions_player_rankprefix%` - The prefix of the rank the player holds (will be blank if they are not in a faction)
- `%factions_player_rankprefixforce%` - The prefix of the rank the player holds (even if they are not in a faction)
- `%factions_player_title%` - The title the player currently holds
- `%rel_factions_relation%` - The relationship name of the player compared to another player (example: if a player is an ally, will display the word "Ally")
- `%rel_factions_relation_color%` - The relationship color of the player compared to another player (example: if a player is an ally, will use the configured ally color from the Factions configuration)

#### Modifiers

In addition to the placeholders themselves, we also support several conditional modifiers. These modifiers only apply if the placeholder it's attached to actually resolves to a value.

For example, if you wanted to add a space to the right or left of a placeholder, but you only wanted to do that if the value that resolves for that placeholder actually contains text, you can add one of the padding placeholders listed below to do that. A common use-case for this is on the Faction name - the Faction name is blank if the player is not in a faction. So, if you wanted a space between the Faction name and some other text but you only want that space to be added **if** the player is in a Faction, you would want to use a modifier rather than a hard-coded space in your format.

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


---

## Credits

Continuation of [Factions 3](https://github.com/magnusulf/Factions) by Madus, which was a continuation of [MassiveCraft Factions 2](https://github.com/MassiveCraft/Factions) by Cayorion, Ulumulu1510, MarkehMe, and Brettflan.