# Troubleshooting

## Android

- **`INSTALL_FAILED_MISSING_SPLIT`**: the APK still declares splits. Re-patch
  with the current app (it defuses the manifest and merges everything).
- **Won't install on Android 11+**: `resources.arsc` must be stored
  uncompressed and 4-byte aligned. Only install outputs signed by the app —
  never hand-aligned or v1-only files.
- **`uber-apk-signer failed ... zipalign`**: disk full (free space on the
  output drive and the system temp dir) or antivirus blocking the freshly
  extracted exe. The Tools tab hosts a persistent `zipalign.exe` to avoid
  the second case.
- **Signing fails but used to work**: same as above — check free space first.
- **Merge takes very long**: ~2 GB of I/O plus per-file antivirus scanning.
  Exclude work folders from real-time protection (needs admin) and use a
  fast drive with free space.

## iOS

- **SideStore dies installing**: it re-signs the ~2 GB IPA on the phone and
  iOS kills it for excessive disk writes. Use PC-based Sideloadly/AltStore.
- **Sideloadly "invalid file"**: usually a full C: drive (it needs GBs of
  temp) or an outdated Sideloadly.
- **"Not available on this device"**: stale `UISupportedDevices` model list.
  Re-patch with the current app, which removes it.
- **App closes on launch**: check the executable bit survived (the app
  enforces `0755`) and that you installed the signed build, not the
  unsigned `_patched.ipa`.
- **Free certificate expired**: re-sign — free Apple certificates last
  7 days, and the profile must contain your device UDID.

## Mods

- **Game stays in Japanese**: the translation replaces `_ja` text files —
  play with the game language set to Japanese.
- **Version warning**: the mod was tested on other builds. It still patches;
  report breakage to the mod author with your game version.
- **Files landing in the wrong place on iOS**: check `renameAssets` and the
  `exclude_ios` patterns in [[Mod Config|Mod-Config]].
