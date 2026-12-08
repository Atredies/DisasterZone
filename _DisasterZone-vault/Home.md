---
tags: [meta]
updated: 2026-12-08
---

# DisasterZone

> The <Casual Disaster> guild addon for **WoW TBC Anniversary** (Interface 20506), continued from release 1.5.5.
> Written by [tsumilo](https://github.com/tsumilo) ([DisasterZone-dev](https://github.com/tsumilo/DisasterZone-dev),
> [DisasterZone-releases](https://github.com/tsumilo/DisasterZone-releases)). These notes cover the addon, its dev
> tooling and its tests.

## Branches

| Branch | Holds |
|---|---|
| `main` | the member download page and the launcher workflow, plus the 1.5.5 release tree (signed file lists in `channels/`, files in `objects/`): **frozen at 1.5.5, not served by the launcher**, kept as a record. Releases from 1.6.0 are on GitHub Releases, later fixes are signed in-game updates |
| `dev` | the source: addon, specs, the WoW-mock test harness, release tools, launcher source. Work lands here |
| `upstream-1.6.0` | the original author's unreleased work past 1.5.5, kept for reference |

## Overview

- [[Project Overview]]: what the addon does and where this repo starts from

## Roadmap

- Board: [[Work.base|Work]] (cards in `04-Roadmap/Tasks/`)

## Operations

- [[Linux Dev Setup]]: one-time setup of the Python/Lua test environment, and the test baseline
- Upstream's own docs stay in `dev/docs/` (SPEC.md + addenda, HOTPATCH.md, GAME_PACKS.md, research/api.md) and the
  root `README.md` (layout, everyday commands, making a change, releasing)

## Log

- [[Changelog]] · [[Decision Log]]
