# Mod Config (`enmapatcher.cfg.json`)

Every mod ships this file at its root. All keys are optional.

```json
{
  "appName": "Yo-kai Watch 1",
  "renameAssets": true,
  "exclude": ["*.txt", "*.cfg", "LICENSE", "README.md", "*.png", "img/"],
  "exclude_android": [],
  "exclude_ios": ["assets/android/**"],
  "include_android": [],
  "include_ios": [],
  "platforms": { "Android": true, "iOS": true },
  "recommended_version": "1.0.13",
  "tested_versions": ["1.0.11", "1.0.13"],
  "incompatible_versions": [],
  "ai_content": false,
  "License": "MIT License",
  "console": "switch"
}
```

## Keys

- `appName`: visible name the patcher gives the game (overridable in the UI).
- `renameAssets` (default `true`): on iOS, map `assets/X` → `data/X`.
  Set `false` for exact paths only.
- `include` / `exclude` (plus `_android` / `_ios` variants): `**`-style globs
  (`*` within a folder, `?` single char, trailing `/` matches a tree). With no
  `include`, everything is in except exclusions. Doc-name matching ignores
  case, and `image/` also covers `img/` and `images/`.
- Built-in iOS default: `assets/android/**` is skipped (Android-only audio)
  unless a mod explicitly includes it.
- `platforms`: set one side to `false` to ship a mod for a single platform.
- `recommended_version` / `tested_versions`: a game build outside
  `tested_versions` only raises a warning. `incompatible_versions` blocks
  with an explicit per-mod warning.
- `console`: identifies the mod's console (`switch`, `3ds`, `android`,
  `ios`). Shown as a badge; informational only.

## Binary patches (`patches/`)

Ship IPS patches under `patches/`, mirroring game paths:
`patches/assets/data/x.bin.ips` patches `assets/data/x.bin` (resolved like
any mod file, including the iOS `assets/` → `data/` rename). Missing targets
are skipped with a warning. `patches/` itself is never copied into the game.
See [[Creating IPS Patches|IPS-Guide]] for how to make them.

## Nested mods (`mods/mods.json`)

A mod can pull in other mods. Place this at `mods/mods.json`:

```json
{ "mods": [{ "repo": "owner/repo", "branch": "main" }, "owner/other@dev"] }
```

Entries accept `{repo, branch, enabled}` objects or `"owner/repo@branch"`
strings. They download recursively (depth 3, cycles ignored) and merge like
any enabled mod. `mods/` itself is never copied into the game.

## Blocked mods (`enmaignore`)

A mod containing a file named `enmaignore` is refused everywhere: it cannot
be enabled, downloaded, or patched, and the UI marks it as blocked.

## Practical advice

- Exclude by pattern (`*.txt`, `img/`), not by exact accented filenames.
- Keep Android-only blobs out of iOS via `exclude_ios`.
- Bump `tested_versions` only after actually testing that game build.
