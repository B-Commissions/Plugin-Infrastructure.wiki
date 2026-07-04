# BlueBeard Infrastructure Documentation

Welcome to the BlueBeard Infrastructure documentation. Each library has its own section with usage guides, API references, and implementation examples.

## What's new

All changes are additive — existing plugins keep compiling and running without modification.

- **Full-fledged ORM column model**: `[Required]` / `[Column(Nullable = ...)]`, `[DefaultValue]`, `[Unique]`, `[Index]` (incl. composites), `[MaxLength]`; schema sync diffs type, nullability, and default independently (no more phantom `MODIFY COLUMN` on every restart). See [Database: Entities](Database-Entities).
- **Entity lifecycle hooks**: `[BeforeInsert]`/`[AfterUpdate]`/etc. methods on entities, including column-targeted hooks with typed parameters. See [Database: Lifecycle Hooks](Database-Lifecycle-Hooks).
- **Transactions, batch ops, composable queries**: `BeginTransactionAsync`, `InsertRangeAsync`/`UpdateRangeAsync`, `Query().Where().OrderBy().Take()`, `CountAsync`/`AnyAsync`, `LIKE`/`IN` expression translation, deadlock retry, versioned `IMigration` steps. See [Database: Queries](Database-Queries) and [Migrations](Database-Migrations).
- **Obfuscation-durable relationships**: parameterless `[HasMany]`/`[BelongsTo]` and `[ForeignKey(typeof(T))]` resolve via type tokens instead of property-name strings. See [Database: Relationships](Database-Relationships).
- **Config validation**: `[Range]`, `[NotEmpty]`, `[RegexMatch]`, `[OneOf]`, `[ValidateNested]` with clamp/reset auto-correction — works on `IRocketPluginConfiguration`, `IConfig`, or any class. See [Core: Configuration](Core-Configuration).
- **Zones correctness**: height bounds enforced continuously and by every flag; concave polygon zones follow the true shape; `ZoneDestroyed` event; robust `noEnter` pushback; `noItemEquip` covers equip-after-entry. See [Zones: Player Tracking](Zones-Player-Tracking).
- **Host services**: `BlueBeardHost.PermissionsAsync` (natively async under OpenMod) and `BlueBeardHost.Translations` (Rocket Translations / OpenMod IStringLocalizer). The OpenMod dispatcher is now genuinely thread-safe. See [Mod-Host Adapters](Mods-Abstractions).
- **UI helpers**: `UIElements` typed element writes and `UIPagination<T>` paged lists. See [UI: Player State](UI-Player-State).
- **Event bus ergonomics**: disposable subscriptions, handler priorities, `PublishCancelable`, thread safety. See [Events: Event Bus](Events-Event-Bus).
- **Tagged item-state blocks**: versioned magic-header convention on `StateWriter`/`StateReader` for evolvable custom state. See [Items: State Encoding](Items-State-Encoding).
- **Removed**: the MiniGames library has been retired and is no longer published.

Previous release highlights:

- **Dual mod-host support**: BlueBeard libraries can run under either RocketMod or OpenMod via thin adapter assemblies. See [Mod-Host Adapters](Mods-Home).
- **Behaviour managers for six entity types**: items, barricades, structures, vehicles, zombies, animals — same registry shape for all. See [Items: Behaviour Registry](Items-Behaviour-Registry).
- **Cursor state writer**: `StateWriter` / `StateReader` track byte position automatically; the existing `ItemStateEncoder` static API stays available for explicit-offset use cases. See [Items: State Encoding](Items-State-Encoding).

## Cross-cutting

### [Mod-Host Adapters](Mods-Home)
Run BlueBeard libraries under RocketMod **or** OpenMod. `BlueBeard.Core/Abstractions` defines framework-agnostic contracts (`ILogger`, `IChat`, `IPermissions`, `ITaskDispatcher`, `IPlayerEvents`, `IPlayer`), and a host-specific adapter project installs the implementations.
- [Getting Started](Mods-Getting-Started) — Pick an adapter, install it
- [Abstractions](Mods-Abstractions) — The interfaces in `BlueBeard.Core/Abstractions`
- [RocketMod Adapter](Mods-RocketMod-Adapter) — `BlueBeard.RocketMod` setup
- [OpenMod Adapter](Mods-OpenMod-Adapter) — `BlueBeard.OpenMod` setup

## Libraries

### [Core](Core-Home)
Foundation library: configuration management, `IManager` lifecycle, command framework, and utility helpers. Also hosts the `Abstractions` namespace consumed by the mod-host adapters.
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
- [Queries](Database-Queries) -- CRUD operations, composable queries, transactions, batch ops
- [Lifecycle Hooks](Database-Lifecycle-Hooks) -- Before/After Insert/Update/Delete entity callbacks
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

### [Items & Behaviours](Items-Home)
State encoding and per-asset behaviour registries for **items, barricades, structures, vehicles, zombies, and animals**. Cursor-style state writer plus the original offset-based encoder; one consistent registry shape for all six entity types.
- [Getting Started](Items-Getting-Started) -- Installation and when to use which subsystem
- [State Encoding](Items-State-Encoding) -- `StateWriter` / `StateReader` cursor + `ItemStateEncoder` static + safety validator
- [Behaviour Registry](Items-Behaviour-Registry) -- All six managers, what's auto-dispatched vs manual
- [Examples](Items-Examples) -- Storage crate, locked medkit, ownership-veto pickups, VIP vehicle, salvage protection, tanky animal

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
