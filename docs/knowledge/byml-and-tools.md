# Tools and formats: BYML v7, MurmurHash3, the save editor

## BYML v7 (the game's HeapDef and friends)

Files like `System/HeapSize/Product.Nin_Ounce_NVN2.HeapDef.byml` (often
zstd-compressed `.zs`, sometimes packed in a SARC with the game's ZsDic
dictionaries). Header: `'Y','B'`, u16 version (7), then u32 offsets to the
key table, the string table, and the root node.

Everything is little-endian u32 words with a byte-level twist:

- **Node word**: type in the **low** byte, u24 count/value in the high three
  (`count = word >> 8`, `type = word & 0xFF`). A dict container is type
  `0xC1`; its entries start right after the word.
- **Dict entry** (8 bytes): first word has the value type in the **high**
  byte and the key index as u24 in the low three; second word is the value —
  inline for `0xD1`/`0xD2`/`0xD3` (ints), a sub-node offset for `0xC1`, and
  for `0xD4`/`0xD5` (64-bit ints) an **offset to the 8-byte payload**.
- **Key table** (`0xC2` node, offset at header+4): word = `0xC2 | nkeys<<8`,
  then nkeys u32 offsets (relative to the table start) to NUL-terminated
  names. String table at header+8, same shape.
- **Parent fields in HeapDef are string-table indexes** (type `0xA0`); a
  heap with a parent draws from the parent, not from the game's heap. Sizes
  are in KB. `0xFFFFFFFF` as a size is a "-1" sentinel (take the rest).

The loader's own parser (`game.c`: `byml_get`, `heaps_read`) is the ground
truth for this layout — port it rather than trusting generic BYML docs.

## MurmurHash3 (x86 32-bit, seed 0)

The save fields' hashes are MurmurHash3 of their dotted names. Standard
implementation; e.g. `PlayerStatus.CurrentRupee` → `0xA77921D7`. Use it to
name unknown hashes by guessing names, or to compute the hash of a new field
name before looking for it in a save.

## The save editor as a tool (OOT-SW2SE)

`C:\Users\sillyas\Documents\Projects\OOT-SW2SE` — all logic is in
`editor.html`:

- The **catalog**: `<script id="catalog" type="application/json">` with
  `types` (21 names) and `fields` = 11926 `[hash, typeIndex, optional name]`
  triples — the full schema of progress.sav, matching the save table
  exactly. Extract with a regex and query it for any hash.
- **`readSave` / `readSlot` / `saveTime`** are DOM-free functions; with their
  constant tables (`wallets`, `capacityGroups`, `supplies`, `smallKeys`,
  `emptyBottle`, `bottleContents`, `bottleSlots`, `key`, `magicStages`,
  `vitalsFields` — in that dependency order) they can be concatenated into a
  single Node script that validates any save. `readSlot` failing on a save
  means a real inconsistency, not a tool quirk.
- Watch out for duplicate `const` names in the file (`key` is defined
  twice; take the `const key = {` object literal, not the arrow function
  inside `newestSlot`), and that `quantityFields` must be defined after
  `supplies`/`smallKeys`.

## zstd on this machine

The `zstd` CLI is not installed; Python's `zstandard` package is (installed
via pip 2026-11-26). The loader builds its own decoder from
`loader/third_party/zstd`.
