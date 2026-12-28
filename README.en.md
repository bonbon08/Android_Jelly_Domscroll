# JellyReels

[Deutsch](README.md) | **English**

**Your Jellyfin library as an endless reels feed, for Android and Linux.**

JellyReels signs in to your own [Jellyfin](https://jellyfin.org/) server and shows random clips from
movies and episodes you have not watched yet. Keep swiping until you find something you want to watch
in full. The app is built with Flutter; its interface is in German.

## Features

- **Random scenes:** clips of 20 to 60 seconds, from a different position each time a title appears.
  Two clips in a row avoid coming from the same series or movie where possible.
- **No waiting:** the previous clip and the next two are loaded in advance.
- **Loop:** a clip repeats until you swipe on.
- **Original aspect ratio:** the picture is not cropped.
- **Double speed** at the press of a button, applied to all clips.
- **Sharing:** cuts out the clip as MP4 (H.264/AAC, up to 720p). Android opens the share menu; on Linux
  the file is saved to `JellyReels` in your videos folder.

## Controls

| Action | Touch / mouse | Keyboard |
|---|---|---|
| Next / previous clip | swipe up / down, mouse wheel | Down / Up arrow |
| Pause / resume | tap the picture | – |
| Speed 1× / 2× | speedometer button on the right | – |
| Share clip | share button on the right | – |
| Sign out | button at the top right | – |

## Build and run

Requirements: [Flutter](https://docs.flutter.dev/get-started/install) with Dart ≥ 3.13.5 and a Jellyfin server.

- **Android:** Android SDK, device with Android 7 (API 24) or newer
- **Linux:** the usual Flutter packages for Linux desktop, `libmpv` for playback, `libsecret` for the
  stored login, `json-glib` for the ffmpeg plugin, and `ffmpeg` for sharing

```sh
git clone https://github.com/bonbon08/Android_Jelly_Domscroll.git
cd Android_Jelly_Domscroll
flutter pub get

flutter run -d linux            # run on Linux
flutter build linux --release
flutter build apk --release     # Android APK
```

### Release signing (Android)

The key is kept outside the project. Gradle reads `~/.config/jellyreels/key.properties`; set the
environment variable `JELLYREELS_KEY_PROPERTIES` to use another path:

```properties
storeFile=/path/to/release.jks
storePassword=...
keyAlias=...
keyPassword=...
```

If the file is missing, the release is signed with the debug key and Gradle prints a warning.

## Security

- The access token is kept in the system's secure storage (`flutter_secure_storage`). The password is
  not stored. Signing out also revokes the token on the server.
- mpv and ffmpeg never see the token: a local proxy that only listens on `127.0.0.1` adds it to requests.
- The app warns you before signing in over `http://` to a server outside the local network.

## Structure

```
lib/
  main.dart                     start: check the stored session, then feed or login
  login/login_screen.dart       login
  feed/feed_controller.dart     queue: picks titles and clip positions
  feed/feed_screen.dart         vertical feed, swiping, mouse wheel, keys
  feed/clip_player.dart         four fixed players that preload neighbouring clips
  feed/reel_player.dart         one page in the feed: picture, buttons, progress
  jellyfin/jellyfin_client.dart Jellyfin API: sign in, sign out, unwatched titles
  jellyfin/session_store.dart   stored session
  jellyfin/stream_proxy.dart    local proxy between player and server
  share/clip_exporter.dart      cut a clip with ffmpeg and share it
```

The players are created once and reused. With one player per clip, the picture occasionally froze on
Linux while the sound kept playing.

## Disclaimer

JellyReels is an independent project and is not affiliated with Jellyfin.

## License

[GPL-3.0-or-later](LICENSE), © 2026 bonbon08. The built apps contain the GPL variant of ffmpeg
(via `ffmpeg_kit_flutter_new_https_gpl`).
