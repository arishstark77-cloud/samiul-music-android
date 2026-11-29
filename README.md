# SAMIUL MUSIC — Android Music Player (Kotlin + Jetpack Compose)

A complete offline-first Android music player built with **Kotlin**, **Jetpack Compose (Material 3)**, **Jetpack Media3 (ExoPlayer + MediaSessionService)**, and **Room**.

## Features Implemented
- **Premium Dark Theme UI**: Spotify & Amazon Music inspired obsidian dark palette (`#090B0E` canvas, `#1ED760` emerald & `#00A8E1` cyan accents).
- **Local MP3 Import**: Uses Android's `OpenMultipleDocuments` picker (`audio/*`) and `MediaMetadataRetriever` to copy selected files privately and extract ID3 title, artist, album, duration, and embedded album artwork.
- **Offline Playback & Persistence**: Songs, artwork, favorites, play history, and playlists are persisted locally in Room (`samiul_music.db`).
- **Background Playback & Lock Screen Controls**: Powered by `PlaybackService : MediaSessionService` with `ExoPlayer`, `AudioAttributes`, wake lock, media notification, and lock screen transport controls (Play, Pause, Stop, Next, Previous, Seek).
- **Playlists, Favorites & Instant Search**: Create/delete playlists, add/remove tracks, heart favorites, and filter offline across title, artist, and album.

## Building the Installable APK
### Option 1: Android Studio
1. Open the `android-samiul-music` folder in **Android Studio Ladybug / Meerkat** (JDK 17).
2. Let Gradle sync dependencies.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)** to generate `app/build/outputs/apk/debug/app-debug.apk`.

### Option 2: Command Line (with Gradle + Android SDK)
```bash
gradle assembleDebug
```
The installable APK will be output at:
`app/build/outputs/apk/debug/app-debug.apk`

### Option 3: GitHub Actions
Push this folder to a GitHub repository and run the **Build SAMIUL MUSIC APK** workflow in the Actions tab to download `SAMIUL-MUSIC-debug-apk`.
