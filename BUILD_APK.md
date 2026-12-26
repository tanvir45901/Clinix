# How to Build the Installable CLINIX APK

This package already contains your latest complete `www/index.html` (all 6 playable cases, smooth stereo BGM & SFX controls, mistake remediation, ৳299/৳1,499 plans, and Tanvir Alam Siddique credits).

## Option 1 — Build locally with Android Studio
1. Install **Node.js 20+** and **Android Studio**.
2. Open a terminal inside this folder and run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Transfer `android/app/build/outputs/apk/debug/app-debug.apk` to your phone and install it.

## Option 2 — Automatic Cloud Build (No Android Studio Needed)
1. Upload this entire folder to a GitHub repository (`main` branch).
2. Open the **Actions** tab on GitHub — the **Build CLINIX Android APK** workflow runs automatically.
3. Download **`CLINIX-debug-apk`** from the workflow artifacts, unzip it, and install `app-debug.apk` on your Android phone.
