# Free Cinema Android starter

An ad-free Android WebView application starter with an Internet Archive film catalogue and embedded playback.

## Important content/rights notes
- The app does not unlock paid content, defeat DRM, or access private streams.
- Internet Archive search metadata is not a legal guarantee. Verify each item's licence, territory, and the rights of the exact uploaded copy before exhibition or redistribution.
- The current search query is a best-effort metadata filter for records marked Creative Commons/public domain. Treat it as a discovery filter, not legal verification.
- Playback is embedded from the Archive item page; availability depends on the Archive item and network.

## Build
1. Install Android Studio (with Android SDK 35) and JDK 17.
2. Open this folder in Android Studio.
3. Allow Gradle sync.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

For a release APK, create your own signing key in Android Studio and use **Generate Signed Bundle / APK**.

## Package
- Application ID: `com.dara.freecinema`
- Display name: `Free Cinema`
- Minimum Android: 6.0 (API 23)
- Target SDK: 35

## Known MVP limitations
- Search is a basic Internet Archive query; some records may have missing or inaccurate licence metadata.
- No user accounts, offline downloads, subtitles catalogue, or curated country-specific rights review.
- The embedded player is supplied by archive.org, not hosted by this app.
