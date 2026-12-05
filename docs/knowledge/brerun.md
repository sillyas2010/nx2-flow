# nx2-brerun on this card

BreRun (github.com/byizmysh/nx2-brerun, GPL-2.0) is a launcher that runs NUP
backups of Switch 2 games (and Switch 1 NSZ/NSP/XCI). It is a sibling of
nx2-flow — it shares the archive reader and can scan nx2-flow's collection
(`sdmc:/nx2-flow/games/`), which is how the Ocarina of Time remake is run
here. Installed on this card as `/switch/nx2-brerun/nx2-brerun-v0.9.5.nro`
(v0.9.5 — its data layout differs from current main, which uses
`nup-<title-id>` folders beside the NRO; see below).

## Per-game data (v0.9.5, as observed)

```
/switch/nx2-brerun/contents/<TITLE-ID>/
  saves/direct/slot-1 … slot-9   ← save profiles; INSIDE each one the game's
                                   own tree: account.sav, option.sav,
                                   slot_00..NN/{caption.sav,progress.sav}
  backups/                       ← BreRun's save backups (safe parking place)
  mods/  downloads/  profiles/
  running                        ← stale marker, ignore
  log.txt / crash.txt            ← the runtime's logs, same tags as nx2-flow
```

`launch-errors.log` and `library-scan.log` sit beside the BreRun NRO in
`/switch/nx2-brerun/`.

## The strict saves/direct rule (the "folder too long" trap)

`iz_direct_slots_ready()` (src/game_layout.h) requires every entry of
`saves/direct/` to be a folder named **exactly** `slot-1` … `slot-9`. Any
other entry — e.g. a save parked there as `slot-1-original` — makes the
game's data-folder resolution fail, and boot dies with
*"The folder containing the NX2 BreRun NRO is too long."* That message is a
catch-all: nothing was too long; the readiness check failed. Keep spare
profiles in `backups/`.

The same file's `game_directory_score` picks the data folder among
candidates (both install roots — `/switch/nx2-brerun` and
`/iz2s/modules/nx2-brerun` — plus history roots): a folder holding a slot
with any regular file in it scores highest.

## Settings

Per game: **Loader room** (384-2048 MiB) and **ExeFS budget** (Auto keeps
96 MiB per initialized module with a combined budget of loader room minus
168 MiB; manual in 8 MiB steps). BreRun raises the loader room by itself
when a manual ExeFS budget needs it. Loader keys: `dlc=on/off`,
`nvnnative=on/off`; `split=` in menu.cfg.

Known limitation (seen with Mario Tennis Fever, 2026-12-05): titles built
with dynamic modules can't run — *"This title uses dynamic modules. This
build supports whole modules only."*

## Migrating saves into BreRun

Straight copy of the game's tree into a `slot-N` profile (see
[save-migration.md](save-migration.md)). The game writes the identical tree
under BreRun as under nx2-flow — a save made in one launcher is at home in
the other. Remember: cold-loading a save needs the stretch of memory from
[memory-model.md](memory-model.md); BreRun manages its own budgets, so if a
load spins there, tune Loader room/ExeFS in its UI rather than a game.cfg.
