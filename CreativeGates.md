![CreativeGates Logo](https://jeremyfail.dev/projects/plugins/creativegates/img/hero.png)
Welcome to the CreativeGates Wiki!

CreativeGates is a simple, powerful portal plugin for Minecraft Spigot/Paper servers. It allows players to create teleportation gates and build gate networks without running a single command.

Below you will find useful instructions on how to setup/configure the CreativeGates plugin, as well as a list of commands and other useful resources that will help you successfully run CreativeGates on your Minecraft server

# Player Guide

### How to Create a Portal

1. **Build a Frame:**  
   - Make a rectangular frame using any solid block.
   - The frame can be any size and shape, as long as it is enclosed.
   - The frame must also contain two emerald blocks (this is configurable by server admins - contact your server administrator to find out the rules for the server you're playing on).

2. **Activate the Portal:**  
   - A [Clock](https://minecraft.wiki/w/Clock) is used for the initial creation of the gate. **Note:** The item used to create a gate can be configured by server admins - contact your server administrator to find out the rules for the server you're playing on.
   - Name the clock with an [Anvil](https://minecraft.wiki/w/Anvil) and click the inside of the gate frame with the clock. 
   - A gate will be created using the clock name as the gate network name.
   - Mind where you stand when you create the gate. That location will be used as the exit location for this gate.

3. **Repeat steps 1 and 2 in the other location(s) for the gate network**

4. **Travel:**  
   - Walk into the portal to teleport to a linked gate.

### Inspecting the Gate

[Blaze Powder](https://minecraft.wiki/w/Blaze_Powder) can be used on the gate to inspect it. When doing so you will see the network name and the amount of gates in the network. **Note:** The item used to inspect a gate can be configured by server admins - contact your server administrator to find out the rules for the server you're playing on.

Usage of this tool can be restricted to the gate creator by using magma cream as explained below.

### Enabling and Disabling Enter and Exit

[A Blaze Rod](https://minecraft.wiki/w/Blaze_Rod) can be used on the gate to toggle whether enter and exit is enabled or disabled. If enter is disabled nothing will happen when you walk into it. If exit is disabled the gate won’t be used as an exit by other gates. **Note:** The item used to enable/disable entry/exit for a gate can be configured by server admins - contact your server administrator to find out the rules for the server you're playing on.

Usage of this tool can be restricted to the gate creator by using magma cream as explained below.

### Restricting the Gate

[Magma Cream](https://minecraft.wiki/w/Magma_Cream) can be used on the gate to toggle whether the gate is restricted. Only the creator of the gate can do this. If the gate is restricted, only the creator can use tools on the gate. This will for example make the network name secret. **Note:** The item used to restrict a gate can be configured by server admins - contact your server administrator to find out the rules for the server you're playing on.

### Tips

- Only gates with the same network name are linked.
- If you break the frame, the portal will deactivate.

# Admin Guide

### Commands

| Command                        | Description                       | Permission                   |
|---------------------------------|-----------------------------------|------------------------------|
| `/cg` or `/creativegates`       | Base command, shows help          | `creativegates.cg`           |
| `/cg version`                   | Show plugin version               | `creativegates.cg.version`   |
| `/cg world`                     | World management commands         | `creativegates.cg.world`     |
| `/cg world list`                | List gates in a world             | `creativegates.cg.world.list`|
| `/cg world delete <world>`      | Delete all gates in a world       | `creativegates.cg.world.delete`|
| `/cg config`                    | Edit configuration (advanced)     | `creativegates.cg.config`    |

### Permissions

#### Player Permissions

| Node                   | Description                |
|------------------------|----------------------------|
| `creativegates.create` | Create a gate              |
| `creativegates.use`    | Use a gate                 |

#### Operator/Admin Permissions

| Node                                  | Description                       |
|---------------------------------------|-----------------------------------|
| `creativegates.create.bypassdisabled` | Create a gate in worlds that have gate creation disabled |
| `creativegates.cg`                    | Use base command                  |
| `creativegates.cg.world`              | Use world management commands     |
| `creativegates.cg.world.list`         | List gates in a world             |
| `creativegates.cg.world.delete`       | Delete all gates in a world       |
| `creativegates.cg.version`            | See plugin version                |
| `creativegates.cg.config`             | Edit configuration                |

### Configuration

#### Portal vs Water

CreativeGates can use either portal blocks or water blocks for portal content. You decide which to use in the configuration.

While nether portal blocks do work, one issue that can occur is that if a player creates a nether portal that would normally exit near your gate, when entering the nether portal, they might exit through your CreativeGate instead of the regular nether portal. If you encounter issues while also using standard nether portals, you can always disable the nether through your `server.properties` or game rules (depending on the version of Minecraft you are running) and add a custom nether map through other map plugins, along with a warp command or public portal to allow players to access that world. Alternatively, you can also switch to use water for your portals instead which would prevent that issue.

For water blocks to work you don’t need to do anything special. If you want both the vanilla nether world and portals while also using CreativeGates though, you may want to consider changing to use water portals in the config.

#### Supported Configuration Values

Configuring CreativeGates is **optional**. The default configuration works perfectly in most cases.

That said, you can modify the main configuration settings. This configuration file is located at `/mstore/creativegates_mconf/instance.json`. Modifications will automatically be detected and loaded into the server after a few seconds. You don’t need to run any additional reload command or restart the server for the modified settings to take effect.

**NOTE**: Comments have been added to the below to explain the values in these files, but these comments should not be added to your actual configuration file as it will cause errors.

```javascript
{
    // If you set this to false the plugin will be disabled.
    "enabled": true,
    
    // You can decide what you want the base command aliases to be here.
    "aliasesCg": ["cg", "creativegates", "creativegate"],
    
    // Should players hear a sound when teleporting through a CreativeGate?
    "teleportationSoundActive": true,
    
    // Should players receive a message when teleporting through a CreativeGate?
    "teleportationMessageActive": true,
    
    // Should players get permission to create gates per default? 
    // Valid options are “TRUE”, “FALSE”, “OP” and “NOT_OP”.
    "permissionDefaultCreate": "TRUE",
    
    // Should players get permission to use gates per default? 
    // Valid options are “TRUE”, “FALSE”, “OP” and “NOT_OP”.
    "permissionDefaultUse": "TRUE",
    
    // CreativeGates uses portal blocks for portals by default. 
    // Some people prefer portals made out of water. 
    // Set this to true to switch to water.
    "usingWater": false,
    
    // Should Zombified Piglins (previously known as Zombie Pigmen) 
    // be allowed to spawn from CreativeGates?
    "pigmanPortalSpawnAllowed": true,
    
    // This defines the maximum gate content size. The flood fill algorithm stops
    // running if no frame is found when the content has reached this size.
    "maxarea": 200,
    
    // The blocks required in the frame. Defaults to two emerald blocks.
    "blocksrequired": {
        "EMERALD_BLOCK": 2
    },
    
    // Is the name removed from the creation tool when creating a gate?
    "removingCreateToolName": true,
    
    // Is the whole create tool item removed when creating a gate?
    "removingCreateToolItem": false,
    
    // The material used for the gate creation tool.
    "materialCreate": "CLOCK",
    
    // The material used for the gate inspection tool.
    "materialInspect": "BLAZE_POWDER",
    
    // The material used for the network secrecy tool.
    "materialSecret": "MAGMA_CREAM",
    
    // The material used for the gate enter/exit mode tool.
    "materialMode": "BLAZE_ROD",
    
    // A comma-separated list of world names that do not allow creation of CreativeGates. 
    // This is used to limit CreativeGates creation to only specific worlds.
    // This does not prevent USAGE of gates in these worlds, only creation.
    // NOTE: Players with the creativegates.create.bypassdisabled permission will bypass this 
    //       restriction and be able to create CreativeGates in the worlds listed in this setting.
    "gateCreationDisabledWorlds": []
}
```

# Troubleshooting

- Make sure MassiveCore is installed and up to date.
- Check permissions if players cannot create or use gates.
- Ensure you have the required number of frame blocks as setup in the config.

For more help, open an issue on GitHub.

# Credits

Continuation of [CreativeGates 3](https://github.com/magnusulf/CreativeGates) by Madus, which was a continuation of [MassiveCraft CreativeGates 2](https://github.com/MassiveCraft/CreativeGates) by Cayorion and Ulumulu1510.