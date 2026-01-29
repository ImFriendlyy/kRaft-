# Документация API kRaft

## Обзор

kRaft предоставляет комплексное API для разработчиков для интеграции с системой островов. API включает интерфейсы, события и утилиты для программного управления островами.

## Начало работы

### Зависимость Maven/Gradle

Добавьте kRaft как зависимость в ваш проект:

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

### Получение API

Есть два способа доступа к API kRaft:

**Метод 1: Service Provider (Рекомендуется)**
```java
import com.imfriendly.kraft.api.RaftAPI;
import org.bukkit.Bukkit;

RaftAPI api = Bukkit.getServicesManager().getRegistration(RaftAPI.class).getProvider();
```

**Метод 2: Экземпляр плагина**
```java
import com.imfriendly.kraft.KRaftPlugin;

KRaftPlugin plugin = (KRaftPlugin) Bukkit.getPluginManager().getPlugin("kRaft");
RaftAPI api = plugin.getAPI();
```

## Интерфейсы API

### Интерфейс RaftAPI

Основной интерфейс API для взаимодействия с системой островов.

```java
public interface RaftAPI {
    /**
     * Получить остров по UUID игрока
     */
    Optional<IslandAPI> getIsland(UUID player);
    
    /**
     * Создать остров для игрока
     */
    CompletableFuture<IslandAPI> createIsland(UUID player);
    
    /**
     * Удалить остров игрока
     */
    CompletableFuture<Boolean> deleteIsland(UUID player);
    
    /**
     * Получить остров в определённой локации
     */
    Optional<IslandAPI> getIslandAt(Location location);
    
    /**
     * Получить мир плотов
     */
    World getRaftWorld();
}
```

### Интерфейс IslandAPI

Интерфейс для доступа к данным острова и методам.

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

## Примеры использования API

### Проверка наличия острова у игрока

```java
RaftAPI api = getAPI();
UUID playerUUID = player.getUniqueId();

Optional<IslandAPI> island = api.getIsland(playerUUID);
if (island.isPresent()) {
    player.sendMessage("У вас есть остров!");
} else {
    player.sendMessage("У вас ещё нет острова.");
}
```

### Создание острова

```java
RaftAPI api = getAPI();

api.createIsland(player.getUniqueId()).thenAccept(island -> {
    // Остров успешно создан
    Bukkit.getScheduler().runTask(plugin, () -> {
        player.sendMessage("Ваш остров был создан!");
        Location spawn = island.getSpawnLocation();
        player.teleport(spawn);
    });
}).exceptionally(ex -> {
    // Обработка ошибки
    plugin.getLogger().severe("Не удалось создать остров: " + ex.getMessage());
    return null;
});
```

### Получение острова в локации

```java
RaftAPI api = getAPI();
Location location = player.getLocation();

Optional<IslandAPI> island = api.getIslandAt(location);
if (island.isPresent()) {
    UUID owner = island.get().getOwner();
    player.sendMessage("Этот остров принадлежит " + Bukkit.getOfflinePlayer(owner).getName());
}
```

### Проверка прав игрока

```java
Optional<IslandAPI> island = api.getIsland(playerUUID);
if (island.isPresent()) {
    IslandAPI islandAPI = island.get();
    
    if (islandAPI.canBuild(playerUUID)) {
        player.sendMessage("Вы можете строить здесь!");
    }
    
    IslandRole role = islandAPI.getRole(playerUUID);
    switch (role) {
        case OWNER -> player.sendMessage("Вы владелец!");
        case CO_OWNER -> player.sendMessage("Вы совладелец!");
        case MEMBER -> player.sendMessage("Вы участник!");
        case VISITOR -> player.sendMessage("Вы посетитель!");
        default -> player.sendMessage("У вас нет доступа к этому острову.");
    }
}
```

### Управление флагами острова

```java
Optional<IslandAPI> island = api.getIsland(playerUUID);
if (island.isPresent()) {
    IslandAPI islandAPI = island.get();
    
    // Получить значение флага
    boolean pvpEnabled = (boolean) islandAPI.getFlagValue("pvp");
    
    // Установить значение флага
    islandAPI.setFlag("pvp", true);
    islandAPI.setFlag("allow_visit", false);
    
    // Проверить существование флага
    if (islandAPI.hasFlag("spawn_protected")) {
        int radius = (int) islandAPI.getFlagValue("spawn_protected");
    }
}
```

## Система событий

kRaft генерирует кастомные события, которые другие плагины могут прослушивать. Все события отменяемые и расширяют класс Event из Bukkit.

### Доступные события

1. **IslandCreateEvent** - Вызывается при создании острова
2. **IslandDeleteEvent** - Вызывается при удалении острова
3. **IslandTeleportEvent** - Вызывается при телепортации игрока на остров
4. **IslandInviteEvent** - Вызывается при приглашении игрока на остров
5. **IslandJoinEvent** - Вызывается при присоединении игрока к острову
6. **IslandLeaveEvent** - Вызывается при выходе игрока с острова
7. **IslandRoleChangeEvent** - Вызывается при изменении роли игрока
8. **IslandFlagChangeEvent** - Вызывается при изменении флага острова

### Примеры использования событий

#### Прослушивание создания острова

```java
import com.imfriendly.kraft.api.events.IslandCreateEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MyListener implements Listener {
    
    @EventHandler
    public void onIslandCreate(IslandCreateEvent event) {
        Player player = event.getPlayer();
        Island island = event.getIsland();
        
        player.sendMessage("§aДобро пожаловать на ваш новый остров!");
        
        // Отменить создание острова при необходимости
        if (someCondition) {
            event.setCancelled(true);
        }
    }
}
```

#### Прослушивание телепортации на остров

```java
@EventHandler
public void onIslandTeleport(IslandTeleportEvent event) {
    Player player = event.getPlayer();
    Island island = event.getIsland();
    Location destination = event.getDestination();
    
    // Изменить место назначения
    destination.add(0, 5, 0);
    event.setDestination(destination);
    
    // Отменить телепортацию
    if (someCondition) {
        event.setCancelled(true);
        player.sendMessage("§cТелепортация отменена!");
    }
}
```

#### Прослушивание изменения ролей

```java
@EventHandler
public void onRoleChange(IslandRoleChangeEvent event) {
    Player player = event.getPlayer();
    IslandRole oldRole = event.getOldRole();
    IslandRole newRole = event.getNewRole();
    
    player.sendMessage("§aВаша роль изменилась с " + oldRole + " на " + newRole);
}
```

#### Прослушивание изменения флагов

```java
@EventHandler
public void onFlagChange(IslandFlagChangeEvent event) {
    Island island = event.getIsland();
    String flag = event.getFlag();
    Object oldValue = event.getOldValue();
    Object newValue = event.getNewValue();
    
    // Логировать изменения флагов
    plugin.getLogger().info("Флаг " + flag + " изменён с " + oldValue + " на " + newValue);
    
    // Изменить новое значение
    if (flag.equals("pvp") && (boolean) newValue) {
        event.setNewValue(false); // Принудительно отключить PvP
    }
}
```

#### Прослушивание приглашений

```java
@EventHandler
public void onIslandInvite(IslandInviteEvent event) {
    Player inviter = event.getInviter();
    Player invited = event.getInvited();
    Island island = event.getIsland();
    
    // Проверить, можно ли пригласить игрока
    if (invited.hasPermission("some.permission")) {
        event.setCancelled(true);
        inviter.sendMessage("§cВы не можете пригласить этого игрока!");
    }
}
```

## Старое API (Поддержка совместимости)

Следующий API всё ещё доступен через экземпляр плагина для обратной совместимости.

### Получение экземпляра плагина

```java
KRaftPlugin plugin = (KRaftPlugin) Bukkit.getPluginManager().getPlugin("kRaft");
if (plugin == null || !plugin.isEnabled()) {
    getLogger().warning("Плагин kRaft не найден!");
    return;
}
```

### API Island Manager

#### Получить остров по владельцу

```java
IslandManager islandManager = plugin.getIslandManager();
UUID playerUUID = player.getUniqueId();
Island island = islandManager.getIslandByOwner(playerUUID);

if (island != null) {
    // У игрока есть остров
}
```

#### Получить остров по локации

```java
Location location = player.getLocation();
Island island = islandManager.getIslandByLocation(location);

if (island != null) {
    // Локация находится в пределах острова
    UUID owner = island.getOwners().iterator().next();
}
```

#### Создать остров для игрока

```java
UUID playerUUID = player.getUniqueId();
String playerName = player.getName();

islandManager.createIsland(playerUUID, playerName).thenAccept(island -> {
    // Остров успешно создан
    Bukkit.getScheduler().runTask(plugin, () -> {
        player.sendMessage("Ваш остров был создан!");
    });
}).exceptionally(ex -> {
    getLogger().severe("Не удалось создать остров: " + ex.getMessage());
    return null;
});
```

#### Проверить членство на острове

```java
Island island = islandManager.getIslandByLocation(location);
if (island != null) {
    UUID playerUUID = player.getUniqueId();
    
    if (island.isOwner(playerUUID)) {
        // Игрок владелец или совладелец
    } else if (island.isMember(playerUUID)) {
        // Игрок участник
    } else {
        // Игрок посетитель
    }
}
```

## API Player Manager

### Получить или создать данные игрока

```java
PlayerManager playerManager = plugin.getPlayerManager();
UUID playerUUID = player.getUniqueId();
String playerName = player.getName();

RaftPlayer raftPlayer = playerManager.getOrCreatePlayer(playerUUID, playerName);
```

### Управление приглашениями

```java
// Добавить приглашение
UUID inviterUUID = inviter.getUniqueId();
UUID inviteeUUID = invitee.getUniqueId();
playerManager.addInvitation(inviteeUUID, inviterUUID);

// Проверить приглашение
if (playerManager.hasInvitation(inviteeUUID, inviterUUID)) {
    // Приглашение существует
}

// Удалить приглашение
playerManager.removeInvitation(inviteeUUID, inviterUUID);
```

## API Protection Manager

### Проверка прав

```java
ProtectionManager protectionManager = plugin.getProtectionManager();
Player player = event.getPlayer();
Location location = event.getBlock().getLocation();

if (protectionManager.canInteract(player, location, InteractionType.BREAK)) {
    // Игрок может ломать блоки здесь
} else {
    // Игрок не может ломать блоки
    event.setCancelled(true);
}
```

### Доступные типы взаимодействия

- `InteractionType.BREAK` - Разрушение блоков
- `InteractionType.PLACE` - Размещение блоков
- `InteractionType.INTERACT` - Взаимодействие с блоками/сущностями
- `InteractionType.DAMAGE` - Урон сущностям
- `InteractionType.PVP` - Бой между игроками

## Флаги острова

### Получить значение флага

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

### Установить значение флага

```java
Island island = islandManager.getIslandByOwner(playerUUID);
if (island != null) {
    island.getFlags().put("pvp", true);
    island.getFlags().put("allow_visit", false);
    
    // Сохранить изменения
    islandManager.saveIsland(island);
}
```

## События

### Прослушивание создания острова

```java
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();
    UUID playerUUID = player.getUniqueId();
    
    Island island = plugin.getIslandManager().getIslandByOwner(playerUUID);
    if (island == null) {
        // У игрока ещё нет острова
    }
}
```

## Доступ к базе данных

### Сохранить данные игрока

```java
PlayerManager playerManager = plugin.getPlayerManager();
RaftPlayer raftPlayer = playerManager.getPlayer(playerUUID);

if (raftPlayer != null) {
    raftPlayer.setIslandId(island.getId());
    playerManager.savePlayer(raftPlayer).thenRun(() -> {
        getLogger().info("Данные игрока сохранены!");
    });
}
```

### Сохранить данные острова

```java
Island island = islandManager.getIslandByOwner(playerUUID);
if (island != null) {
    island.setLastActivity(System.currentTimeMillis());
    islandManager.saveIsland(island).thenRun(() -> {
        getLogger().info("Данные острова сохранены!");
    });
}
```

## Лучшие практики

1. **Всегда проверяйте на null**: Острова и игроки могут не существовать
2. **Используйте асинхронные операции**: Операции с базой данных возвращают CompletableFuture
3. **Запускайте задачи Bukkit в главном потоке**: Обновления UI должны быть в главном потоке
4. **Обрабатывайте исключения**: Всегда добавляйте обработку ошибок для асинхронных операций
5. **Проверяйте состояние плагина**: Убедитесь, что kRaft загружен перед использованием API

## Пример плагина

```java
public class MyIslandPlugin extends JavaPlugin {
    
    private KRaftPlugin kRaft;
    
    @Override
    public void onEnable() {
        // Получить экземпляр kRaft
        kRaft = (KRaftPlugin) Bukkit.getPluginManager().getPlugin("kRaft");
        if (kRaft == null) {
            getLogger().severe("kRaft не найден! Отключение...");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        
        // Зарегистрировать обработчик событий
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
            // Блок находится на острове
            if (island.isOwner(player.getUniqueId())) {
                player.sendMessage("Разрушение блоков на вашем острове!");
            }
        }
    }
}
```

## Дополнительные ресурсы

- **Исходный код**: [GitHub](https://github.com/ImFriendlyy/kRaft)
- **Документация**: [Wiki](https://github.com/ImFriendlyy/kRaft/wiki)
- **Проблемы**: [GitHub Issues](https://github.com/ImFriendlyy/kRaft/issues)
- **Discord**: Скоро!

---

Для получения дополнительной помощи или вопросов посетите наш репозиторий на GitHub или откройте issue.
