# BlueBeard Infrastructure Documentation

Welcome to the BlueBeard Infrastructure documentation. Each library has its own section with usage guides, API references, and implementation examples.

## Libraries

### [Core](Core-Home)
Foundation library: configuration management, IManager lifecycle, command framework, and utility helpers.
- [Configuration](Core-Configuration) -- XML config system with auto-migration
- [Commands](Core-Commands) -- Command tree framework with routing and permissions
- [Helpers](Core-Helpers) -- ThreadHelper, MessageHelper, SurfaceHelper, BarricadeHelper
- [Examples](Core-Examples) -- Complete plugin example

### [Cooldowns](Cooldowns-Home)
Centralised cooldown / timer tracking. In-memory by default with an optional MySQL-backed variant for cooldowns that must survive server restarts.
- [Getting Started](Cooldowns-Getting-Started) -- Setup and TryUse patterns
- [Cooldown Manager](Cooldowns-Cooldown-Manager) -- Full API reference and key conventions
- [Persistence](Cooldowns-Persistence) -- Enabling PersistentCooldownManager with BlueBeard.Database
- [Examples](Cooldowns-Examples) -- Dash, ability slots, per-shop restock, global lockout

### [Database](Database-Home)
Lightweight MySQL ORM with attribute-based entities and LINQ-to-SQL expressions.
- [Getting Started](Database-Getting-Started) -- Setup and initialization
- [Entities](Database-Entities) -- Defining entities with attributes
- [Queries](Database-Queries) -- CRUD operations and expression support
- [Examples](Database-Examples) -- Complete plugin with database operations

### [Effects](Effects-Home)
Managed effect emitter system with spatial patterns and audience targeting.
- [Getting Started](Effects-Getting-Started) -- Setup and emitter lifecycle
- [Patterns](Effects-Patterns) -- SinglePoint, Circle, Square, Scatter, custom
- [Audiences](Effects-Audiences) -- AllPlayers, SinglePlayer, PlayerGroup, custom
- [Examples](Effects-Examples) -- One-shot, repeating, filtered, and custom effects

### [Events](Events-Home)
Typed event bus with [Flags] enum masking. Publish and subscribe to domain events across a plugin without tight coupling between producers and consumers.
- [Getting Started](Events-Getting-Started) -- Setup and publish/subscribe basics
- [Event Bus](Events-Event-Bus) -- EventBus&lt;T&gt; and EventBusManager API reference
- [Contexts](Events-Contexts) -- EventContext&lt;T&gt;, the Cancelled flag, payload conventions
- [Examples](Events-Examples) -- Faction events, zone events, cancellation patterns

### [Holograms](Holograms-Home)
Proximity-based 3D hologram system with pooled UI overlays.
- [Getting Started](Holograms-Getting-Started) -- Setup and core concepts
- [Pools and Allocation](Holograms-Pools-and-Allocation) -- Global vs per-player modes
- [Dynamic Updates](Holograms-Dynamic-Updates) -- Runtime updates and events
- [Examples](Holograms-Examples) -- Shop holograms, instanced displays, filtering

### [Items](Items-Home)
Item state encoding and per-asset behaviour registry. Low-level byte-array helpers plus a high-level handler interface for equip / dequip / use / drop / pickup hooks.
- [Getting Started](Items-Getting-Started) -- Installation and when to use which subsystem
- [State Encoding](Items-State-Encoding) -- ItemStateEncoder API and the safety validator
- [Behaviour Registry](Items-Behaviour-Registry) -- ItemBehaviourManager, IItemBehaviour, ItemBehaviourBase
- [Examples](Items-Examples) -- Storage crate, locked medkit, ownership-veto pickups

### [MiniGames](MiniGames-Home)
Framework for timed, interactive mini-games layered over Unturned's effect system. Handles the full lifecycle (start → tick → input → end) so implementations only define the game logic.
- [Getting Started](MiniGames-Getting-Started) -- Setup, writing a handler
- [Definitions and Handlers](MiniGames-Definitions-and-Handlers) -- MiniGameDefinition, IMiniGameHandler reference
- [Lifecycle](MiniGames-Lifecycle) -- State transitions, UI precedence, completion ordering
- [Examples](MiniGames-Examples) -- Hotwire, reaction test, colour-match

### [SnapLogic](SnapLogic-Home)
Snap-point system for attaching barricades to defined positions on host barricades.
- [Getting Started](SnapLogic-Getting-Started) -- Setup and core concepts
- [Snap Points](SnapLogic-Snap-Points) -- Defining attachment points and asset filtering
- [Configuration](SnapLogic-Configuration) -- SnapLogicConfig options
- [Events](SnapLogic-Events) -- Snap lifecycle hooks
- [Examples](SnapLogic-Examples) -- Weapon racks, shelves, targeted snapping

### [UI](UI-Home)
Full-screen UI framework with generic-type-resolved screens and dialogs, plus a push-update system for external state changes.
- [Getting Started](UI-Getting-Started) -- Setup and architecture
- [Interfaces](UI-Interfaces) -- IUI, IUIScreen, IUIDialog, UIBuilder reference
- [Player State](UI-Player-State) -- UIContext and UIPlayerComponent
- [Event Routing](UI-Event-Routing) -- Button, text input, and push-update dispatch
- [Examples](UI-Examples) -- Multi-screen UI with pagination, dialogs, and push updates

### [Zones](Zones-Home)
Advanced zone management with triggers, persistent storage, flags, and administration.
- [Installation](Zones-Installation) -- Setup as plugin or library
- [Getting Started](Zones-Getting-Started) -- Creating your first zone
- [Commands](Zones-Commands) -- Full command reference
- [Flags](Zones-Flags) -- All 26 enforcement flags
- [Block Lists](Zones-Block-Lists) -- Item/build restrictions
- [Permissions](Zones-Permissions) -- Permission overrides
- [Configuration](Zones-Configuration) -- Plugin config options
- [Developer Quick Start](Zones-Developer-Quick-Start) -- Using Zones as a library
- [Zone Definitions](Zones-Zone-Definitions) -- ZoneDefinition properties
- [Shapes](Zones-Shapes) -- Radius and polygon shapes
- [Events](Zones-Events) -- Player enter/exit events
- [Player Tracking](Zones-Player-Tracking) -- Querying player-zone state
- [Storage](Zones-Storage) -- JSON and MySQL backends
- [Flag System Internals](Zones-Flag-System-Internals) -- Handler architecture
