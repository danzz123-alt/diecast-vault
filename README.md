# Diecast Vault — Phone-Only GitHub Cloud Build Guide

## 1. Upload to GitHub
Unzip this kit on your phone and upload all files (including the `.github` folder, `package.json`, `capacitor.config.json`, `www/`, `android-template/`, and `privacy-policy.html`) to your `diecast-vault` GitHub repository.

## 2. Download Your APK & AAB
1. Open your repo on GitHub and tap the **Actions** tab.
2. Tap **Build Android AAB & APK** and wait ~3 minutes for the green checkmark.
3. Scroll to **Artifacts** at the bottom:
   - Download `diecast-vault-debug-apk` to install and test the app directly on your Android phone.
   - Download `diecast-vault-release-aab` for Google Play Console.

## 3. Signing Your AAB for Google Play Console
Google Play requires a signed `.aab`. To sign automatically in GitHub Actions:
1. Generate a keystore once (in Termux on your phone: `pkg install openjdk-17 && keytool -genkey -v -keystore release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias diecastvault` then `base64 -w 0 release.jks`).
2. In your GitHub repo, go to **Settings > Secrets and variables > Actions** and add:
   - `KEYSTORE_BASE64`
   - `KEYSTORE_PASS`
   - `KEY_ALIAS` (e.g. `diecastvault`)
   - `KEY_PASS`
3. Re-run the workflow—`diecast-vault-release-aab` will now be signed and ready for Play Console.
