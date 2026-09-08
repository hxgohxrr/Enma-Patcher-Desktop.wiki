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
  "License": "MIT License"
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

## Practical advice

- Exclude by pattern (`*.txt`, `img/`), not by exact accented filenames.
- Keep Android-only blobs out of iOS via `exclude_ios`.
- Bump `tested_versions` only after actually testing that game build.
