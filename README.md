## Quick Start

### Requirements
- **Server**: Paper 1.21.8 or Leaf 1.21.8
- **Java**: Java 17 or higher
- **Plugin**: WorldEdit 7.3.0+

### Installation

1. **Download** the latest release from [Releases](https://github.com/ImFriendlyy/kRaft/releases)
2. **Install WorldEdit** (required dependency)
3. **Place** `kRaft-1.0.0.jar` in your `plugins/` folder
4. **Restart** your server
5. **Configure** `plugins/kRaft/config.yml` (optional)
6. **Add schematics** to `plugins/kRaft/schematics/` folder

### First Time Setup

1. Create a schematic using WorldEdit:
   - Build your starting raft
   - Place **exactly one BEDROCK block** where players should spawn
   - Save with: `/schem save default`
   - Move the `.schem` file to `plugins/kRaft/schematics/`

2. Configure the plugin:
   ```yaml
   world:
     name: "raft_world"
     water_level: 62
   
   island:
     size: 100
     distance: 150
   
   schematics:
     default: "default.schem"
   ```

3. Restart the server - the raft world will be created automatically!

## Commands

### Player Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/raft` | Teleport to your raft (creates if needed) | `raft.use` |
| `/raft help` | Show available commands | `raft.help` |
| `/raft setspawn` | Set spawn point on your raft | `raft.setspawn` |
| `/raft visit <player>` | Visit another player's raft | `raft.visit` |
| `/raft invite <player>` | Invite a player to your raft | `raft.invite` |
| `/raft accept <player>` | Accept an invitation | `raft.accept` |
| `/raft uninvite <player>` | Remove a member | `raft.uninvite` |
| `/raft members [player]` | List raft members | `raft.members` |
| `/raft info [player]` | View raft information | `raft.info` |
| `/raft eject <player>` | Eject player from your raft | `raft.eject` |
| `/raft promote <player>` | Promote member to co-owner | `raft.promote` |
| `/raft demote <player>` | Demote co-owner to member | `raft.demote` |

### Admin Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/raft delete <player>` | Delete a player's raft | `raft.admin.delete` |
| `/raft teleport <player>` | Teleport to any raft | `raft.admin.teleport` |
| `/raft tpuser <player> <target>` | Teleport player to another raft | `raft.admin.tpuser` |
| `/raft regen <player>` | Regenerate a raft | `raft.admin.regen` |
| `/raft give <player>` | Give a raft to a player | `raft.admin.give` |
| `/raft list [page]` | List all rafts | `raft.admin.list` |
| `/raft pregen create <count>` | Pre-generate rafts | `raft.admin.pregen.create` |
| `/raft pregen clear` | Clear pre-generated rafts | `raft.admin.pregen.clear` |
| `/raft schematic upload <name>` | Register a schematic | `raft.admin.schematic.upload` |
| `/raft flag set <player> <flag> <value>` | Set raft flags | `raft.admin.flag.set` |
| `/raft reload` | Reload configuration | `raft.admin.reload` |


### Island Flags

| Flag | Type | Description | Default |
|------|------|-------------|---------|
| `pvp` | boolean | Enable PvP on island | false |
| `allow_visit` | boolean | Allow visitors | true |
| `chest_access` | boolean | Allow visitors to open chests | false |
| `build` | boolean | Allow visitors to build | false |
| `spawn_protected` | integer | Protection radius around spawn | 5 |

## Roles & Permissions

### Island Roles

**Owner**
- Full control over the island
- Can build, break, and interact
- Can invite/remove members
- Can promote/demote members
- Can set spawn point
- Can change flags
- Can eject visitors

**Co-Owner**
- Same as owner except:
- Cannot promote/demote others
- Cannot remove owner

**Member**
- Can build, break, and interact on island
- Cannot invite others
- Cannot change settings

**Visitor**
- Limited by island flags
- Cannot build/break by default
- Cannot access chests by default
- Can visit if `allow_visit` is true

## Database

kRaft supports three storage types:

### JSON (Small Servers)
- Human-readable files
- Easy to edit manually
- Best for <100 islands

### SQLite (Recommended)
- Single database file
- No external dependencies
- Best for <1000 islands

### MySQL (Large Servers)
- Dedicated database server
- Best performance
- Required for multi-server setups

### Migration

To migrate between database types:

1. Stop the server
2. Change `database.type` in config.yml
3. Restart - data will be migrated automatically
4. Verify data and delete old storage

## Developer API

kRaft provides a full API for other plugins. See [API.md](API.md) for complete documentation.

### Quick Example

```java
// Get the plugin
KRaftPlugin plugin = (KRaftPlugin) Bukkit.getPluginManager().getPlugin("kRaft");

// Get island manager
IslandManager islandManager = plugin.getIslandManager();

// Check if location is on an island
Island island = islandManager.getIslandByLocation(location);
if (island != null) {
    UUID owner = island.getPrimaryOwner();
    // ...
}

// Create an island
islandManager.createIsland(playerUUID, playerName).thenAccept(island -> {
    // Island created!
});
```

## Localization

kRaft is fully localized in:
- 🇷🇺 Russian (`ru.yml`)
- 🇬🇧 English (`en.yml`)

To add a new language:

1. Copy `lang/en.yml` to `lang/<code>.yml`
2. Translate all messages
3. Set `language: <code>` in config.yml
4. Reload the plugin


Made with ❤️ for the Minecraft community
