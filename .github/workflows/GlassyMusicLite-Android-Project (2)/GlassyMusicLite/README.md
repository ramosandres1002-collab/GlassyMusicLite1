# Glassy Music Lite for Android

A lightweight Android WebView wrapper for the official YouTube Music web app, with a dark glass-inspired shell. This is an independent community-style companion and is not affiliated with Google, YouTube, Pear Desktop, or the Glassy Music maintainers.

## What works in this Lite starter
- Opens YouTube Music at `https://music.youtube.com/`.
- JavaScript, site storage, cookies and media playback support enabled.
- Back navigation and a minimal dark interface.
- GitHub Actions workflow to compile and download a debug APK.

## Important limitations
- This is a new Android wrapper, not a direct conversion of the supplied Windows `.exe`.
- Glassy Music desktop plugins (Better Lyrics, shader effects, desktop integrations, ad blocking and downloader) are not included.
- Background playback depends on YouTube Music, Android WebView and device power-management behavior; it is not guaranteed by this starter. For reliable official background playback, YouTube Music Premium may be required.
- YouTube Music may change its mobile web behavior at any time.

## Build the APK
1. Create a GitHub repository and upload this project.
2. Open **Actions** and run **Build Glassy Music Lite APK** (or push to `main`).
3. Download the `Glassy-Music-Lite-APK` artifact from the completed workflow run.
4. On the phone, allow installation from the browser/file manager used to open the APK, then install it.

For local builds, use Android Studio with JDK 17 and Android SDK 35, then run `gradle assembleDebug` from the project root.
