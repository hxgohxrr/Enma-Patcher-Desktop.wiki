# CLI Reference

The CLI is the same binary as the GUI backend: every GUI action exists here.
Progress goes to stderr, results print as JSON on stdout.

```bash
# Inspect
enma-patcher-desktop inspect-apks game.apks
enma-patcher-desktop inspect-drmb mine.drmb
enma-patcher-desktop inspect-ipa game.ipa
enma-patcher-desktop check-apk game.apk --marker "yw1_rom"

# Patch Android (use a scratch dir on a drive with room for ~2 GB merges)
enma-patcher-desktop patch-android --apks game.apks --drmb mine.drmb \
  --zip mods.zip --out game_patched.apk --work-dir D:\work \
  --app-name "Yo-kai Watch" --sign-mode auto

# Patch iOS
enma-patcher-desktop patch-ios --ipa game.ipa --zip mods.zip \
  --out game_patched.ipa --work-dir D:\work --app-name "Yo-kai Watch"

# Sign an IPA with an account identity (see [[iOS Guide|iOS]])
enma-patcher-desktop sign-ios --ipa game_patched.ipa --account acc-20240101

# Tools, devices, install
enma-patcher-desktop tool-status
enma-patcher-desktop download-tool adb
enma-patcher-desktop download-tool zsign
enma-patcher-desktop adb-devices
enma-patcher-desktop android-install game_patched.apk
```

Mods can repeat: `--mod owner/repo[@branch]` (GitHub) and `--zip file.zip`
(local). `--app-name` overrides the mod's `appName` cfg on both platforms.
