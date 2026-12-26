# ApnaGeet

An Android music player written in Java. A shared Firebase catalog stores song metadata and links. Android’s `MediaPlayer` streams audio from the selected link.

## How it works

| Source | Responsibility |
| --- | --- |
| [AddSong.java](app/src/main/java/com/roshtune/AddSong.java) | Collects the title, artist, audio URL and banner URL, then writes a song under `songs`. |
| [MainActivity2.java](app/src/main/java/com/roshtune/MainActivity2.java) | Reads the catalog and filters titles as the search text changes. |
| [MusicPlayer.java](app/src/main/java/com/roshtune/MusicPlayer.java) | Sets the audio source, manages playback and seeks through the track. |

## Local setup

Open the repository root in Android Studio with Android SDK 34 installed. Use a device or emulator running API 24 or later.

Register `com.roshtune` in an isolated Firebase project, configure Realtime Database with restricted rules and replace `app/google-services.json` locally. Use synthetic records and keep the replacement configuration out of commits.

Sync Gradle and run the `app` configuration. To build a debug APK from the root, use `./gradlew :app:assembleDebug` or `.\gradlew.bat :app:assembleDebug` on Windows.

## Walkthrough

Add a track you have permission to stream, using an accessible HTTPS audio file and cover image. Search for part of its title, open the result and seek forward. Clear the query to restore the catalog.

## Troubleshooting

If a song appears but cannot play, check that the audio URL returns playable media directly. The database entry and the audio file are separate resources.

## License

This project is licensed under the MIT License.
