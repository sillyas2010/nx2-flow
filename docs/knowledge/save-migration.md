# Save migration cookbook (Hookshot / nx2-flow / nx2-brerun)

All three keep the game's own save tree, so migration is a copy plus small
fix-ups. See [save-format.md](save-format.md) for the file grammar.

## Port saves → native (Hookshot → Switch-side loaders)

The Hookshot PC port keeps the identical tree under
`<game>\user\save\5a3c9e1f0b7d24680000000000000001\`. One difference to
native saves: each `progress.sav` ends with a 352-byte blob at field
`0xA3DB7114` (see save-format.md) where a native save has 8 zero bytes.

Procedure (done 2026-11-26, verified in game):

1. Copy `account.sav`, `option.sav` and every `slot_NN` folder.
2. Per `progress.sav`: read the table, find `0xA3DB7114`'s block offset,
   zero 8 bytes there, cut the file at `offset + 8` (the block is the last
   thing in the file; the native file ends the same way).
3. Leave `caption.sav` untouched (the port's JPEGs read fine).
4. Validate every slot with the editor's `readSlot` (wallet/rupees/vitals
   consistency) — see save-format.md for how to run it outside a browser.
5. Keep the option.sav/account.sav of the destination account if they are
   newer; the game rewrites them at boot anyway.

The migrated set is preserved at `D:\Games\Hookshot\user\nx2-flow-adapted\`
(with README) and originals stay at
`D:\Games\Hookshot\user\save\5a3c9e1f0b7d24680000000000000001\`.

## Between loaders on the card (nx2-flow ↔ nx2-brerun)

The trees are identical, so it is a straight copy of the files:

- nx2-flow: `sdmc:/nx2-flow/<title-id>/save/`
- brerun v0.9.5: `sdmc:/switch/nx2-brerun/contents/<TITLE-ID>/saves/direct/<profile>/`

Profile folders must be named **exactly `slot-1` … `slot-9`** — brerun's
`iz_direct_slots_ready()` rejects any other entry in `saves/direct/`, and the
game then refuses to start with the misleading error
*"The folder containing the NX2 BreRun NRO is too long."* (see
[brerun.md](brerun.md)). Keep a made save by moving it into the game folder's
`backups/` directory — that is what it is for; never park it inside
`saves/direct/`.

Done 2026-12-05: nx2-flow's six slots + account + option copied into brerun's
`slot-1`, every file hash-verified against the source (see
[ftp-transfers.md](ftp-transfers.md) — the transfer truncated option.sav
silently on the first pass; sizes in directory listings caught it).

## Slot picking

The game's "Continue" opens the slot with the newest valid in-game save time
(see save-format.md). When overlaying a migrated save onto existing slots,
the stale local slots can outrank the migrated ones — remove them or expect
Continue to pick the other one.

## When the save loads but the game was the problem

A black screen on load with the memory figures of 2026-11-26 was *not* the
save: the loaders' stretch of memory was short for any cold save load (see
[memory-model.md](memory-model.md)). A save that spins on one loader after a
copy can still be a memory issue of that loader — check the loader's log for
refused `MapPhysicalMemory` calls before blaming the files.
