# Reading the loaders' logs: signatures and method

Both loaders (nx2-flow, nx2-brerun) write the same runtime log into the game
folder: `log.txt` (this run), `log.prev.txt` (the run before), `crash.txt`
(only when the console or the game ended the program badly). BreRun also
keeps `launch-errors.log` beside its NRO for pre-launch failures. The console
is reachable over FTP (see [ftp-transfers.md](ftp-transfers.md)); logs can be
read while the card is in the console.

## Failure signatures (Ocarina of Time remake)

| signature | meaning | provenance |
| --- | --- | --- |
| crash 2168-0002 data abort, log ends in `nn::os::AllocateAddressRegion` | heap far under the game's declared partitions (told too low) | told 8534 → heap 5732 < 6026 needed |
| crash 2168-0002 data abort, late in boot (assets/shaders, plenty of stretch free) | heap just under the floor; SDK allocations ran out | told 8900 → heap 6098 |
| boot fine, black screen on save load, log shows repeated `MapPhysicalMemory … (REFUSED)` with free memory ~0 | the stretch wall: the load-a-save path's fixed preload didn't fit | the ~2420 MB wall of memory-model.md |
| crash 2168-0006 "the program ended itself (a break)" | the game's own abort — often an allocator returning null somewhere else entirely | seen with native saves, 2026-11-26 |
| `[host] the port's own side ends the program: svcExitThread` | **normal** — a helper thread finishing; appears in healthy runs too | both loaders |

The refused-map lines are the wall's fingerprint: same size, same address,
retried forever while "the process has N KB free" stays near zero. Note the
game *fills* the stretch opportunistically (caches), so "mapped so" at the
wall is the budget, not the mandatory need.

## Log hygiene

- `[save] command N, path` lines stop after **24** per run — later save
  operations are only visible as `[call] _ZN2nn2fs…` lines (uncapped).
- `[svc] MapPhysicalMemory` lines are sampled (first calls + powers of two);
  **refused calls are logged more eagerly** (first 16 + powers of two), so a
  spin shows as dense refusal lines while successes go unlogged.
- `[watch] look N` lines are heartbeat samples; `[nvn] … pictures shown in
  N ms` lines are frame-rate samplers (~4.3 s apart).
- Addresses, handles and thread ids differ between runs — normalize them
  (regex `0x[0-9a-f]+` → `A`, short hex → `H`, `thread N`, `call N`) before
  diffing two logs; otherwise the diff is noise.
- `mount made: 402` in the `[save]` startup line means "folder already
  existed" — harmless; `made: 0` means it was created.

## The method that worked here

1. Establish the format first (save-format.md) — rule the data in or out.
2. Diff a failing run against a working one with normalization; look at the
   **last** save-related and nn::fs lines, and at what phase the log ends in
   (boot, menu, movie, load).
3. Convert log positions to memory positions: each `[svc] MapPhysicalMemory`
   line carries the running total and the free figure — plot those against
   the phases and the refused calls.
4. Change one variable at a time on the console (`game.cfg memory=`),
   relaunch, pull the new log — the ladder is cheap when FTP works.
5. Distrust single transfers: hash-verify anything that must be byte-exact
   (ftp-transfers.md).
