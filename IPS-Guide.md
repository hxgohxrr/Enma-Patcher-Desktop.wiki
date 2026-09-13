# Creating IPS Patches

IPS files under a mod's `patches/` folder patch game files byte-for-byte.
`patches/assets/data/x.bin.ips` patches `assets/data/x.bin` (resolved like
any mod file, including the iOS `assets/` → `data/` rename).

## Making an .ips file

You need two files: the **clean original** and your **modified** version. A
diff tool computes the difference and saves it as `.ips`.

**Recommended: Floating IPS (flips)** — modern, free, Windows/Linux:

1. Get it from `Alcaro/Flips` on GitHub.
2. Open `flips` → **Create Patch**.
3. Pick the **original** file first, then the **modified** file.
4. Save as `something.ips`. Done.

Command line works too:

```
flips --create --ips original.bin modified.bin patch.ips
```

Classic Windows-only alternative: **Lunar IPS** (*Create IPS Patch* button,
same original-then-modified flow).

## Limits

- IPS offsets are 24-bit: files up to **16 MB** only. Text `.bin` files are
  far below that. For bigger changes use another format (this app only
  supports IPS).
- Patches store *offsets*, not content: always create them from the game
  files of the **same game version** your users will patch, or bytes land in
  the wrong place.
- If the target file is missing in the game build, the patch is skipped with
  a warning instead of failing the whole patch.
