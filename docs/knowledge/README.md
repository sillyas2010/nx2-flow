# Knowledge base: the Ocarina of Time remake on Switch 2 loaders

Everything learned while migrating saves between the Hookshot PC port,
nx2-flow and nx2-brerun (Nov 26 - Dec 5, 2026) and debugging why they did or
didn't load. The game: *The Legend of Zelda: Ocarina of Time* Switch 2
remake, title `0400486024dec000`, run from a FAT32 card through
nx2-flow (this repo's loader) and nx2-brerun.

## Files

| file | contents |
| --- | --- |
| [save-format.md](save-format.md) | the save file grammar, field table, hashes, the two special blocks, save times |
| [save-migration.md](save-migration.md) | copy recipes between Hookshot / nx2-flow / nx2-brerun, and their pitfalls |
| [memory-model.md](memory-model.md) | how the game splits told memory into heap + stretch; the HeapDef table; the measured boot floor and load wall |
| [loader-internals.md](loader-internals.md) | nx2-flow's start-up memory sequence, kernel shims, save shim, config keys, build & deploy |
| [brerun.md](brerun.md) | BreRun's folders, the strict `saves/direct` naming rule behind the "folder too long" error, settings |
| [debugging-logs.md](debugging-logs.md) | log locations and tags, failure signatures, the log-diff method |
| [ftp-transfers.md](ftp-transfers.md) | the card's FTP server quirks and the byte-exact transfer discipline |
| [byml-and-tools.md](byml-and-tools.md) | BYML v7 grammar, MurmurHash3, the OOT-SW2SE save editor as a validation tool |
| [case-history.md](case-history.md) | the dated investigation: what was tried, what each result proved |

## Headline numbers

| quantity | value |
| --- | --- |
| save table | header `0x01020304 / 0x002D80EB`, entries from offset 40 to `headerEnd` (progress `0x175D8`, caption/option `0x2A0`, account `0x140`) |
| schema | 11926 fields, hashes = MurmurHash3 x86/32/seed0 of dotted names; catalog in OOT-SW2SE's `editor.html` |
| game told | 8992 MB → `SetHeapSize` 6190 MB heap + 2802 MB "apart" stretch |
| heap floor (boot) | heap must be ≥ ~6100 MB (declared partitions 6026 + SDK) — told ≥ ~8902 |
| load wall (any cold save) | stretch ≥ ~2420 MB, needed before `progress.sav` is even read |
| heap the console really gives | ~8712 MB after the 2026-11-26 loader fix (was 8534) |
| working point | `game.cfg memory=8992` with the fixed loader: heap 6190, stretch ≈ 2522 |

## Symptom → where to look

| symptom | read first |
| --- | --- |
| save copied between loaders loads in one, spins in another | [memory-model.md](memory-model.md) — check the loader's stretch budget and its log for refused `MapPhysicalMemory` |
| brerun: "folder containing the NRO is too long" | [brerun.md](brerun.md) — `saves/direct/` holds a non-`slot-N` entry |
| boot crash, data abort (2168-0002) | [memory-model.md](memory-model.md) boot floor table; raise `memory=` |
| black screen on save load, refused-map loop in the log | [memory-model.md](memory-model.md) load wall; give the stretch more (lower `memory=` a little or free loader memory) |
| a copied save file is corrupt or "works but odd" | [ftp-transfers.md](ftp-transfers.md) — verify against listing sizes and stable downloads |
| unknown field hash in a save | [save-format.md](save-format.md) + [byml-and-tools.md](byml-and-tools.md) — MurmurHash3 and the editor catalog |

## Environment quick facts

- Console FTP: `ftp://192.168.1.77:1337/` (SD root; use `--disable-epsv`,
  see [ftp-transfers.md](ftp-transfers.md)). Card on the PC mounts as `F:`
  only when ejected from the console.
- nx2-flow game data: `sdmc:/nx2-flow/<title-id>/` (`save/`, `game.cfg`,
  `log.txt`, `crash.txt`); games scanned from `sdmc:/nx2-flow/games/`.
- BreRun data: `sdmc:/switch/nx2-brerun/contents/<TITLE-ID>/`.
- Save editor: `C:\Users\sillyas\Documents\Projects\OOT-SW2SE` (logic in
  `editor.html`).
- BreRun sources (for its v0.9.5 layout): shallow clone kept at
  `C:\Users\sillyas\Documents\Projects\brerun-src` (tag `v0.9.5` checked
  out; card build differs from main).
- Loader build/deploy: see [loader-internals.md](loader-internals.md).

Derived from sessions on 2026-11-26 and 2026-12-05; figures were measured on
this console and this game build and may shift with game updates.
