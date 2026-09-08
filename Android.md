# Android Guide

## What you need

- Full `.apks`: base + config splits + `split_asset_pack_install_time.apk`.
- Your own `.drmb` (license bypass + asset pack data).
- A mod: GitHub repo or ZIP containing `enmapatcher.cfg.json` (see
  [[Mod Config|Mod-Config]]).

## Steps (GUI)

1. Android tab → pick the `.apks`.
2. Pick your `.drmb` (required when the package has splits).
3. Optional: display name (empty = the mod's `appName`) and output file name.
4. Patch → Export, or Install directly on the first adb device.

## What the patch does

1. Extracts base + splits from the `.apks`.
2. Decodes `base.apk` with apktool and overlays `base/` from the `.drmb`
   (smali goes to the `smali_classesN` folder where each class already lives)
   plus every mod file.
3. Removes split requirements from the manifest (`requiredSplitTypes`,
   `splitTypes`, `com.android.vending.splits*` metadata, `res/xml/splits*.xml`
   and its `public.xml` entry) so the result installs as one APK.
4. Rebuilds with apktool, merges all splits + `.drmb` content back in
   (entries are copied byte-for-byte, only replaced files are recompressed).
5. Signs with uber-apk-signer (its own keystore, zipalign included) and
   verifies the signature. If signing fails, the patch **errors out** instead
   of handing you a broken APK.

## Signing schemes

Auto mode picks v1+v2+v3 (or a subset for old devices). Custom mode lets you
toggle each scheme. On Android 11+ the APK must also be zipaligned with an
uncompressed 4-byte-aligned `resources.arsc` — uber-apk-signer guarantees
that, which is why it is mandatory.

## Tips

- Merges are I/O heavy (~2 GB): point the work to a fast drive with free
  space, and exclude the work folders from real-time antivirus if it is slow.
- Keep the original `.apks`: re-patching is cheap, re-exporting is not.
