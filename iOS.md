# iOS Guide

## What you need

- A **decrypted** `.ipa` (App Store encrypted IPAs cannot be patched).
- A mod (same format as Android, see [[Mod Config|Mod-Config]]).
- To install: Sideloadly/AltStore/Scarlet/SideStore, or sign in-app (below).

## Steps (GUI)

1. iOS tab → pick the `.ipa` → Patch.
2. Pick the account to sign with (Accounts tab holds several Apple IDs).
3. Either export the unsigned `.ipa` for your installer of choice, or press
   **Sign with zsign** and then Export / Try installing.

## What the patch does

- Maps mod paths `assets/X` to the iOS layout `data/X` (disable per-mod with
  `"renameAssets": false`, see [[Mod Config|Mod-Config]]).
- Skips Android-only content (`assets/android/**`) unless a mod explicitly
  includes it.
- Preserves Unix permissions (the main executable keeps `0755`, otherwise iOS
  refuses to launch) and drops stale signatures (`_CodeSignature`,
  `embedded.mobileprovision`, `SC_Info`, including nested ones).
- Removes the stale `UISupportedDevices` model list so newer iPhones install.
- Applies the display name (`appName` cfg or your override) to the plist.

## Signing with zsign (in-app)

1. Accounts tab → per account, **Import identity**: your `.p12` certificate
   + `.mobileprovision` profile (export them once from Sideloadly/AltStore),
   plus the `.p12` password if it has one.
2. iOS tab → **Sign with zsign** after patching. The IPA is signed on your PC.
3. Install the signed file. Free certificates expire every 7 days, and the
   profile must include your device's UDID.

## Installer notes

- **SideStore** re-signs the whole 2 GB IPA on the phone and iOS may kill it
  for excessive disk writes — prefer PC-based installers for big IPAs.
- If an installer rejects the device model, re-patch: the app strips the old
  model list (older builds did not).
