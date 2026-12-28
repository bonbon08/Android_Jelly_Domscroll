# JellyReels

**Deutsch** | [English](README.en.md)

**Deine Jellyfin-Mediathek als endloser Reels-Feed – für Android und Linux.**

*English: JellyReels turns the unwatched movies and episodes on your own [Jellyfin](https://jellyfin.org/)
server into an endless vertical feed of short random clips. Built with Flutter for Android and Linux.
The UI is in German.*

JellyReels meldet sich an deinem Jellyfin-Server an und zeigt zufällige Ausschnitte aus Filmen und
Folgen, die du noch nicht gesehen hast. Weiterwischen, bis etwas dabei ist, das du ganz sehen willst.

## Funktionen

- **Zufällige Szenen:** 20 bis 60 Sekunden lange Clips, bei jedem Auftauchen eine andere Stelle.
  Zwei Clips hintereinander stammen möglichst nie aus derselben Serie oder demselben Film.
- **Sofort weiter:** Der vorherige und die nächsten zwei Clips werden im Voraus geladen.
- **Schleife:** Ein Clip wiederholt sich, bis du weiterwischst.
- **Originalformat:** Das Bild wird nicht beschnitten.
- **Doppelte Geschwindigkeit** per Knopf, gilt dann für alle Clips.
- **Teilen:** Schneidet den Clip als MP4 (H.264/AAC, höchstens 720p) heraus. Android öffnet das
  Teilen-Menü, unter Linux landet die Datei in `JellyReels` im Videos-Ordner.

## Bedienung

| Aktion | Touch / Maus | Tastatur |
|---|---|---|
| Nächster / vorheriger Clip | nach oben / unten wischen, Mausrad | Pfeil runter / hoch |
| Pause / weiter | auf das Bild tippen | – |
| Geschwindigkeit 1× / 2× | Tacho-Knopf rechts | – |
| Clip teilen | Teilen-Knopf rechts | – |
| Abmelden | Knopf oben rechts | – |

## Bauen und starten

Voraussetzungen: [Flutter](https://docs.flutter.dev/get-started/install) mit Dart ≥ 3.13.5 und ein
Jellyfin-Server.

- **Android:** Android-SDK, Gerät mit Android 7 (API 24) oder neuer
- **Linux:** die üblichen Flutter-Pakete für Linux-Desktop, `libmpv` für die Wiedergabe, `libsecret`
  für die gespeicherte Anmeldung, `json-glib` für das ffmpeg-Plugin und `ffmpeg` zum Teilen

```sh
git clone https://github.com/bonbon08/Android_Jelly_Domscroll.git
cd Android_Jelly_Domscroll
flutter pub get

flutter run -d linux            # unter Linux starten
flutter build linux --release
flutter build apk --release     # Android-APK
```

### Release-Signatur (Android)

Der Schlüssel liegt außerhalb des Projekts. Gradle liest `~/.config/jellyreels/key.properties`, ein
anderer Pfad geht über die Umgebungsvariable `JELLYREELS_KEY_PROPERTIES`:

```properties
storeFile=/pfad/zu/release.jks
storePassword=...
keyAlias=...
keyPassword=...
```

Fehlt die Datei, wird das Release mit dem Debug-Schlüssel signiert und Gradle gibt eine Warnung aus.

## Sicherheit

- Der Zugangs-Token liegt im sicheren Speicher des Systems (`flutter_secure_storage`). Das Passwort
  wird nicht gespeichert. Beim Abmelden wird der Token auch auf dem Server widerrufen.
- mpv und ffmpeg bekommen den Token nie zu sehen: Ein lokaler Proxy, der nur auf `127.0.0.1` lauscht,
  hängt ihn an die Anfragen an.
- Vor der Anmeldung per `http://` an einem Server außerhalb des lokalen Netzes warnt die App.

## Aufbau

```
lib/
  main.dart                     Start: gespeicherte Sitzung prüfen, dann Feed oder Anmeldung
  login/login_screen.dart       Anmeldung
  feed/feed_controller.dart     Warteschlange: Auswahl der Titel und Ausschnitte
  feed/feed_screen.dart         Vertikaler Feed, Wischen, Mausrad, Tasten
  feed/clip_player.dart         Vier feste Player, die Nachbar-Clips vorladen
  feed/reel_player.dart         Eine Seite im Feed: Bild, Knöpfe, Fortschritt
  jellyfin/jellyfin_client.dart Jellyfin-API: Anmelden, Abmelden, ungesehene Titel
  jellyfin/session_store.dart   Gespeicherte Sitzung
  jellyfin/stream_proxy.dart    Lokaler Proxy zwischen Player und Server
  share/clip_exporter.dart      Clip mit ffmpeg schneiden und teilen
```

Die Player werden einmal angelegt und wiederverwendet. Ein eigener Player pro Clip ließ unter Linux
gelegentlich das Bild einfrieren, während der Ton weiterlief.

## Hinweis

JellyReels ist ein unabhängiges Projekt und steht in keiner Verbindung zu Jellyfin.

## Lizenz

[GPL-3.0-or-later](LICENSE), © 2026 bonbon08. Die fertigen Apps enthalten ffmpeg in der GPL-Variante
(über `ffmpeg_kit_flutter_new_https_gpl`).
