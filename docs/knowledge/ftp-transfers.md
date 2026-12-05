# FTP transfers to the console card

Server: `ftp://192.168.1.77:1337/` — anonymous, the root is the SD card.
Works while the card sits in the console (the card is then **not** visible as
a Windows drive; don't mix the two sides). The console's other card reader
mounts it as `F:` when ejected.

## The server's quirks (learned the hard way, 2026-12-05)

1. **Passive/EPSV data connections truncate randomly** — a file of 125 KB
   arrived as 100-120 KB, a different cut each attempt. Use active mode:
   `curl --disable-epsv`.
2. **Rapid successive transfers get dropped** — sleep 1-5 s between files,
   retry until stable.
3. Directory listings have CRLF line endings; directories list with date
   `Jan 1 1970`; file mtimes are inconsistent (a directory can keep a
   decades-off date while its files are right).
4. **A truncated download looks exactly like a good one** unless you check.
   The worst case observed: a save file downloaded short, uploaded back
   short, and then "verified" by comparing the same corrupt bytes on both
   sides. The directory listing caught it — the listing's size field is the
   server's stored size and never lies.

## Discipline for anything that must be byte-exact

1. Note the **source's listing size** before downloading.
2. Download with `--disable-epsv`; compare the local size to that listing.
3. For critical files, download twice; only two consecutive attempts with
   identical size **and** hash count as read.
4. After uploading, check the destination's listing size, then download back
   (active mode, stable) and compare hashes against the local source.
5. Compare sides of the card directly when migrating (source URL vs
   destination URL, stable downloads of both).

Useful patterns:

```bash
# rename (works without a transfer target: use any listing as the payload)
curl -s --disable-epsv "ftp://host/" \
  -Q "-RNFR /old/path" -Q "-RNTO /new/path"

# upload, creating intermediate folders
curl -sT local.file "ftp://host/switch/nx2-brerun/.../slot-1/x.sav" --ftp-create-dirs

# delete / rmdir
curl -s "ftp://host/" -Q "-DELE /path/file.sav" -Q "-RMD /path/dir"

# stability check (two identical consecutive downloads)
for t in 1 2 3; do
  curl -s --disable-epsv -o f "$URL"
  s=$(stat -c%s f)$(md5sum f | cut -d' ' -f1)
  [ -n "$p" ] && [ "$p" = "$s" ] && break
  p=$s; sleep 2
done
```

Do not pipe an FTP listing into a `while read` loop whose body runs `curl` —
the loop's input gets consumed; collect the names first, then loop.
