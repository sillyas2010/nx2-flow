# Case history: the save migration and the memory wall

The dated story of how the facts in this knowledge base were established —
kept as a worked example of diagnosing this game on these loaders.

## 2026-11-26 — Hookshot saves don't load in nx2-flow

**Report**: saves copied from the Hookshot PC port into nx2-flow's save
folder black-screen the game after picking a slot. Native saves work.

**Format first.** Parsed both sides against the OOT-SW2SE editor's grammar:
identical headers, identical 11926-hash tables (set and order), identical
block layout — the copy was structurally valid; only Hookshot's extra
352-byte `0xA3DB7114` trailer differed (normalized to the native 8 zero
bytes; every slot passed the editor's own `readSlot` checks). Ruled the
data in or out before touching anything else.

**Then the logs.** Diffing the failing run against a working one
(normalized) showed: the failing run hit repeated `MapPhysicalMemory …
(REFUSED)` with free memory ~0 while the working run mapped the same phase
fine — and the spin happened **before `progress.sav` was ever read**. The
stretch, not the save.

**The ladder** (`game.cfg memory=`, one variable per launch):

| told | heap | stretch | outcome |
| --- | --- | --- | --- |
| 8992 | 6190 | 2348 | boots; any save's cold load spins at 2379+42 MB refused |
| 8534 | 5732 | 2802 | boot crash — early, `AllocateAddressRegion` (partitions 6026 > heap) |
| 8900 | 6098 | 2436 | boot crash — late, during assets (partitions fit, SDK extras didn't) |
| 8910 | 6108 | 2426 | **boots**; load still spins at 2419.5+0.66 MB refused |

Conclusions: boot floor 6098 < heap ≤ 6108; load wall ~2420; both must fit
in heap_given ≈ 8534 — a window of a few MB with no margin. Config alone
was exhausted, and the wall turned out to be **scene- and save-independent**
(even Hyrule Castle saves spun; the spin precedes reading the save): it is
the load-a-save path's fixed preload (intro movie + ~1.6 GB, one ~1 GB
texture), which the fresh-game flow never runs.

**The real fix, in the loader.** The loader's trim can only give back memory
above its room; below it sat a ~240 MB malloc arena (128 MB base + ~107 MB
counted for module images that actually unpack into the room) that could
never be reclaimed. `loader/runtime/main.c`: for `NX2_LOADER`, base 64 MB,
no module term → heap_given 8534 → ~8712. Back to `memory=8992` — the
game's own design split (heap 6190, stretch ≈ 2522, ~100 MB over the wall).
Built (`tools/build_loader.py`), deployed over FTP (hash-checked), and
confirmed by play: the six migrated slots were played on Nov 26 evening and
again on Dec 5 morning.

## 2026-12-05 — the same saves into nx2-brerun

BreRun stores per-game data under `contents/<TID>/saves/direct/<profile>/`.
The made save was renamed to `slot-1-original` **inside `saves/direct/`** to
keep it — and BreRun requires that folder to contain only `slot-1`…`slot-9`
(`iz_direct_slots_ready`), so the game stopped starting with the misleading
"folder … too long" error (timeline in launch-errors.log: worked 09:57,
broke 11:44, right after the 11:32 rename). Fix: move the kept save to
`backups/slot-1-original`; `saves/direct/` holds only `slot-1` (the
migrated save).

The re-verification also caught a real corruption: `option.sav` had been
truncated by the flaky FTP (32640 of 42100 bytes) during the first transfer
and the first "repair" had re-uploaded the truncated local copy. Re-fetched
the intact original from nx2-flow's side (two identical consecutive
downloads, active mode), re-uploaded, and re-verified all 14 files
hash-identical between both card locations.

## Lessons

1. Rule the data in or out before changing anything (the format analysis
   saved a week of blind tuning).
2. One variable per console launch; pull the log after each.
3. The logs know more than the error dialogs — BreRun's "too long" was a
   folder-naming rule, nx2-flow's black screen was a memory budget.
4. Never trust a single file transfer on this FTP server; listings don't
   lie, single downloads do.
