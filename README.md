# Hisab Nikash Finance — Android APK Build Package

This zip contains everything you need to build an installable Android `.apk` for **Hisab Nikash Finance**.

## Option 1: Fastest (No Coding Tools) — PWABuilder
1. Host the contents of the `web/` folder on **GitHub Pages**, **Netlify**, or **Vercel** (free HTTPS hosting).
2. Add `<link rel="manifest" href="manifest.json">` inside `<head>` of `web/index.html`.
3. Visit [pwabuilder.com](https://www.pwabuilder.com/), paste your HTTPS URL, click **Package for Stores → Android**, and download your `.apk` / `.aab`.

*(Bonus: Google Account + Google Drive OAuth works cleanly on a hosted HTTPS URL too!)*

## Option 2: Android Studio (Direct Local APK)
1. Open this folder in **Android Studio** (File → Open).
2. Wait for Gradle Sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find your APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Option 3: GitHub Actions (Cloud Build, No Android Studio)
1. Upload this folder to a new GitHub repository.
2. Open the **Actions** tab and run **Build Android APK**.
3. Download **HisabNikashFinance-APK** when the build completes.

## Enabling Google Drive Backup for All Users
1. Go to Google Cloud Console → APIs & Services → Enable **Google Drive API**.
2. Create an **OAuth 2.0 Client ID (Web application)** and add your hosted domain as an Authorized JavaScript Origin.
3. Paste your Client ID into `APP_CONFIG.GOOGLE_CLIENT_ID` at the top of `<script>` in `index.html`.
