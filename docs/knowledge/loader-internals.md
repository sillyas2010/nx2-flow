# nx2-flow loader internals that matter for debugging

Source: `loader/runtime/` (this repo). Written down 2026-11-26/12-05 while
diagnosing the save-load memory issue; the memory provisioning fix of
2026-11-26 is in `main.c`.

## Start-up memory sequence (Switch 2, `main.c`)

1. The menu starts `nx2-game.nro` with a heap override — nearly all of the
   console's ~9 GB, at address `addr`.
2. `__libnx_initheap`: the initial host part is reserved and the rest is
   given back to the kernel (`heap_given`). For the loader build (after the
   2026-11-26 fix): `host = 64 MB base + room (384 MB default)`; the module
   term is skipped because module images are unpacked into the room, not
   malloc'd (the standalone-game build still counts them).
3. The room is carved from the **top** of the host part: `nx2_big_at =
   addr + host − room`. malloc's arena is everything below it — and that
   arena can never be given back later, because the trim can only cut the
   kernel heap above the room.
4. `nx2_game_open` reads the NUP (parts from the game folder), unpacks the
   game's modules **into the room** (`module_load` → `nx2_big_alloc`), builds
   the file table (13.4 MB), reads the heap table (`heaps_read`), applies
   `game.cfg` (`memory=`, `save=`, `room=`).
5. The trim: `nx2_game_room_end()` = last big-allocator piece + cache room
   (4 MB when the game has no packed files; `unpacked_room` 192 MB + largest
   + 16 MB otherwise). `svcSetHeapSize(reach)` — everything above the reach
   joins `heap_given`. Log: "N MB of the room … are not needed for this game".
6. `nx2_heap_live(heap_at, heap_host, most)`: the game is told of `most` MB
   (`game.cfg memory=`, else the heap-table rule 8992 for games with an
   apart stretch, else 400 MB; a `<game folder>/told` file overrides both,
   values ≥ 512, **no upper cap**).

Key consequence: the malloc arena below the room is locked in at boot — the
trim cannot reclaim it. This was the 2026-11-26 fix (see
[memory-model.md](memory-model.md)).

## Kernel shims (`svc.c`)

- **SetHeapSize**: refused with `0x10801` if `size > heap_max` (heap_max =
  what the game is told); else `svcSetHeapSize(&at, live_host + size)` — the
  kernel heap spans the host's part plus the game's ask. The reservation is
  counted eagerly: free memory for maps drops by the full ask at once.
- **MapPhysicalMemory / UnmapPhysicalMemory**: passed straight through to
  the real kernel. Logged for the first 8 calls and every power-of-two call
  number; **refusals are logged** for the first 16 and then powers of two.
  Each line carries the running total and `total − used` from the kernel —
  that is the stretch's live budget.
- GetInfo 6/7/21/22 are fabricated around `heap_max` so the SDK sees
  "total = told + 128 MB" and "used" figures consistent with it.

## The save shim (`rom.c`)

The SDK's `MountSaveData` (fs command 51) is answered with the card's file
system; every path the game then uses gets the save folder prefixed
(`in_folder`, paths up to 0x301 bytes, `..` refused). File-system commands
seen in logs: 0 CreateFile, 2 CreateDirectory, 7 GetEntryType, 8 OpenFile,
10 Commit. The first 24 are logged (`[save] command N, path`), then the cap
stops — later operations are only visible through the `[call]` lines of the
nn::fs API. Command 34 (cache storage size) is answered locally with 2 GB.
Files opened through the shim become "lent" objects (ids from 0x4E585300)
forwarded on the host session.

## Config surface

| key | where | effect |
| --- | --- | --- |
| `memory=<MB>` | `game.cfg` (2048-8992) | what the game is told; the menu's Advanced options writes it |
| `room=<MB>` | `game.cfg` / argv (128-2048) | the loader's initial room (before the trim) |
| `save=<name>` | `game.cfg` | use `sdmc:/nx2-flow/<tid>/saves/<name>/` instead of `save/` |
| `told` file | `<game folder>/told` | a number in MB; overrides everything, no upper cap |

## Logging (`log.txt` in the game folder; `log.prev.txt` the run before)

Tags: `[game]` startup facts (told figures, file counts, module layout),
`[load]` module mapping, `[save]` the shim, `[svc]` system calls (sampled),
`[call]` every intercepted SDK call (uncapped — the reliable trace),
`[nvn]` graphics driver calls (every call up to 128, then powers of two),
`[watch]` sampled thread positions, `[host]`/`[fault]` endings,
`[rom]` reads of the game's data storage. Addresses and handles differ
between runs; normalize before diffing two logs.

## Build and deploy

```
cd loader && python tools/build_loader.py        # ~35 s, full rebuild
```

Product: `loader/out/nx2-game.nro` → deploy to `sdmc:/switch/nx2-flow/nx2-game.nro`
(FTP; hash-verify after upload). The loader is generic — per-game figures
(`NX2_GAME_MB` etc.) are runtime variables read from the heap table and
game.cfg, not baked in. PC test: `python tools/test_parts.py`. The menu is a
separate nro (`menu/`, built with the devkitPro msys2).
