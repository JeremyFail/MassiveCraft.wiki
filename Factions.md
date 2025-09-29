**_UNDER CONSTRUCTION_**

Welcome to the Factions wiki! 

Below you will find useful instructions on how to setup/configure the Factions Spigot/Paper plugin, as well as lists of commands and other useful resources that will help you successfully run a Factions Minecraft server.

# Commands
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


# Command Permissions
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

# Configuration

Configuring Factions is **optional**. The default configuration works perfectly in most cases.

Factions can be fully configured while your server is running! Just edit and save the configuration files. The modifications will automatically be detected and loaded into the server after a few seconds. You don’t need to run any command or restart the server for this to happen.

## Main

While you can modify the main configuration file directly, you can also use the `/f config` command in-game to modify these settings. This file is located at `/mstore/factions_mconf/instance.json`.

**NOTE**: Comments have been added to the below to explain the values in these files, but these comments should not be added to your actual configuration file as it will cause errors.
```javascript
{
  // -------------------------------------------- //
  // COMMAND ALIASES
  // -------------------------------------------- //
 
  // Don't you want "f" as the base command alias? Simply change it here.
  "aliasesF": [
    "f"
  ],
 
  // -------------------------------------------- //
  // WORLDS FEATURE ENABLED
  // -------------------------------------------- //
 
  // Use this blacklist/whitelist system to toggle features on a per world basis.
  // Do you only want claiming enabled on the one map called "Hurr"?
  // In such case set standard to false and add "Hurr" as an exeption to worldsClaimingEnabled.
  "worldsClaimingEnabled": {
    "standard": true,
    "exceptions": []
  },
  "worldsPowerLossEnabled": {
    "standard": true,
    "exceptions": []
  },
  "worldsPowerGainEnabled": {
    "standard": true,
    "exceptions": []
  },
  "worldsPvpRulesEnabled": {
    "standard": true,
    "exceptions": []
  },
 
  // -------------------------------------------- //
  // DERPY OVERRIDES
  // -------------------------------------------- //
 
  // Add player names here who should bypass all protections.
  // Should /not/ be used for admins. There is "/f admin" for that.
  // This is for other plugins/mods that use a fake player to take actions, which shouldn't be subject to our protections.
  "playersWhoBypassAllProtection": [],
 
  // -------------------------------------------- //
  // REMOVE DATA
  // -------------------------------------------- //
 
  // Should players be kicked from their faction and their data erased when banned?
  "removePlayerWhenBanned": true,
 
  // After how many milliseconds should players be automatically kicked from their faction?
  "cleanInactivityToleranceMillis": 864000000, // 10 days
  "cleanInactivityToleranceMillisPlayerAgeToBonus": {
    "1209600000": 864000000 // +10 days after 2 weeks
  },
  "cleanInactivityToleranceMillisFactionAgeToBonus": {
    "2419200000": 864000000, // +10 days after 4 weeks
    "1209600000": 432000000 // +5 days after 2 weeks
  },
 
  // -------------------------------------------- //
  // DEFAULTS
  // -------------------------------------------- //
 
  // Which faction should new players be followers of?
  // "none" means Wilderness. Remember to specify the id, like "3defeec7-b3b1-48d9-82bb-2a8903df24e3" and not the name.
  "defaultPlayerFactionId": "none",
 
  // What power should the player start with?
  "defaultPlayerPower": 0.0,
 
  // -------------------------------------------- //
  // MOTD
  // -------------------------------------------- //
 
  // During which event priority should the faction message of the day be displayed?
  // Choose between: LOWEST, LOW, NORMAL, HIGH, HIGHEST and MONITOR.
  // This setting only matters if "motdDelayTicks" is set to -1
  "motdPriority": "NORMAL",
 
  // How many ticks should we delay the faction message of the day with?
  // -1 means we don't delay at all. We display it at once.
  // 0 means it's deferred to the upcomming server tick.
  // 5 means we delay it yet another 5 ticks.
  "motdDelayTicks": -1,
 
  // -------------------------------------------- //
  // POWER
  // -------------------------------------------- //
 
  // What is the maximum player power?
  "powerMax": 10.0,
 
  // What is the minimum player power?
  // NOTE: Negative minimum values is possible.
  "powerMin": 0.0,
 
  // How much power should be regained per hour online on the server?
  "powerPerHour": 2.0,
 
  // How much power should be lost on death?
  "powerPerDeath": -2.0,
 
  // Can players with negative power leave their faction?
  // NOTE: This only makes sense to set to false if your "powerMin" setting is negative.
  "canLeaveWithNegativePower": true,
 
  // -------------------------------------------- //
  // CORE
  // -------------------------------------------- //
 
  // Is there a maximum amount of members per faction?
  // 0 means there is not. If you set it to 100 then there can at most be 100 members per faction.
  "factionMemberLimit": 0,
 
  // Is there a maximum faction power cap?
  // 0 means there is not. Set it to a positive value in case you wan't to use this feature.
  "factionPowerMax": 0.0,
 
  // Limit the length of faction names here.
  "factionNameLengthMin": 3,
  "factionNameLengthMax": 16,
 
  // -------------------------------------------- //
  // SET LIMITS
  // -------------------------------------------- //
 
  // When using radius setting of faction territory, what is the maximum radius allowed?
  "setRadiusMax": 30,
 
  // When using fill setting of faction territory, what is the maximum chunk count allowed?
  "setFillMax": 1000,
 
  // -------------------------------------------- //
  // CLAIMS
  // -------------------------------------------- //
 
  // Must claims be connected to each other?
  // If you set this to false you will allow factions to claim more than one base per world map.
  // That would makes outposts possible but also potentially ugly weird claims messing up your Dynmap and ingame experiance.
  "claimsMustBeConnected": true,

  // Must claims be connected to each other enforced strictly?
  // If enabled, a check is also made upon unclaiming to ensure players can't split a base by unclaiming land.
  "claimsMustBeConnectedStrict": false,
 
  // Would you like to allow unconnected claims when conquering land from another faction?
  // Setting this to true would allow taking over someone elses base even if claims normally have to be connected.
  // Note that even without this you can pillage/unclaim another factions territory in war.
  // You just won't be able to take the land as your own.
  "claimsCanBeUnconnectedIfOwnedByOtherFaction": false,
 
  // Is claiming from other factions even allowed?
  // Set this to false to disable territorial warfare altogether.
  "claimingFromOthersAllowed": true,

  // Is it required for factions to have an inflated land/power ratio in order to have their 
  // land conquered by another faction? Set this to false to allow factions to invade each 
  // other without requiring them to have an inflated land/power ratio.
  "claimingFromOthersMustBeInflated": true,
 
  // Is a minimum distance (measured in chunks) to other factions required?
  // 0 means the feature is disabled.
  // Set the feature to 10 and there must be 10 chunks of wilderness between factions.
  // Factions may optionally allow their allies to bypass this limit by configuring their faction permissions ingame themselves.
  "claimMinimumChunksDistanceToOthers": 0,
 
  // Do you need a minimum amount of faction members to claim land?
  // 1 means just the faction leader alone is enough.
  "claimsRequireMinFactionMembers": 1,
 
  // Is there a maximum limit to chunks claimed?
  // 0 means there isn't.
  "claimedLandsMax": 0,

  // The max amount of worlds in which a player can have claims in. Set to -1 to disable.
  "claimedWorldsMax": -1,

  // -------------------------------------------- //
  // PROTECTION
  // -------------------------------------------- //

  // Protects the faction land from liquid flow through the denying of MPerm build
  "protectionLiquidFlowEnabled": true,

  // Protects the faction land from piston extending/retracting
  // through the denying of MPerm build
  "handlePistonProtectionThroughDenyBuild": true,
 
  // -------------------------------------------- //
  // HOMES
  // -------------------------------------------- //
 
  // Is the warps feature enabled?
  // If you set this to false players can't set warps or teleport to a warp.
  "warpsEnabled": true,
  
  // How many warps can they have?
  "warpsMax": 1,
 
  // Must warps be located inside the faction's territory?
  // It's usually a wise idea keeping this true.
  // Otherwise players can set their warps inside enemy territory.
  "warpsMustBeInClaimedTerritory": true,

  // And what faction warp should be used when a player types /f home
  "warpsHomeName": "home",

  // These options can be used to limit rights to warp under different circumstances.
  "warpsTeleportAllowedFromEnemyTerritory": true,
  "warpsTeleportAllowedFromDifferentWorld": true,
  "warpsTeleportAllowedEnemyDistance": 32.0,
  "warpsTeleportIgnoreEnemiesIfInOwnTerritory": true,
  
  // Should players teleport to faction warp on death?
  // Set this to true to override the default respawn location.
  "warpsTeleportToOnDeathActive": false,
 
  // And what faction warp should it be? It must have a specific name.
  "warpsTeleportToOnDeathName": "home",
  
  // This value can be used to tweak compatibility with other plugins altering the respawn location.
  // Choose between: LOWEST, LOW, NORMAL, HIGH and HIGHEST.
  "warpsTeleportToOnDeathPriority": "NORMAL",
 
  // -------------------------------------------- //
  // TERRITORY INFO
  // -------------------------------------------- //
  
  "territoryInfoTitlesDefault": true,
  "territoryInfoTitlesMain": "{relcolor}{name}",
  "territoryInfoTitlesSub": "<i>{desc}",
  "territoryInfoTitlesTicksIn": 5,
  "territoryInfoTitlesTicksStay": 60,
  "territoryInfoTitleTicksOut": 5,
  "territoryInfoChat": "<i> ~ {relcolor}{name} <i>{desc}",
  "territoryAccessShowMessage": true,

  // -------------------------------------------- //
  // SEE CHUNK PARTICLE
  // -------------------------------------------- //

  // The particle effect used when seeing a chunk.
  // This should correspond to a valid Particle value.
  // For visual reference --> https://minecraft.wiki/w/Particles_(Java_Edition)
  // Actual valid values  --> https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
  "seeChunkParticle": "HAPPY_VILLAGER",

  // The speed of the spawned particles.
  "seeChunkParticleSpeed": 0.0,

  // The number of particles to spawn when seeing a chunk.
  "seeChunkParticleAmount": 10,

  // -------------------------------------------- //
  // ASSORTED
  // -------------------------------------------- //
 
  // Set this to true if want to block the promotion of new leaders for permanent factions.
  // I don't really understand the user case for this option.
  "permanentFactionsDisableLeaderPromotion": false,
 
  // How much health damage should a player take upon placing or breaking a block in a "pain build" territory?
  // 2.0 means one heart.
  "actionDeniedPainAmount": 2.0,
 
  // If you set this option to true then factionless players cant partake in PVP.
  // It works in both directions. Meaning you must join a faction to hurt players and get hurt by players.
  "disablePVPForFactionlessPlayers": false,
 
  // Set this option to true to create an exception to the rule above.
  // Players inside their own faction territory can then hurt facitonless players.
  // This way you may "evict" factionless trolls messing around in your home base.
  "enablePVPAgainstFactionlessInAttackersLand": false,
 
  // Inside your own faction territory you take less damage.
  // 0.1 means that you take 10% less damage at home.
  "territoryShieldFactor": 0.1,

  // Make faction disbanding a confirmation thing
  "requireConfirmationForFactionDisbanding": true,

  // At what speed can players fly with /f fly?
  "flySpeed": 0.1,

  // Will flying be disabled on pvp?
  "flyDisableOnPvp": false,
 
  // -------------------------------------------- //
  // DENY COMMANDS
  // -------------------------------------------- //
 
  // A list of commands to block for members of permanent factions.
  "denyCommandsPermanentFactionMember": [],
 
  // Lists of commands to deny depending on your relation to the current faction territory.
  // You may for example not type /home (might be the plugin Essentials) in the territory of your enemies.
  "denyCommandsTerritoryRelation": {
    "ENEMY": [
      "home",
      "homes",
      "sethome",
      "createhome",
      "tpahere",
      "tpaccept",
      "tpyes",
      "tpa",
      "call",
      "tpask",
      "warp",
      "warps",
      "spawn",
      "ehome",
      "ehomes",
      "esethome",
      "ecreatehome",
      "etpahere",
      "etpaccept",
      "etpyes",
      "etpa",
      "ecall",
      "etpask",
      "ewarp",
      "ewarps",
      "espawn",
      "essentials:home",
      "essentials:homes",
      "essentials:sethome",
      "essentials:createhome",
      "essentials:tpahere",
      "essentials:tpaccept",
      "essentials:tpyes",
      "essentials:tpa",
      "essentials:call",
      "essentials:tpask",
      "essentials:warp",
      "essentials:warps",
      "essentials:spawn",
      "wtp",
      "uspawn",
      "utp",
      "mspawn",
      "mtp",
      "fspawn",
      "ftp",
      "jspawn",
      "jtp"
    ],
    "NEUTRAL": [],
    "TRUCE": [],
    "ALLY": [],
    "MEMBER": []
  },

  // The distance for denying the following commands. Set to -1 to disable.
  "denyCommandsDistance": -1,

  // Lists of commands to deny depending on your relation to a nearby enemy in the above distance.
  "denyCommandsDistanceRelation": {
    "ENEMY": [
      "home"
    ],
    "NEUTRAL": [],
    "TRUCE": [],
    "ALLY": [],
    "FACTION": []
  },
  
  // Allow bypassing the above setting when in these territories.
  "denyCommandsDistanceBypassIn": [
    "ALLY",
    "FACTION"
  ],

  // -------------------------------------------- //
  // COLORS
  // -------------------------------------------- //
 
  // Here you can alter the colors tied to certain faction relations and settings.
  // You probably don't want to edit these to much.
  // Doing so might confuse players that are used to Factions.
 
  "colorMember": "GREEN",
  "colorAlly": "DARK_PURPLE",
  "colorTruce": "LIGHT_PURPLE",
  "colorNeutral": "WHITE",
  "colorEnemy": "RED",
 
  // This one is for example applied to SafeZone since that faction has the pvp flag set to false.
  "colorNoPVP": "GOLD",
 
  // This one is for example applied to WarZone since that faction has the friendly fire flag set to true.
  "colorFriendlyFire": "DARK_RED",
 
  // -------------------------------------------- //
  // EXPLOITS
  // -------------------------------------------- //

  // Disabling of these is not recommended!
 
  // Should we attempt to block nether portal traps that prevent players from running commands?
  "handleNetherPortalTrap": true,

  // Should we attempt to block a certain kind of obsidian generator exploit?
  "handleExploitObsidianGenerators": true,
 
  // Should we attempt to block a certain ender pearl clipping exploit?
  "handleExploitEnderPearlClipping": true,

  // Should we attempt to block ender pearl exploits at the world border?
  "handleExploitEnderPearlWorldBorder": true,

  // Should we attempt to block ender pearls during block breaking?
  "handleExploitEnderPearlBlockBreak": true,
  
  // Cooldown (milliseconds) for the above block break exploit.
  "enderPearlBlockBreakCooldownMillis": 1000,
 
  // -------------------------------------------- //
  // UNSTUCK
  // -------------------------------------------- //
  
  // The number of seconds players must wait to teleport using the /f unstuck command
  "unstuckSeconds": 30,

  // The radius of chunks players are allowed to teleport using the /f unstuck command
  "unstuckChunkRadius": 10,

  // -------------------------------------------- //
  // ENDER PEARL AND CHORUS FRUIT
  // -------------------------------------------- //

  // Here you can enable or disable ender pearl or chorus fruit usage
  "allowEnderPearlInEnemyTerritory": true,
  "allowEnderPearlInWildernessTerritory": true,
  "allowEnderPearlInOwnTerritory": true,
  "allowEnderPearlInOtherTerritory": true,
  
  "allowChorusFruitInEnemyTerritory": true,
  "allowChorusFruitInWildernessTerritory": true,
  "allowChorusFruitInOwnTerritory": true,
  "allowChorusFruitInOtherTerritory": true,

  // -------------------------------------------- //
  // LOGGING
  // -------------------------------------------- //
 
  // Here you can disable logging of certain events to the server console.
 
  "logFactionCreate": true,
  "logFactionDisband": true,
  "logFactionJoin": true,
  "logFactionKick": true,
  "logFactionLeave": true,
  "logLandClaims": true,
  "logMoneyTransactions": true,

  // -------------------------------------------- //
  // TAX
  // -------------------------------------------- //

  // Should the tax system be enabled?
  "taxEnabled": false,

  // How much can you tax a player?
  "taxPlayerMinimum": -10,
  "taxPlayerMaximum": 10,

  // When is a player inactive?
  "taxInactiveDays": 3,

  // When the last run time was (in unix time)
  // 0 means never
  "taxTaskLastMillis": 0,

  // Tax run when?
  // 0 means at midnight UTC it can be offset by a certain millis
  "taxTaskInvocationOffsetMillis": 0,

  // How often should the task be run?
  "taxTaskPeriodMillis": 86400000,

  // -------------------------------------------- //
  // RANKS
  // -------------------------------------------- //

  "defaultRanks": [
    {
      "name": "Leader",
      "priority": 400,
      "prefix": "**"
    },
    {
      "name": "Officer",
      "priority": 300,
      "prefix": "*"
    },
    {
      "name": "Member",
      "priority": 200,
      "prefix": "+"
    },
    {
      "name": "Recruit",
      "priority": 100,
      "prefix": "-"
    }
  ],

  // -------------------------------------------- //
  // PERMISSIONS
  // -------------------------------------------- //
  
  // Default rank permissions
  "perm2default": {
    "build": [
      "LEADER",
      "OFFICER",
      "MEMBER"
    ],
    "painbuild": [],
    "door": [
      "LEADER",
      "OFFICER",
      "MEMBER",
      "RECRUIT",
      "ALLY"
    ],
    "button": [
      "LEADER",
      "OFFICER",
      "MEMBER",
      "RECRUIT",
      "ALLY"
    ],
    "lever": [
      "LEADER",
      "OFFICER",
      "MEMBER",
      "RECRUIT",
      "ALLY"
    ],
    "container": [
      "LEADER",
      "OFFICER",
      "MEMBER"
    ],
    "name": [
      "LEADER"
    ],
    "desc": [
      "LEADER",
      "OFFICER"
    ],
    "motd": [
      "LEADER",
      "OFFICER"
    ],
    "invite": [
      "LEADER",
      "OFFICER"
    ],
    "kick": [
      "LEADER",
      "OFFICER"
    ],
    "rank": [
      "LEADER",
      "OFFICER"
    ],
    "title": [
      "LEADER",
      "OFFICER"
    ],
    "warp": [
      "LEADER",
      "OFFICER",
      "MEMBER",
      "RECRUIT",
      "ALLY"
    ],
    "setwarp": [
      "LEADER",
      "OFFICER"
    ],
    "deposit": [
      "LEADER",
      "OFFICER",
      "MEMBER",
      "RECRUIT",
      "ALLY",
      "TRUCE",
      "NEUTRAL",
      "ENEMY"
    ],
    "withdraw": [
      "LEADER"
    ],
    "territory": [
      "LEADER",
      "OFFICER"
    ],
    "access": [
      "LEADER",
      "OFFICER"
    ],
    "VOTE": [
      "LEADER",
      "OFFICER",
      "MEMBER",
      "RECRUIT"
    ],
    "createvote": [
      "LEADER",
      "OFFICER"
    ],
    "claimnear": [
      "LEADER",
      "OFFICER",
      "MEMBER",
      "RECRUIT",
      "ALLY"
    ],
    "tax": [
      "LEADER"
    ],
    "rel": [
      "LEADER",
      "OFFICER"
    ],
    "disband": [
      "LEADER"
    ],
    "flags": [
      "LEADER"
    ],
    "perms": [
      "LEADER"
    ],
    "status": [
      "LEADER",
      "OFFICER"
    ]
  },
 
  // -------------------------------------------- //
  // ENUMERATIONS
  // -------------------------------------------- //
 
  // These values are fine for most standard bukkit/spigot servers.
  // If you however are using mods that add new item/block types you might want to add them here.
  // This way they can be protected in Faction territory.
 
  "materialsEditOnInteract": [],
  "materialsEditTools": [],
  "materialsDoor": [],
  "materialsContainer": [],
  "materialsButton": [],
  "materialsPressurePlate": [],
  "materialsWindChargeBreakable": [],
  "materialsVehicle": [],
  "materialsNarrowBlocksFences": [],
  "materialsNarrowBlocksPanes": [],
  "entityTypesEditOnInteract": [],
  "entityTypesEditOnDamage": [],
  "entityTypesContainer": [],
  "entityTypesBoats": [],
  "entityTypesMonsters": [],
  "entityTypesAnimals": [],
  
  // -------------------------------------------- //
  // INTEGRATION: LWC
  // -------------------------------------------- //
 
  // Do you need faction build rights in the territory to create an LWC protection there?
  "lwcMustHaveBuildRightsToCreate": true,
 
  // The config option above does not handle situations where a player creates an LWC protection in Faction territory and then leaves the faction.
  // The player would then have an LWC protection in a territory where they can not build.
  // Set this config option to true to enable an automatic removal feature.
  // LWC protections that couldn't be created will be removed on an attempt to open them by any player.
  "lwcRemoveIfNoBuildRights": false,
 
  // WARN: Experimental and semi buggy.
  // If you change this to true: alien LWC protections will be removed upon using /f set.
  "lwcRemoveOnChange": {
    "BUY": false, // when claiming from wilderness
    "SELL": false, // when selling back to wilderness
    "CONQUER": false, // when claiming from another player faction
    "PILLAGE": false // when unclaiming (to wilderness) from another player faction
  },

  // -------------------------------------------- //
  // INTEGRATION: WorldGuard
  // -------------------------------------------- //

  // Global WorldGuard Integration Switch
  "worldguardCheckEnabled": false,

  // Enable the WorldGuard check per-world 
  // Specify which worlds the WorldGuard Check can be used in
  "worldguardCheckWorldsEnabled": {
    "standard": true,
    "exceptions": []
  },
 
  // -------------------------------------------- //
  // INTEGRATION: ECONOMY
  // -------------------------------------------- //
 
  // Should economy features be enabled?
  // This requires that you have the external plugin called "Vault" installed.
  "econEnabled": true,
 
  // When paying a cost you may specify an account that should receive the money here.
  // Per default "" the money is just destroyed.
  "econUniverseAccount": "",
 
  // What is the price per chunk when using /f set?
  "econChunkCost": {
    "BUY": 1.0, // when claiming from wilderness
    "SELL": 0.0, // when selling back to wilderness
    "CONQUER": 0.0, // when claiming from another player faction
    "PILLAGE": 0.0 // when unclaiming (to wilderness) from another player faction
  },
 
  // What is the price to create a faction?
  "econCostCreate": 100.0,
 
  // And so on and so forth ... you get the idea.
  "econCostWarpAdd": 0.0,
  "econCostWarpRemove": 0.0,
  "econCostJoin": 0.0,
  "econCostLeave": 0.0,
  "econCostKick": 0.0,
  "econCostInvite": 0.0,
  "econCostDeinvite": 0.0,
  "econCostWarpGo": 0.0,
  "econCostName": 0.0,
  "econCostDescription": 0.0,
  "econCostTitle": 0.0,
  "econCostFlag": 0.0,
  "econRelCost": {
    "ENEMY": 0.0,
    "ALLY": 0.0,
    "TRUCE": 0.0,
    "NEUTRAL": 0.0
  },
 
  // Should the faction bank system be enabled?
  // This enables the command /f money.
  "bankEnabled": true,
 
  // What costs should the faciton bank take care of?
  // If you set this to false the player executing the command will pay instead.
  "bankFactionPaysCosts": true,

  // -------------------------------------------- //
  // INTEGRATION: DYNMAP
  // -------------------------------------------- //

  // Should the dynmap intagration be used?
  "dynmapEnabled": true,

  // Should the dynmap updates be logged to console output?
  "dynmapLogTimeSpent": false,

  // Name of the Factions layer
  "dynmapLayerName": "Factions",
  
  // Should the layer be visible per default
  "dynmapLayerHiddenByDefault": false,

  // Ordering priority in layer menu (low goes before high - default is 0)
  "dynmapLayerPriority": 2,
  
  // (optional) set minimum zoom level before layer is visible (0 = defalt, always visible)
  "dynmapLayerMinimumZoom": 0,

  // Format for popup - substitute values for macros
  "dynmapFactionDescription": "<div class=\"infowindow\">\n<span style=\"font-weight: bold; font-size: 150%;\">%name%</span></br>\n<span style=\"font-style: italic; font-size: 110%;\">%description%</span></br>\n</br>\n<span style=\"font-weight: bold;\">Leader:</span> %players.leader%</br>\n<span style=\"font-weight: bold;\">Members:</span> %players%</br>\n</br>\n<span style=\"font-weight: bold;\">Age:</span> %age%</br>\n<span style=\"font-weight: bold;\">Bank:</span> %money%</br>\n</br>\n<span style=\"font-weight: bold;\">Flags:</span></br>\n%flags.table3%\n</div>",
  
  // Enable the %money% macro. Only do this if you know your economy manager is thread safe.
  "dynmapShowMoneyInDescription": false,

  // Optional setting to limit which regions to show.
  // If empty all regions are shown.
  // Specify Faction either by name or UUID.
  // To show all regions on a given world, add 'world:<worldname>' to the list.
  "dynmapVisibleFactions": [],

  // Optional setting to hide specific Factions.
  // Specify Faction either by name or UUID.
  // To hide all regions on a given world, add 'world:<worldname>' to the list.
  "dynmapHiddenFactions": [],

  // Default Faction styles
  "dynmapDefaultStyle": {
    "lineColor": "#00FF00",
    "lineOpacity": 0.8,
    "lineWeight": 3,
    "fillColor": "#00FF00",
    "fillOpacity": 0.35,
    "homeMarker": "greenflag",
    "boost": false
  },

  // Optional per Faction style overrides. Any defined replace those in dynmapDefaultStyle.
  // Specify Faction either by name or UUID.
  "dynmapFactionStyles": {
    "SafeZone": {
      "lineColor": "#FF00FF",
      "fillColor": "#FF00FF",
      "boost": false
    },
    "WarZone": {
      "lineColor": "#FF0000",
      "fillColor": "#FF0000",
      "boost": false
    }
  }
}
```


## Flags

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

## Permissions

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

# Supported Integrations

Factions supports several integrations with external plugins. Additionally, plugins can integrate directly with Factions using the Factions and MassiveCore API. If you are a developer and want more details on integrating Factions with your plugin, see the developer integration guide. Integrations built directly into Factions include:

- [Dynmap](https://www.spigotmc.org/resources/dynmap%C2%AE.274/)
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
- [WorldGuard](https://dev.bukkit.org/projects/worldguard)

## Dynmap Integration

Factions supports displaying faction claims on Dynmap.

**MORE DETAILS TO COME**

## PlaceholderAPI Integration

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

### Modifiers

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

## WorldGuard Integration

Factions supports WorldGuard by preventing claims in WorldGuard regions - unless the claiming player is in admin override mode, or has the `factions.allowregionclaim.{regionId}` permission (with the region ID they are allowed to claim in).

The WorldGuard integration can be enabled or disabled in the main config.

---

# Credits

Continuation of [Factions 3](https://github.com/magnusulf/Factions) by Madus, which was a continuation of [MassiveCraft Factions 2](https://github.com/MassiveCraft/Factions) by Cayorion, Ulumulu1510, MarkehMe, and Brettflan.