![Factions Logo](https://jeremyfail.dev/projects/plugins/factions/img/hero.png)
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
* **/f home [faction=you]** - teleport to your faction home warp
* **/f sethome [faction=you]** - set your faction home warp
* **/f unsethome or /f delhome [faction=you]** - unset your faction home warp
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
* `factions.basecommand`: use main factions command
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
* `factions.chunkname`: set chunk name
* `factions.claim`: claim faction territory
    * `factions.claim.one`: claim a single chunk
    * `factions.claim.auto`: claim as you walk around
    * `factions.claim.fill`: claim by filling
    * `factions.claim.square`: claim by square and radius
    * `factions.claim.circle`: claim by circle and radius
    * `factions.claim.all`: claim all faction land
* `factions.create`: create new faction
* `factions.description`: change faction description
* `factions.disband`: disband faction
* `factions.documentation`: show documentation
    * `factions.documentation.flags`: show flag documentation
    * `factions.documentation.power`: show power documentation
    * `factions.documentation.perms`: show perms documentation
    * `factions.documentation.ranks`: show rank documentation
    * `factions.documentation.tax`: show tax documentation
    * `factions.documentation.warps`: show warp documentation
* `factions.expansions`: list expansions
* `factions.faction`: show faction information
* `factions.flag`: manage faction flags
    * `factions.flag.list`: list flags
    * `factions.flag.set`: set flags
    * `factions.flag.show`: show flags
* `factions.fly`: faction fly
    * `factions.fly.other`: set faction fly for others
* `factions.invite`: manage invites
    * `factions.invite.list`: list invited players
        * `factions.invite.list.other`: list invited players of another factions
    * `factions.invite.add`: invite player
    * `factions.invite.remove`: revoke an invite
* `factions.join`: join faction
* `factions.join.others`: have another player join faction
* `factions.kick`: kick player from faction
* `factions.leave`: leave your faction
* `factions.list`: list all factions
* `factions.map`: show territory map
* `factions.money`: manage faction money
    * `factions.money.balance`: show faction money
    * `factions.money.balance.any`: show another factions money
    * `factions.money.deposit`: deposit to faction
    * `factions.money.f2f`: transfer f --> f
    * `factions.money.f2p`: transfer f --> p
    * `factions.money.p2f`: transfer p --> f
    * `factions.money.withdraw`: withdraw from faction
* `factions.motd`: faction motd
* `factions.open`: set if invitation is required to join
* `factions.perm`: change faction permissions
    * `factions.perm.list`: list perms
    * `factions.perm.set`: set perms
    * `factions.perm.show`: show who has perm
    * `factions.perm.view`: view perms given to
    * `factions.perm.viewall`: view all perms held by
* `factions.player`: show player information
* `factions.rank`: manage/show ranks
    * `factions.rank.show`: show rank
    * `factions.rank.set`: set rank
    * `factions.rank.list`: list ranks
    * `factions.rank.edit`: edit ranks
    * `factions.rank.edit.create`: create rank
    * `factions.rank.edit.name`: set rank name
    * `factions.rank.edit.prefix`: set rank prefix
    * `factions.rank.edit.priority`: set rank priority
    * `factions.rank.edit.delete`: delete rank
* `factions.relation`: manage faction relations
    * `factions.relation.list`: list all factions with certain relation
    * `factions.relation.set`: set relation wish to another faction
    * `factions.relation.wishes`: list the relation wishes
* `factions.seechunk`: see the chunk you stand in
* `factions.status`: show status
* `factions.tax`: manage taxes
    * `factions.tax.faction`: show faction tax
    * `factions.tax.player`: show player tax
    * `factions.tax.run`: run a tax collection
    * `factions.tax.set`: set taxes
* `factions.name`: set faction name
* `factions.title`: set player title
    * `factions.title.color`: set player title with color
* `factions.territorytitles`: toggle territory titles
* `factions.top`: show faction top
* `factions.unclaim`: unclaim faction territory
    * `factions.unclaim.one`: unclaim a single chunk
    * `factions.unclaim.auto`: unclaim as you walk around
    * `factions.unclaim.fill`: unclaim by filling
    * `factions.unclaim.square`: unclaim by square and radius
    * `factions.unclaim.circle`: unclaim by circle and radius
    * `factions.unclaim.all`: unclaim all faction land
* `factions.vote`: vote in faction votes
    * `factions.vote.do`: do vote
    * `factions.vote.list`: list votes
    * `factions.vote.show`: show vote result
    * `factions.vote.create`: create a vote
    * `factions.vote.remove`: remove a vote
* `factions.warp`: use warps
    * `factions.warp.go`: go to a warp
    * `factions.warp.list`: list warps
    * `factions.warp.add`: add new warp
    * `factions.warp.remove`: remove warp
* `factions.unstuck`: teleport to nearest wilderness
* `factions.config`: edit the factions config
* `factions.version`: see plugin version

### Server Operator/Admin Permissions
* `factions.override`: enable admin override mode
* `factions.clean`: clean the factions database
* `factions.moneyconvert`: convert to the new money system
* `factions.powerboost`: manage powerboosts
    * `factions.powerboost.faction`: manage faction powerboost
        * `factions.powerboost.faction.add`: add faction powerboost
        * `factions.powerboost.faction.multiply`: multiply faction powerboost
        * `factions.powerboost.faction.set`: set faction powerboost
        * `factions.powerboost.faction.show`: show faction powerboost
        * `factions.powerboost.faction.take`: take faction powerboost
    * `factions.powerboost.player`: manage player powerboosts
        * `factions.powerboost.player.add`: add player powerboost
        * `factions.powerboost.player.multiply`: multiply player powerboost
        * `factions.powerboost.player.set`: set player powerboost
        * `factions.powerboost.player.show`: display player powerboost
        * `factions.powerboost.player.take`: take player powerboost
* `factions.setpower`: set a faction or player's power

# Configuration

Configuring Factions is **optional**. The default configuration works perfectly in most cases.

Factions can be fully configured while your server is running! Use the `/f config` command to modify main configuration values while in-game, or you can edit and save any of the configuration files. The modifications will automatically be detected and loaded into the server after a few seconds. You don’t need to run any additional reload command or restart the server for the modified settings to take effect.

## Main

You can modify the main configuration settings. This configuration file is located at `/mstore/factions_mconf/instance.json`.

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

  // Set this option to false to prevent players from hurting neutral players while they are in the neutral
  // player's territory. By default this is enabled to treat neutral players more like enemies (i.e. assume they
  // are hostile rather than friendly). If disabled, neutral players will not be able to be hurt while they are 
  // in their own territory, treating neutral players more like allies.
  "enablePVPAgainstNeutralInTheirTerritory": true,
 
  // Inside your own faction territory you take less damage.
  // 0.1 means that you take 10% less damage at home.
  "territoryShieldFactor": 0.1,

  // Make faction disbanding a confirmation thing
  "requireConfirmationForFactionDisbanding": true,

  // At what speed can players fly with /f fly?
  "flySpeed": 0.1,

  // Will flying be disabled on pvp?
  "flyDisableOnPvp": false,

  // The date format used when displaying the founded date of a faction
  // Follows Java's SimpleDateFormat patterns
  // For reference: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/SimpleDateFormat.html
  "foundedDateFormat": "yyyy-MM-dd",
 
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

  // SEE ADDITIONAL DETAILS ABOUT HOW TO CONFIGURE THESE VALUES IN THE INTEGRATION SECTION BELOW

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

# Supported Integrations

Factions supports several integrations with external plugins. Additionally, plugins can integrate directly with Factions using the Factions and MassiveCore API. If you are a developer and want more details on integrating Factions with your plugin, see the [development guide](https://github.com/JeremyFail/MassiveCraft/wiki/%E2%80%90-Factions-Development-Guide-%E2%80%90). Integrations built directly into Factions include:

- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
- [Dynmap](https://www.spigotmc.org/resources/dynmap%C2%AE.274/)
- [WorldGuard](https://dev.bukkit.org/projects/worldguard)

## PlaceholderAPI Integration

Factions supports placeholders for use with other plugins via PlaceholderAPI. The following placeholders exist:

#### Faction Placeholders
- `%factions_faction_internal_id%` - The internal unique ID of the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_name%` - The name of the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_nameforce%` - the name of the faction the player is a member of (even if they are not a member of a faction)
- `%factions_faction_description%` - The description of the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_power%` - the current power of the faction the player is a member of
- `%factions_faction_powermax%` - the maximum amount of power that the faction the player is a member of can have
- `%factions_faction_powerboost%` - the current power boost that the faction the player is a member of has (if any)
- `%factions_faction_money_balance%` - the current money balance of the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_leader%` - the name of the faction leader of the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_founded%` - the founded date of the faction the player is a member of (format configurable in the config - will be blank if they are not a member of a faction)
- `%factions_faction_peaceful%` - true/false if the faction the player is a member of is peaceful (will be blank if they are not a member of a faction)
- `%factions_faction_home_formatted%` - the location of the faction home warp in the format `World (x, y, z)` (will be blank if there is no faction home warp)
- `%factions_faction_home_world%` - the world the faction home warp is in (will be blank if there is no faction home warp)
- `%factions_faction_home_x%` - the X coordinate the faction home warp is at (will be blank if there is no faction home warp)
- `%factions_faction_home_y%` - the Y coordinate the faction home warp is at (will be blank if there is no faction home warp)
- `%factions_faction_home_z%` - the Z coordinate the faction home warp is at (will be blank if there is no faction home warp)
- `%factions_faction_claims%` - the current number of claims of the faction the player is a member of
- `%factions_faction_onlinemembers%` - the current number of online members of the faction the player is a member of
- `%factions_faction_offlinemembers%` - the current number of offline members of the faction the player is a member of
- `%factions_faction_allmembers%` - the current number of members of the faction the player is a member of
- `%factions_faction_allies%` - the number of allied factions to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_allies_players%` - the number of allied players to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_allies_players_online%` - the number of allied players online to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_allies_players_offline%` - the number of allied players offline to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_enemies%` - the number of enemy factions to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_enemies_players%` - the number of enemy players to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_enemies_players_online%` - the number of enemy players online to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_enemies_players_offline%` - the number of enemy players offline to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_truces%` - the number of truce factions to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_truces_players%` - the number of truce players to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_truces_players_online%` - the number of truce players online to the faction the player is a member of (will be blank if they are not a member of a faction)
- `%factions_faction_truces_players_offline%` - the number of truce players offline to the faction the player is a member of (will be blank if they are not a member of a faction)

#### Territory Placeholders
These placeholders work similarly to the Faction ones above, but instead of using the faction the player is currently a member of, they will use the faction the player is currently standing in.
- `%factions_faction_territory_internal_id%` - The internal unique ID of the faction the player is standing in
- `%factions_faction_territory_name%` - The name of the faction the player is standing in
- `%factions_faction_territory_description%` - The description of the faction the player is standing in
- `%factions_faction_territory_power%` - the current power of the faction the player is standing in
- `%factions_faction_territory_powermax%` - the maximum amount of power that the faction the player is standing in can have
- `%factions_faction_territory_powerboost%` - the current power boost that the faction the player is standing in has (if any)
- `%factions_faction_territory_money_balance%` - the current money balance of the faction the player is standing in
- `%factions_faction_territory_leader%` - the name of the faction leader of the faction the player is standing in
- `%factions_faction_territory_founded%` - the founded date of the faction the player is standing in (format configurable in the config)
- `%factions_faction_territory_peaceful%` - true/false if the faction the player is standing in is peaceful
- `%factions_faction_territory_relation_color%` - the relationship color of the faction the player is standing in compared to the faction the player is a member of
- `%factions_faction_territory_claims%` - the current number of claims of the faction the player is standing in
- `%factions_faction_territory_onlinemembers%` - the current number of online members of the faction the player is standing in
- `%factions_faction_territory_offlinemembers%` - the current number of offline members of the faction the player is standing in
- `%factions_faction_territory_allmembers%` - the current number of members of the faction the player is standing in
- `%factions_faction_territory_allies%` - the number of allied factions to the faction the player is standing in 
- `%factions_faction_territory_allies_players%` - the number of allied players to the faction the player is standing in
- `%factions_faction_territory_allies_players_online%` - the number of allied players online to the faction the player is standing in 
- `%factions_faction_territory_allies_players_offline%` - the number of allied players offline to the faction the player is standing in
- `%factions_faction_territory_enemies%` - the number of enemy factions to the faction the player is standing in
- `%factions_faction_territory_enemies_players%` - the number of enemy players to the faction the player is standing in
- `%factions_faction_territory_enemies_players_online%` - the number of enemy players online to the faction the player is standing in
- `%factions_faction_territory_enemies_players_offline%` - the number of enemy players offline to the faction the player is standing in
- `%factions_faction_territory_truces%` - the number of truce factions to the faction the player is standing in
- `%factions_faction_territory_truces_players%` - the number of truce players to the faction the player is standing in
- `%factions_faction_territory_truces_players_online%` - the number of truce players online to the faction the player is standing in
- `%factions_faction_territory_truces_players_offline%` - the number of truce players offline to the faction the player is standing in

#### Player Placeholders
- `%factions_player_name%` - The player's name
- `%factions_player_power%` - The current power of the player
- `%factions_player_powermax%` - The maximum amount of power a player can have
- `%factions_player_rank%` - The name of the rank the player holds (will be blank if they are not in a faction)
- `%factions_player_rankforce%` - The name of the rank the player holds (even if they are not in a faction)
- `%factions_player_rankprefix%` - The prefix of the rank the player holds (will be blank if they are not in a faction)
- `%factions_player_rankprefixforce%` - The prefix of the rank the player holds (even if they are not in a faction)
- `%factions_player_title%` - The title the player currently holds (will be blank if they are not in a faction/don't have a title)

#### Relational Placeholders
- `%rel_factions_relation%` - The relationship name of the player compared to another player (example: if a player is an ally, will display the word "Ally")
- `%rel_factions_relation_lowercase%` - lowercase version of the above (this could also be achieved using modifiers)
- `%rel_factions_relation_color%` - The relationship color of the player compared to another player (example: if a player is an ally, will use the configured ally color from the Factions configuration)

#### Legacy Placeholders
Please note that some legacy placeholders do still work/exist and are not documented in the lists above - they are not officially supported and are subject to removal in future versions. We recommend using the above placeholders and only officially support those in the lists above.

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

## Dynmap Integration

The Dynmap integration automatically creates visual representations of faction territories on the Dynmap web interface. It automatically updates asynchronously every 15 seconds to update territory displays on the map without impacting server performance.

### Features

#### Territory Visualization
- **Area Markers**: Faction territories are displayed as colored polygonal areas on the map
- **Multi-World Support**: Territories are shown across all worlds where factions have claims
- **Connected Territory Detection**: Adjacent chunks are automatically grouped into single polygons
- **Real-Time Updates**: Territory changes are reflected on the map within 15 seconds

#### Faction Information Popups
When clicking on a faction territory, detailed information is displayed including:
- Faction name and description
- Leader and member list
- Faction age
- Bank balance (if economy integration is enabled)
- Faction flags in a formatted table

#### Visual Customization
- **Per-Faction Styling**: Different factions can have unique colors and styles
- **Special Faction Styling**: SafeZone and WarZone have distinct default appearances
- **Line and Fill Properties**: Customizable border and fill colors, opacity, and line weight
- **Layer Management**: Factions appear on a dedicated map layer

### Basic Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `dynmapEnabled` | `true` | Enable/disable the entire Dynmap integration |
| `dynmapLogTimeSpent` | `false` | Log performance timing information to console |
| `dynmapLayerName` | `"Factions"` | Name of the layer in Dynmap's layer menu |
| `dynmapLayerHiddenByDefault` | `false` | Whether the layer is hidden when first loading the map |
| `dynmapLayerPriority` | `2` | Layer ordering priority (lower numbers appear first) |
| `dynmapLayerMinimumZoom` | `0` | Minimum zoom level before layer becomes visible |

### Faction Information Display

The faction popup description is customizable using the `dynmapFactionDescription` setting. It supports various macros (placeholders) that will be replaced with real information about the faction:

| Macro | Description |
|-------|-------------|
| `%name%` | Faction name |
| `%description%` | Faction description |
| `%players%` | List of faction members |
| `%players.count%` | Number of players in the faction |
| `%players.leader%` | Faction leader name |
| `%age%` | How long the faction has existed |
| `%money%` | Faction bank balance |
| `%flags.table1%` - `%flags.table10%` | Faction flags in 1-10 column tables |
| `%flags.map%` | All faction flags as a map (flag: value) |


**Dynamic Flag Macros:**
For each faction flag (like `monsters`, `pvp`, `explosions`, etc.), you can use:
- `%flagname.bool%` - The boolean value (true/false) of if it is enabled/disabled
- `%flagname.boolcolor%` - Boolean value with green/red color formatting
- `%flagname.color%` - Flag name with green/red color formatting

**Flag Table System:**
The `%flags.tableX%` macros automatically arrange all faction flags into HTML tables with X columns. For example:
- `%flags.table1%` creates a single-column list
- `%flags.table3%` creates a 3-column table (default used in template)
- `%flags.table5%` creates a 5-column table for more compact display

The flags are displayed with color coding: green for enabled flags, red for disabled flags. 

**Default Description Template:**

The description template uses HTML to display since it is displayed in a browser.

```html
<div class="infowindow">
<span style="font-weight: bold; font-size: 150%;">%name%</span></br>
<span style="font-style: italic; font-size: 110%;">%description%</span></br>
</br>
<span style="font-weight: bold;">Leader:</span> %players.leader%</br>
<span style="font-weight: bold;">Members:</span> %players%</br>
</br>
<span style="font-weight: bold;">Age:</span> %age%</br>
<span style="font-weight: bold;">Bank:</span> %money%</br>
</br>
<span style="font-weight: bold;">Flags:</span></br>
%flags.table3%
</div>
```

### Visibility Control

| Setting | Description |
|---------|-------------|
| `dynmapVisibleFactions` | Faction names/UUIDs to show (empty = show all) |
| `dynmapHiddenFactions` | Faction names/UUIDs to hide |
| `dynmapShowMoneyInDescription` | Enable the `%money%` macro (requires thread-safe economy) |

**World-Specific Visibility:**
- Add `world:<worldname>` to show/hide all factions in a specific world
- Faction specification supports both names and UUIDs

### Visual Styling

#### Default Style Properties

By default, factions will all display the same on the map (same color/fill/etc.). This can be modified in the config with the setting `dynmapDefaultStyle`. The defaults are:

| Property | Default | Description |
|----------|---------|-------------|
| Line Color | `#00FF00` (Green) | Border color of territory areas |
| Line Opacity | `0.8` | Border transparency (0.0-1.0) |
| Line Weight | `3` | Border thickness in pixels |
| Fill Color | `#00FF00` (Green) | Interior fill color |
| Fill Opacity | `0.35` | Fill transparency (0.0-1.0) |
| Home Marker | `greenflag` | Icon used for faction homes |
| Boost | `false` | Whether areas appear above other markers |

#### Per-Faction Style Overrides

The `dynmapFactionStyles` setting allows customization of specific factions.

NOTE: Comments have been added to the below to explain the values, but these comments should not be added to your actual configuration file as it will cause errors.

```javascript
"dynmapFactionStyles": {
  "MyFactionName": {
    "lineColor": "#0000FF",  // Blue borders
    "fillColor": "#0000FF",  // Blue fill
    "lineOpacity": 1.0,      // Solid borders
    "fillOpacity": 0.5,      // Semi-transparent fill
    "boost": true            // Appear above other markers
  }
}
```

**Default Special Faction Styles:**
A few default styles exist for SafeZone and WarZone, but these can be modified.
```javascript

"SafeZone": {
  "lineColor": "#FFAA00",    // Gold
  "fillColor": "#FFAA00",    // Gold
  "boost": false
},
"WarZone": {
  "lineColor": "#FF0000",    // Red
  "fillColor": "#FF0000",    // Red
  "boost": false
}
```

### Troubleshooting

#### Common Issues

- **Territories not showing**: Check `dynmapEnabled` and visibility settings
- **Performance problems**: Enable `dynmapLogTimeSpent` to identify bottlenecks
- **Money not displaying**: Ensure economy plugin is thread-safe then be sure to enable `dynmapShowMoneyInDescription`
- **Wrong colors**: Verify faction names in `dynmapFactionStyles` match exactly

#### Debug Options

- Set `dynmapLogTimeSpent` in the config to `true` to monitor update performance
- Check console for Dynmap integration error messages
- Verify faction visibility with `dynmapVisibleFactions` and `dynmapHiddenFactions`

## WorldGuard Integration

Factions supports WorldGuard by preventing claims in WorldGuard regions - unless the claiming player is in admin override mode, or has the `factions.allowregionclaim.{regionId}` permission (with the region ID they are allowed to claim in).

The WorldGuard integration can be enabled or disabled in the main config.

# Credits

Continuation of [Factions 3](https://github.com/magnusulf/Factions) by Madus, which was a continuation of [MassiveCraft Factions 2](https://github.com/MassiveCraft/Factions) by Cayorion, Ulumulu1510, MarkehMe, and Brettflan.