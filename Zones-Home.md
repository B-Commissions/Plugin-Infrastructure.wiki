# BlueBeard.Zones Wiki

BlueBeard.Zones is an advanced zone management system for Unturned servers running RocketMod. It provides spatial zones with trigger-based player detection, persistent storage, a flag system for enforcing rules (no-build, no-damage, PvP protection, etc.), block lists, and a full command tree for in-game administration.

It works both as a **standalone plugin** and as a **library** for other plugins to build on.

---

## User Guide

- [Installation](Zones-Installation)
- [Getting Started](Zones-Getting-Started)
- [Commands](Zones-Commands)
- [Flags](Zones-Flags)
- [Block Lists](Zones-Block-Lists)
- [Permissions](Zones-Permissions)
- [Configuration](Zones-Configuration)

## Developer Guide

- [Developer Quick Start](Zones-Developer-Quick-Start)
- [Zone Definitions](Zones-Zone-Definitions)
- [Shapes](Zones-Shapes)
- [Events](Zones-Events)
- [Player Tracking](Zones-Player-Tracking)
- [Storage](Zones-Storage)
- [Flag System Internals](Zones-Flag-System-Internals)

---

## Features

- **Radius and polygon zones** with Unity trigger colliders
- **Persistent storage** via JSON files or MySQL
- **26 flags** covering damage, access, building, items, environment, notifications, effects, and group management
- **Block lists** for fine-grained item/build restrictions
- **Height bounds** for vertical zone limits
- **Zone priority** for resolving overlapping zones
- **Permission overrides** per-flag and per-zone
- **Interactive polygon builder** for creating complex zone shapes in-game
- **Console and in-game commands** for full administration
- **Vehicle support** with automatic passenger detection
- **Library API** for other plugins to create and manage zones programmatically
