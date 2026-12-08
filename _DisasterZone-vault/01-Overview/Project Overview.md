---
tags: [overview]
updated: 2026-12-08
---

# Project Overview

> [!summary] In 30 seconds
> **The <Casual Disaster> guild addon on TBC Anniversary, from 1.5.5 on; base release 1.6.0, then signed in-game updates.**
> - Plus `launcher/`: Rust launcher, Discord bot server.

```mermaid
flowchart LR
    U["upstream trunk"] --> B["1.5.5 (seq 13)"]
    B --> D["dev"]
    U --> UP["upstream-1.6.0 (57 commits)"]
    U --> F["Forever fork (1.6.0 trunk)"]
    F -. "fixes, one by one" .-> D
    D --> R["1.6.0"]
    R --> P["signed in-game updates"]
```

## Releases

- **1.6.0** (`release-1.6.0`, 2026-11-16, build `287919341db5591b`): Forever fixes, new update key, Discord bot key.
- **Launcher 0.6.0** (`launcher-v0.6.0`): Discord sync only, over 0.5.0, self-updating.
- Fixes: `dev/tools/release.py patch`, then `/dz publish` from a release build.

> [!info]- Detail
> - Scope: loot council, reserves, raid plans, sign-ups, attendance, BiS, roles, polls, recruitment, strategies, boss mods, Atlas, games (Rooms, Bingo, Azeromon, Hold the Line, Chess, Illidan, Trainer).
> - `dev` cut at `3ccb5a72` ("1.5.5: version and changelog date"), the build commit (`channels/stable.json` on `main`). Author's unreleased 1.6.0 notes: `upstream-1.6.0`.
> - [Atredies/DisasterZoneForever](https://github.com/Atredies/DisasterZoneForever) forked at `e21d5a9c`: check changes against 1.5.5 ([[port-forever-features]]). Forever-only code stays out (`ns.Compat.isForever`, level-60 cap, Forever raids, "First Last" names).
> - Old copies trust only the author's keys: first release was a full download, SavedVariables kept.
