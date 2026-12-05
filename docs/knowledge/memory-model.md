# Memory model of the Ocarina of Time remake (Switch 2)

How the game splits its memory, what the loaders must give it, and the two
measured limits that decide whether a save can load. Established 2026-11-26
through console experiments (see [case-history.md](case-history.md)); the
loader fix of the same date acts on it.

## The three pieces

1. **The game's heap** — asked once from the kernel with `SetHeapSize`.
2. **The "apart" stretch** — a 2802 MB piece of address space the game keeps
   out of its heap (`VirtualAddressMemory` in its own heap table) and fills
   with `MapPhysicalMemory` as it runs: world resources, streamed caches, the
   load-path preload.
3. **Everything else** — the loader's own memory, the game's mapped modules,
   system reservations (system resource 64 MB, remote graphics limit 192 MB
   on this host title).

`MapPhysicalMemory` goes straight to the real kernel (nx2-flow only counts
and logs), so the stretch's physical budget is:

```
stretch budget ≈ heap_given − SetHeapSize
heap_given     = everything the loader handed back to the kernel
SetHeapSize    = told − 2802        (measured exactly, both directions)
```

"told" = what the game is told the console has (`game.cfg memory=`, default
8992 MB). The game derives its heap as *told − 2802* — the same arithmetic on
a real console, where heap 6190 + stretch 2802 = the told 8992 exactly, which
is why the game is built to fill both fully and treat stretch refusals
during *gameplay* as tolerable.

## The heap table (HeapDef)

`System/HeapSize/Product.Nin_Ounce_NVN2.HeapDef.byml` (BYML v7, zstd). The
Hookshot PC port ships the same file unpacked under `romfs/System/HeapSize/`.
It declares 83 heaps; sizes are in **KB**; a heap with a `Parent` entry draws
from its parent, not from the game's heap. Heaps without a parent sum to
**6026 MB** (6170659 KB) — the hard floor for the game's heap. The largest:

| heap | MB | top-level? |
| --- | --- | --- |
| ゲームグラフィックス (game graphics) | 3189 | yes |
| TextureHeap | 2400 | no (→ ゲームグラフィックス) |
| Graphics | 841 | yes |
| aresDebug / ResourceDebug | 1366 / 1330 | no (debug chain) |
| Actor / ActorInstanceHeap | 407 / 325 | yes / no |
| GameTerrain | 297 | yes |
| DynamicTextureAllocatorMem | 305 | no (→ Graphics) |
| Bake / Foliage | 250 / 250 | yes / yes |
| Event | 226 | yes |
| Sound / Movie | 200 / 206 | yes / no (→ Event) |
| VirtualAddressMemory | 2802 | no (→ Reserved) |
| Reserved, ReservedInFramework | -1 sentinel | "rest of parent" |

Parsing notes for the BYML are in [byml-and-tools.md](byml-and-tools.md).

## The two measured limits (console, 2026-11-26)

**Boot floor** — the heap must clear the declared partitions plus what the
SDK takes beside them (thread stacks, runtime allocations):

| told | heap | result |
| --- | --- | --- |
| 8534 | 5732 | data abort **early**, in `nn::os::AllocateAddressRegion` — partitions can't be created |
| 8900 | 6098 | data abort **late**, during asset/shader boot |
| 8910 | 6108 | **boots** |

So the floor sits in (6098, 6108] and told must be ≥ ~8902.

**Stretch wall** — any cold save load needs ≥ ~2420 MB of the stretch:

- At told 8992 (stretch 2348) and told 8910 (stretch 2426) the load spun on
  refused `MapPhysicalMemory` calls at 2419.5/2421 MB respectively.
- It spins **before `progress.sav` is read** — the load-a-save path has a
  fixed preload (the intro movie plus ~1.6 GB of allocations, including one
  ~1 GB `nvnTextureInitialize`) that is independent of the scene: even
  Hyrule Castle saves spun, Hyrule Field and Castle alike.
- A fresh game (no saves present) never runs that path — it plays its movie,
  then creates and loads a new save, which is why fresh saves always worked.

Unpatched, both limits must fit into `heap_given` (≈ 8534 MB): 6100 + 2420
= 8520 — a ~15 MB window of told figures [8902, 8915] with no margin on
either side. Not usable in practice; 8910 booted but still spun at 2426.

## The loader fix (2026-11-26) and the working point

The loader kept a malloc arena of ~240 MB below its room (128 MB base
"just in case" + ~107 MB counted for module images that actually unpack into
the room), and its trim can only give back what sits **above** the room —
that arena was locked. For the loader's own build the base is now 64 MB and
the module term is skipped (`loader/runtime/main.c`, `#ifdef NX2_LOADER`;
the standalone-game build is untouched). Effect: `heap_given` 8534 → ~8712.

Working point: `game.cfg memory=8992` — the game gets its exact design split
(heap 6190, stretch ≈ 2522, ~100 MB over the measured wall). Confirmed by
play: the migrated saves loaded and were played on Nov 26 evening and Dec 5
morning.

If a future game needs more stretch, the remaining levers in order:
`memory=` a little lower (each MB of heap becomes a MB of stretch; do not go
under ~8910), the loader base 64 → 48/32, or a smaller `room=`. See
[loader-internals.md](loader-internals.md) for what those touch.
