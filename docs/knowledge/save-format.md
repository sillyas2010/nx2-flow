# Save format of the Switch 2 Ocarina of Time remake

Applies to: the game 0400486024dec000 ("The Legend of Zelda: Ocarina of Time",
Switch 2 remake) as shipped on NUP, and to copies of its saves made by the PC
port Hookshot and the loaders nx2-flow / nx2-brerun. Established 2026-11-26 by
comparing working native saves, a Hookshot save, and the OOT-SW2SE save editor.

## Files and where they live

| Side | Path |
| --- | --- |
| nx2-flow (card) | `sdmc:/nx2-flow/0400486024dec000/save/` |
| nx2-brerun v0.9.5 (card) | `sdmc:/switch/nx2-brerun/contents/0400486024DEC000/saves/direct/slot-N/` |
| Hookshot (PC) | `<game>\user\save\5a3c9e1f0b7d24680000000000000001\` |
| Save editor reference | `C:\Users\sillyas\Documents\Projects\OOT-SW2SE` |

The game itself writes the same tree everywhere:

```
account.sav
option.sav
slot_00/ … slot_05/     (six slots; slots 06-11 are probed but usually absent)
  caption.sav           (preview: screenshot JPEG + mirror of key vitals)
  progress.sav          (the real save)
```

## File grammar

```
offset 0   u32  0x01020304            magic
offset 4   u32  0x002D80EB            format tag (same in every file kind)
offset 8   u32  headerEnd             where the field table ends
offset 12  …                          (zero padding up to 40)
offset 40  (hash u32, value u32)      the field table, 8 bytes per entry,
                                      entries up to headerEnd
headerEnd  …                          data area (block payloads)
```

- A hash of 0 marks an empty table slot (32 of them in progress.sav).
- The `value` u32 is **the scalar value itself** for inline-typed fields
  (Bool, Int, UInt, Float, Enum) — *not* an offset.
- For block-typed fields (String32/64, arrays, Binary, Vector3) the `value`
  u32 is an **offset into the data area** (≥ headerEnd). This is why naive
  "offset" scans see ~11 600 out-of-range values: those are inline scalars.
- Values are little-endian throughout.

headerEnd per file kind:

| file | headerEnd | notes |
| --- | --- | --- |
| progress.sav | `0x175D8` (95704) | table = 11958 entries, 11926 hashes |
| caption.sav  | `0x2A0` (672) | |
| option.sav   | `0x2A0` (672) | |
| account.sav  | `0x140` (320) | table only, no data area |

The 11926 hashes exactly match the field catalog embedded in the save editor
(`<script id="catalog" type="application/json">` inside `editor.html`), which
also carries each field's type. The catalog's 1960 named fields give readable
names for many hashes. Any hash found in a save is present in the catalog —
the schema is identical between the Switch build and the Hookshot port
(hash set *and* order verified byte-identical, 2026-11-26).

## Field hashing

A field's hash is **MurmurHash3, x86 32-bit, seed 0** of its dotted name, e.g.
`PlayerStatus.CurrentRupee` → `0xA77921D7`. This is how unnamed hashes can be
identified by guessing names.

## Frequently needed hashes

| meaning | hash | kind |
| --- | --- | --- |
| current scene (String64), e.g. `HyruleField_Child` | `0x1D6189DA` | block |
| scene, String32 flavor (filled by Switch builds) | `0x4A6BDB7D` | block |
| current event/checkpoint, e.g. `Meet_DekuTree` | `0x874C7ED4` | block |
| rupees | `0xA77921D7` | Int |
| rupee limit | `0xE0010A50` | Int |
| wallet id (String64, e.g. `Item_Wallet_Small`) | `0x3E42AFFA` | block |
| swim depth | `0x61466C21` | Float |
| hearts | `0x31AB5580` (scale 4) | Int |
| max hearts | `0xFBE01DA1` (scale 4) | Int |
| magic | `0x76B18200` (scale 10) | Int |
| max magic | `0x12D63A97` (scale 10) | Int |
| caption mirrors: hearts/maxHearts/magic/maxMagic | `0x1E55ECC5` / `0x74BD05D0` / `0x19F26B6A` / `0x943F8EC3` | Int |
| caption rupees preview | `0xA9557547` | Int |
| voice language | `0xA2DCDC9D` | Enum |
| Gold Skulltula tokens | `0x04735978` | Int |
| bottle slots (stock, valid, content) | `0xD53CE3A7 0xF39CE410 0x7D48DF76`, `0xFCA29A04 0x000FF6EA 0x1EDD164A`, `0x893216A1 0xF63B1194 0xB80C70A8`, `0x5324F9D3 0xB7F052CE 0xE4C1B1FC`, `0xC92B16BE 0xE27B136D 0x365E1953` | Int/UInt |
| empty bottle content id | `0xBE69DE49` | UInt |

caption.sav save time (all inline Ints, local time of the saving machine):

| meaning | hash |
| --- | --- |
| year / month / day | `0x9811A3F7` / `0xDFD840D3` / `0xBD46F485` |
| hour / minute / second | `0x23F3D75E` / `0x27853BF7` / `0x5EE50BED` |
| 1 = autosave, 0 = manual | `0x25F03CAA` |

A save time counts as valid only if every field is in range (year 1980-2107,
month 1-12, day 1-31, h/m/s 0-59/59/59). "Continue" opens the slot with the
newest valid save time; ties go to the lower slot number.

## Two special blocks in progress.sav

| hash | catalog type | native content | Hookshot content |
| --- | --- | --- | --- |
| `0x70D7C5CB` | Binary | 104-136 bytes (grows with play): u32 byte-count, then (u32 key, u32 value) pairs | same, ~3-5 KB (500+ pairs) |
| `0xA3DB7114` | **Unknown** (the only one) | 8 zero bytes, block is the last in the file | 352 bytes of high-entropy data |

`0x70D7C5CB` is an append-only record; the count is in **bytes**, not pairs
(104 bytes = 13 pairs). `0xA3DB7114` is written by the PC port only; the
Switch build always writes 8 zero bytes, so normalizing a port save means
zeroing those 8 bytes and truncating the file at `offset + 8`.

## Reading and validating saves

Reference implementation: the save editor's `readSave` / `readSlot` /
`saveTime` in `OOT-SW2SE/editor.html` (pure JS, DOM-free — can be extracted
and run under Node; the constants they need — `wallets`, `capacityGroups`,
`supplies`, `smallKeys`, `key`, `magicStages`, `vitalsFields`, `emptyBottle`,
`bottleContents`, `bottleSlots` — are plain `const` literals in the same
file, in that dependency order). `readSlot` cross-checks wallet id, ownership
flag, rupee limit, non-negative quantities and vitals, which is a strong
liveness test for a migrated save.

Observed sizes for reference: progress.sav 120-125 KB, caption.sav 36-41 KB
(the JPEG dominates), option.sav 42100 bytes, account.sav 320 bytes.
