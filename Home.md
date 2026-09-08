# Enma Patcher Desktop

Desktop app (Tauri 2 + React) and CLI to patch **your own copy** of Yo-kai
Watch 1 Smartphone with translation mods and export it ready to install.

> Not affiliated with Level-5. This project contains no game files. You must
> provide your own `.apks`/`.apk`/`.ipa`, your own `.drmb`, and your own
> Apple developer identity for iOS signing.

## Start here

1. **Android**: read the [[Android Guide|Android]] — full `.apks` in,
   signed single `.apk` out, installed via adb.
2. **iOS**: read the [[iOS Guide|iOS]] — decrypted `.ipa` in, patched `.ipa`
   out, signed with zsign or an external installer.
3. **Mod authors**: the [[Mod Config|Mod-Config]] reference documents every
   `enmapatcher.cfg.json` key (`appName`, `renameAssets`, filters, versions).
4. **Automation**: everything the GUI does is also in the [[CLI Reference|CLI]].
5. **Something broke**: [[Troubleshooting]] first — most errors are covered
   there (disk space, splits, alignment, SideStore limits).

## Requirements

- Your `.apks` (best exported with SAI or Swift Backup: base + splits +
  asset pack) plus your own `.drmb` for the license bypass.
- For iOS: a decrypted `.ipa` and an Apple account with a development
  certificate (free certificates revoke every 7 days).
- No Java needed: the app downloads its own JRE if the system has none.

## Tools the app manages

apktool, uber-apk-signer, platform-tools (adb), Temurin JRE and zsign v1.1.2
all self-install from the Tools tab. See [[Troubleshooting]] when a tool
fails (usually full disk or antivirus).
