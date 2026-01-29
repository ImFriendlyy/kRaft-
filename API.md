# kRaft API Documentation

## Overview

kRaft provides a comprehensive API for developers to integrate with the island system. The API includes interfaces, events, and utility methods for managing islands programmatically.

## Getting Started

### Maven/Gradle Dependency

Add kRaft as a dependency in your project:

**Maven:**
```xml
<dependency>
    <groupId>com.imfriendly</groupId>
    <artifactId>kRaft</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

**Gradle:**
```groovy
dependencies {
    compileOnly 'com.imfriendly:kRaft:1.0.0'
}
```

### Getting the API

There are two ways to access the kRaft API:

**Method 1: Service Provider (Recommended)**
```java
import com.imfriendly.kraft.api.RaftAPI;
import org.bukkit.Bukkit;

RaftAPI api = Bukkit.getServicesManager().getRegistration(RaftAPI.class).getProvider();
```

**Method 2: Plugin Instance**
```java
import com.imfriendly.kraft.KRaftPlugin;

KRaftPlugin plugin = (KRaftPlugin) Bukkit.getPluginManager().getPlugin("kRaft");
RaftAPI api = plugin.getAPI();
```

## API Interfaces

### RaftAPI Interface

Main API interface for interacting with the island system.

```java
public interface RaftAPI {
    /**
     * Get island by player UUID
     */
    Optional<IslandAPI> getIsland(UUID player);
    
    /**
     * Create an island for a player
     */
    CompletableFuture<IslandAPI> createIsland(UUID player);
    
    /**
     * Delete a player's island
     */
    CompletableFuture<Boolean> deleteIsland(UUID player);
    
    /**
     * Get the island at a specific location
     */
    Optional<IslandAPI> getIslandAt(Location location);
    
    /**
     * Get the raft world
     */
    World getRaftWorld();
}
```

### IslandAPI Interface

Interface for accessing island data and methods.

```java
public interface IslandAPI {
    UUID getOwner();
    Set<UUID> getCoOwners();
    Set<UUID> getMembers();
    Location getSpawnLocation();
    void setSpawnLocation(Location location);
    boolean hasFlag(String flag);
    Object getFlagValue(String flag);
    void setFlag(String flag, Object value);
    IslandRole getRole(UUID player);
    boolean canBuild(UUID player);
    boolean canInteract(UUID player);
}
```

## API Usage Examples

### Check if Player Has an Island

```java
RaftAPI api = getAPI();
UUID playerUUID = player.getUniqueId();

Optional<IslandAPI> island = api.getIsland(playerUUID);
if (island.isPresent()) {
    player.sendMessage("You have an island!");
} else {
    player.sendMessage("You don't have an island yet.");
}
```

### Create an Island

```java
RaftAPI api = getAPI();

api.createIsland(player.getUniqueId()).thenAccept(island -> {
    // Island created successfully
    Bukkit.getScheduler().runTask(plugin, () -> {
        player.sendMessage("Your island has been created!");
        Location spawn = island.getSpawnLocation();
        player.teleport(spawn);
    });
}).exceptionally(ex -> {
    // Handle error
    plugin.getLogger().severe("Failed to create island: " + ex.getMessage());
    return null;
});
```

### Get Island at Location

```java
RaftAPI api = getAPI();
Location location = player.getLocation();

Optional<IslandAPI> island = api.getIslandAt(location);
if (island.isPresent()) {
    UUID owner = island.get().getOwner();
    player.sendMessage("This island belongs to " + Bukkit.getOfflinePlayer(owner).getName());
}
```

### Check Player Permissions

```java
Optional<IslandAPI> island = api.getIsland(playerUUID);
if (island.isPresent()) {
    IslandAPI islandAPI = island.get();
    
    if (islandAPI.canBuild(playerUUID)) {
        player.sendMessage("You can build here!");
    }
    
    IslandRole role = islandAPI.getRole(playerUUID);
    switch (role) {
        case OWNER -> player.sendMessage("You are the owner!");
        case CO_OWNER -> player.sendMessage("You are a co-owner!");
        case MEMBER -> player.sendMessage("You are a member!");
        case VISITOR -> player.sendMessage("You are visiting!");
        default -> player.sendMessage("You don't have access to this island.");
    }
}
```

### Manage Island Flags

```java
Optional<IslandAPI> island = api.getIsland(playerUUID);
if (island.isPresent()) {
    IslandAPI islandAPI = island.get();
    
    // Get flag value
    boolean pvpEnabled = (boolean) islandAPI.getFlagValue("pvp");
    
    // Set flag value
    islandAPI.setFlag("pvp", true);
    islandAPI.setFlag("allow_visit", false);
    
    // Check if flag exists
    if (islandAPI.hasFlag("spawn_protected")) {
        int radius = (int) islandAPI.getFlagValue("spawn_protected");
    }
}
```

## Events System

kRaft fires custom events that other plugins can listen to. All events are cancellable and extend Bukkit's Event class.

### Available Events

1. **IslandCreateEvent** - Fired when an island is being created
2. **IslandDeleteEvent** - Fired when an island is being deleted
3. **IslandTeleportEvent** - Fired when a player teleports to an island
4. **IslandInviteEvent** - Fired when a player is invited to an island
5. **IslandJoinEvent** - Fired when a player joins an island
6. **IslandLeaveEvent** - Fired when a player leaves an island
7. **IslandRoleChangeEvent** - Fired when a player's role changes
8. **IslandFlagChangeEvent** - Fired when an island flag is changed

### Event Usage Examples

#### Listen for Island Creation

```java
import com.imfriendly.kraft.api.events.IslandCreateEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MyListener implements Listener {
    
    @EventHandler
    public void onIslandCreate(IslandCreateEvent event) {
        Player player = event.getPlayer();
        Island island = event.getIsland();
        
        player.sendMessage("§aWelcome to your new island!");
        
        // Cancel island creation if needed
        if (someCondition) {
            event.setCancelled(true);
        }
    }
}
```

#### Listen for Island Teleport

```java
@EventHandler
public void onIslandTeleport(IslandTeleportEvent event) {
    Player player = event.getPlayer();
    Island island = event.getIsland();
    Location destination = event.getDestination();
    
    // Modify destination
    destination.add(0, 5, 0);
    event.setDestination(destination);
    
    // Cancel teleport
    if (someCondition) {
        event.setCancelled(true);
        player.sendMessage("§cTeleport cancelled!");
    }
}
```

#### Listen for Role Changes

```java
@EventHandler
public void onRoleChange(IslandRoleChangeEvent event) {
    Player player = event.getPlayer();
    IslandRole oldRole = event.getOldRole();
    IslandRole newRole = event.getNewRole();
    
    player.sendMessage("§aYour role changed from " + oldRole + " to " + newRole);
}
```

#### Listen for Flag Changes

```java
@EventHandler
public void onFlagChange(IslandFlagChangeEvent event) {
    Island island = event.getIsland();
    String flag = event.getFlag();
    Object oldValue = event.getOldValue();
    Object newValue = event.getNewValue();
    
    // Log flag changes
    plugin.getLogger().info("Flag " + flag + " changed from " + oldValue + " to " + newValue);
    
    // Modify the new value
    if (flag.equals("pvp") && (boolean) newValue) {
        event.setNewValue(false); // Force PvP to stay disabled
    }
}
```

#### Listen for Invitations

```java
@EventHandler
public void onIslandInvite(IslandInviteEvent event) {
    Player inviter = event.getInviter();
    Player invited = event.getInvited();
    Island island = event.getIsland();
    
    // Check if player can be invited
    if (invited.hasPermission("some.permission")) {
        event.setCancelled(true);
        inviter.sendMessage("§cYou cannot invite this player!");
    }
}
```

## Old API (Legacy Support)

The following API is still available through the plugin instance for backward compatibility.

### Getting the Plugin Instance

```java
KRaftPlugin plugin = (KRaftPlugin) Bukkit.getPluginManager().getPlugin("kRaft");
if (plugin == null || !plugin.isEnabled()) {
    getLogger().warning("kRaft plugin not found!");
    return;
}
```

### Island Manager API

### Get Island by Owner
```java
IslandManager islandManager = plugin.getIslandManager();
UUID playerUUID = player.getUniqueId();
Island island = islandManager.getIslandByOwner(playerUUID);

if (island != null) {
    // Player has an island
}
```

### Get Island by Location
```java
Location location = player.getLocation();
Island island = islandManager.getIslandByLocation(location);

if (island != null) {
    // Location is within an island
    UUID owner = island.getOwners().iterator().next();
}
```

### Create Island for Player
```java
UUID playerUUID = player.getUniqueId();
String playerName = player.getName();

islandManager.createIsland(playerUUID, playerName).thenAccept(island -> {
    // Island created successfully
    Bukkit.getScheduler().runTask(plugin, () -> {
        player.sendMessage("Your island has been created!");
    });
}).exceptionally(ex -> {
    getLogger().severe("Failed to create island: " + ex.getMessage());
    return null;
});
```

### Check Island Membership
```java
Island island = islandManager.getIslandByLocation(location);
if (island != null) {
    UUID playerUUID = player.getUniqueId();
    
    if (island.isOwner(playerUUID)) {
        // Player is owner or co-owner
    } else if (island.isMember(playerUUID)) {
        // Player is a member
    } else {
        // Player is a visitor
    }
}
```

## Player Manager API

### Get or Create Player Data
```java
PlayerManager playerManager = plugin.getPlayerManager();
UUID playerUUID = player.getUniqueId();
String playerName = player.getName();

RaftPlayer raftPlayer = playerManager.getOrCreatePlayer(playerUUID, playerName);
```

### Manage Invitations
```java
// Add invitation
UUID inviterUUID = inviter.getUniqueId();
UUID inviteeUUID = invitee.getUniqueId();
playerManager.addInvitation(inviteeUUID, inviterUUID);

// Check invitation
if (playerManager.hasInvitation(inviteeUUID, inviterUUID)) {
    // Invitation exists
}

// Remove invitation
playerManager.removeInvitation(inviteeUUID, inviterUUID);
```

## Protection Manager API

### Check Permissions
```java
ProtectionManager protectionManager = plugin.getProtectionManager();
Player player = event.getPlayer();
Location location = event.getBlock().getLocation();

if (protectionManager.canInteract(player, location, InteractionType.BREAK)) {
    // Player can break blocks here
} else {
    // Player cannot break blocks
    event.setCancelled(true);
}
```

### Available Interaction Types
- `InteractionType.BREAK` - Block breaking
- `InteractionType.PLACE` - Block placing
- `InteractionType.INTERACT` - Block/entity interaction
- `InteractionType.DAMAGE` - Entity damage
- `InteractionType.PVP` - Player vs Player combat

## Island Flags

### Get Flag Value
```java
Island island = islandManager.getIslandByOwner(playerUUID);
if (island != null) {
    boolean pvpEnabled = (boolean) island.getFlags().getOrDefault("pvp", false);
    boolean allowVisit = (boolean) island.getFlags().getOrDefault("allow_visit", true);
    boolean chestAccess = (boolean) island.getFlags().getOrDefault("chest_access", false);
    boolean buildAllowed = (boolean) island.getFlags().getOrDefault("build", false);
    int spawnProtected = (int) island.getFlags().getOrDefault("spawn_protected", 5);
}
```

### Set Flag Value
```java
Island island = islandManager.getIslandByOwner(playerUUID);
if (island != null) {
    island.getFlags().put("pvp", true);
    island.getFlags().put("allow_visit", false);
    
    // Save changes
    islandManager.saveIsland(island);
}
```

## Events

### Listen for Island Creation
```java
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();
    UUID playerUUID = player.getUniqueId();
    
    Island island = plugin.getIslandManager().getIslandByOwner(playerUUID);
    if (island == null) {
        // Player doesn't have an island yet
    }
}
```

## Database Access

### Save Player Data
```java
PlayerManager playerManager = plugin.getPlayerManager();
RaftPlayer raftPlayer = playerManager.getPlayer(playerUUID);

if (raftPlayer != null) {
    raftPlayer.setIslandId(island.getId());
    playerManager.savePlayer(raftPlayer).thenRun(() -> {
        getLogger().info("Player data saved!");
    });
}
```

### Save Island Data
```java
Island island = islandManager.getIslandByOwner(playerUUID);
if (island != null) {
    island.setLastActivity(System.currentTimeMillis());
    islandManager.saveIsland(island).thenRun(() -> {
        getLogger().info("Island data saved!");
    });
}
```

## Best Practices

1. **Always check for null**: Islands and players may not exist
2. **Use async operations**: Database operations return CompletableFuture
3. **Run Bukkit tasks on main thread**: UI updates must be on main thread
4. **Handle exceptions**: Always add error handling for async operations
5. **Check plugin state**: Verify kRaft is loaded before using API

## Example Plugin

```java
public class MyIslandPlugin extends JavaPlugin {
    
    private KRaftPlugin kRaft;
    
    @Override
    public void onEnable() {
        // Get kRaft instance
        kRaft = (KRaftPlugin) Bukkit.getPluginManager().getPlugin("kRaft");
        if (kRaft == null) {
            getLogger().severe("kRaft not found! Disabling...");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        
        // Register event listener
        getServer().getPluginManager().registerEvents(new MyListener(this), this);
    }
    
    public KRaftPlugin getKRaft() {
        return kRaft;
    }
}

class MyListener implements Listener {
    
    private final MyIslandPlugin plugin;
    
    public MyListener(MyIslandPlugin plugin) {
        this.plugin = plugin;
    }
    
    @EventHandler
    public void onBlockBreak(BlockBreakEvent event) {
        Player player = event.getPlayer();
        Location location = event.getBlock().getLocation();
        
        Island island = plugin.getKRaft().getIslandManager().getIslandByLocation(location);
        
        if (island != null) {
            // Block is on an island
            if (island.isOwner(player.getUniqueId())) {
                player.sendMessage("Breaking blocks on your island!");
            }
        }
    }
}
```
