# Sajaad Music

A small offline Android music player.

## Features
- Reads audio files indexed by Android MediaStore.
- Tap any track to play it and the remaining library as the current queue.
- Background playback through AndroidX Media3 `MediaSessionService`.
- Notification / lock-screen media controls supplied by Media3.
- Shuffle toggle.
- Repeat is intentionally OFF. When the queue reaches its end, the player stops.

## Build an APK
1. Create a GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Run **Build Android APK** (or push to `main`).
4. Download the `Sajaad-Music-debug-apk` artifact from the completed workflow.
5. Extract it and install `app-debug.apk` on your Android phone. You may need to allow installation from your browser or file manager.

## Build locally
Open this folder in Android Studio (recent version), let Gradle sync, then run:
`gradle :app:assembleDebug`

The APK is created at:
`app/build/outputs/apk/debug/app-debug.apk`

This is a debug APK, not a Play Store release. The app requests permission to read audio files and does not need network access for playback.
