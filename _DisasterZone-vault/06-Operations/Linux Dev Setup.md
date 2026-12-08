---
tags: [operations]
updated: 2026-12-08
---

# Linux Dev Setup

> [!summary] In 30 seconds
> **Linux test setup, no source edits. Verified 2026-11-16 (Arch Linux, Python 3.14, `dev`, 1.5.5); same as Forever.**
> - Any failure is a regression. Full runs via `run_capped.sh`.

```bash
git checkout dev && cd dev
python3 -m venv luaenv
luaenv/bin/pip install -r requirements.txt
luaenv/bin/pip install numpy==2.5.3 pillow==12.3.0 shapely==2.1.2   # some suites need these
mkdir -p luaenv/Scripts && ln -s ../bin/python luaenv/Scripts/python.exe   # run_all hard-codes this path
export DISASTERZONE_ADDON_DIR=$PWD/../addon/DisasterZone           # default is C:\World of Warcraft\...
export DZ_SLOT_DIR=$PWD/.slots
luaenv/bin/python tools/test_harness_selftest.py                 # 13/13
luaenv/bin/python tools/check.py -q
tools/run_capped.sh --wait                                      # the full run, ~7 min (below)
```

- Never `DZ_NATIVE_CACHE` under `/tmp` (GBs per run).

> [!warning]- Memory: keep forking on
> - Unforked (`DZ_FORK=0`, `patch/` only), one process per suite: `strategy/test_strategy_live` ~5 GB, `votes/test_votes` ~3 GB. `scale/test_raid_night` ~5 GB per shard forked, 4 shards.
> - 32 GB, `-j 12`, unforked: systemd-oomd kills the terminal. Cap: `systemd-run --user --unit=dz-tests --collect -p MemoryMax=16G -p MemorySwapMax=1G <script>`.

## The full run: `dev/tools/run_capped.sh`

**One capped systemd unit (`dz-tests`, 16 GB): only the tests die.**

```mermaid
flowchart LR
    C["tools/check.py -q"] --> M["all but patch/ and scale/, forked, -j 8"]
    M --> P["patch/, DZ_FORK=0, -j 4"]
    P --> S["scale/, -j 2"]
```

> [!info]- Logs and `run_all.py` arguments
> - `tools/check.py`, `-j 8`, `scale/` at `-j 2` as drawn. Logs: `tf_e/run_check.log`, `tf_e/run_main.log`, `run_patch.log`, `run_scale.log`. Watch: `systemctl --user status dz-tests`.
> - First argument = output folder, rest = filters (`run_all.py patch/ --all` -> `tf_e/patch/`; `run_all.py myrun tests/patch/ --all`). No `--help`: any argument starts a run.

## Baseline on 1.5.5

**2026-11-16: 0 failed.**

| Run | Result |
|---|---|
| Forking on, all but `patch/` | 270 suites, 0 failed |
| `DZ_FORK=0 --all` | 291 suites, 0 failed |
| `tools/check.py -q` | 0 syntax, 39 style ("uniformity") errors from upstream |

> [!info]- Before the Linux fixes (same day): 5 failed
> Upstream bugs: Segoe UI via Windows path (`events/test_edge_tab`, `test_kinds_ui_qa`), two time-of-day Azeromon suites, `sync/test_mixed_versions` needing tag `release-1.4.0`.

## Run the dev build in the game

`dev/install_tbc.sh --all` copies into the TBC Anniversary client (script default `~/Games/battlenet` Wine; `WOW_DIR` overrides). TOC change: restart; else `/reload`.

## Not in git

- `dev/luaenv/` and `dev/.slots/` (recreate above)
