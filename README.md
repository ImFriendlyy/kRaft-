# kRaft - Water-Based Skyblock Plugin

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](https://github.com/ImFriendlyy/kRaft)
[![Minecraft Version](https://img.shields.io/badge/minecraft-1.21.8-blue)](https://papermc.io/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**kRaft** is a modern water-based skyblock plugin for Minecraft 1.21.8 (Paper/Leaf). Players start on floating rafts in an endless ocean world filled with coral reefs and marine life.

## 📋 Features

### Core Features
- 🌊 **Ocean World**: Entire world is an ocean biome with coral reefs and marine fauna
- 🏝️ **Floating Rafts**: Custom schematic-based islands that spawn on water
- 👥 **Team System**: Support for owners, co-owners, and members
- 🔒 **Protection**: Full island protection with customizable flags
- 📦 **Pre-Generation**: Pool of pre-generated islands for instant assignment
- 🌐 **Multi-Language**: Full Russian and English localization
- 💾 **Flexible Storage**: JSON, SQLite, or MySQL database options
- ⚡ **High Performance**: Async operations and optimized grid-based protection

### Island Management
- Create and manage personal floating rafts
- Invite players to join your island
- Promote members to co-owners
- Set custom spawn points
- Visit other players' islands
- Full permission system with roles

### Protection System
- Block break/place protection
- PvP toggle per island
- Chest access control
- Visitor permissions
- Spawn protection radius
- Entity damage protection
- **Water damage system**: Configurable negative effects when players enter water

## 🚀 Quick Start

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

## 📖 Commands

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

## ⚙️ Configuration

### config.yml

```yaml
# Language (ru or en)
language: en

# World settings
world:
  name: "raft_world"
  water_level: 62
  biome: OCEAN

# Island settings
island:
  size: 100          # Size of each island cell
  distance: 150      # Distance between islands
  auto_create: true  # Create island if pool is empty

# Schematic settings
schematics:
  folder: "plugins/kRaft/schematics"
  default: "default.schem"

# Pre-generation
pregen:
  enabled: true
  count: 10  # Islands to keep in pool

# Database (json, sqlite, or mysql)
database:
  type: "sqlite"
  sqlite:
    file: "plugins/kRaft/database.db"

# Default flags
default_flags:
  pvp: false
  allow_visit: true
  chest_access: false
  build: false
  spawn_protected: 5

# Water damage system
water_damage:
  enabled: true      # Enable water damage
  delay: 1.5         # Seconds before damage starts
  damage: 4.0        # Damage per second (4.0 = 2 hearts)
  effects:           # Potion effects to apply
    - BLINDNESS
    - CONFUSION      # Nausea

# Global spawn (for /raft eject)
global_spawn:
  world: "world"
  x: 0.0
  y: 64.0
  z: 0.0
```

### Island Flags

| Flag | Type | Description | Default |
|------|------|-------------|---------|
| `pvp` | boolean | Enable PvP on island | false |
| `allow_visit` | boolean | Allow visitors | true |
| `chest_access` | boolean | Allow visitors to open chests | false |
| `build` | boolean | Allow visitors to build | false |
| `spawn_protected` | integer | Protection radius around spawn | 5 |

## 👥 Roles & Permissions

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

## 🗄️ Database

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

## 🔌 Developer API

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

## 🌍 Localization

kRaft is fully localized in:
- 🇷🇺 Russian (`ru.yml`)
- 🇬🇧 English (`en.yml`)

To add a new language:

1. Copy `lang/en.yml` to `lang/<code>.yml`
2. Translate all messages
3. Set `language: <code>` in config.yml
4. Reload the plugin

## 🛠️ Building from Source

```bash
git clone https://github.com/ImFriendlyy/kRaft.git
cd kRaft
mvn clean package
```

The compiled JAR will be in `target/kRaft-1.0.0-SNAPSHOT.jar`

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/ImFriendlyy/kRaft/issues)
- **Documentation**: [Wiki](https://github.com/ImFriendlyy/kRaft/wiki)
- **Discord**: Coming soon!

## 🙏 Credits

- **Author**: ImFriendly
- **WorldEdit**: sk89q and contributors
- **Paper**: PaperMC team

## 📈 Statistics

- 50+ Java source files
- 18+ commands implemented
- 2 languages supported
- 3 database backends
- Full protection system
- Async operations

---

Made with ❤️ for the Minecraft community