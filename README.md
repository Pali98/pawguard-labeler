# PawGuard Video-Labeler

Mit dem Video-Labeler schärfst du die Live-Labels einer Session am Video nach. Er besteht aus einer einzigen Datei (`video-labeler.html`), läuft im Browser auf dem Mac und lädt nichts hoch.

## Starten

1. Den Session-Ordner vom iPhone holen: Dateien-App, *Auf meinem iPhone → PawGuardLabeler → Sessions*, Ordner öffnen, alle Dateien auswählen, per AirDrop an den Mac.
2. `video-labeler.html` per Doppelklick öffnen, am besten in Safari (das iPhone-Video ist HEVC).
3. Den Session-Ordner ins Fenster ziehen.

## Ablauf

1. **Synchronisieren:** Das Video ist über den Videostart aus der App schon grob ausgerichtet. Für den Feinabgleich hältst du das Video an einer gut sichtbaren Stelle an (Tap ans Halsband, Sprung, Schütteln), klickst „Sync-Punkt setzen“ und dann den passenden Ausschlag in den Sensorkurven.
2. **Nachschärfen:** Spur wählen (Tasten 1 bis 4), mit `.` zur nächsten Grenze springen, mit ← → bildgenau auf den richtigen Moment gehen und mit `B` die Grenze dorthin setzen. Grenzen lassen sich auch mit der Maus ziehen.
3. **Speichern** (⌘S): Es entstehen zwei Dateien im Download-Ordner, die du in den Session-Ordner legst:
   - `<session>_labels_video.csv`: die korrigierten Labels, gleiches Format wie `labels.csv`
   - `<session>_video_sync.json`: der Versatz zwischen Video und Sensordaten

Liegen beide Dateien im Session-Ordner, arbeitest du beim nächsten Öffnen an dieser Fassung weiter. Die Live-Labels in `labels.csv` bleiben unverändert, so lässt sich später vergleichen, wie genau das Live-Labeling war. Ungespeicherte Änderungen sichert der Browser zusätzlich als Entwurf.

## Tastenkürzel

| Taste | Funktion |
|---|---|
| Leertaste | Abspielen / Pause |
| ← → | 1 Bild zurück / vor (mit ⇧: 1 Sekunde) |
| `,` `.` | Vorige / nächste Grenze der aktiven Spur |
| `B` | Nächstgelegene Grenze auf den Playhead setzen |
| `S` | Segment am Playhead teilen |
| `U` | Segment als unsicher markieren |
| ⌫ | Segment löschen (linker Nachbar übernimmt) |
| 1 bis 4, ↑ ↓ | Spur wählen |
| `+` `−` `0` | Zoom rein / raus / ganze Session |
| ⌘Z, ⇧⌘Z | Rückgängig / Wiederholen |

Ein Klick auf ein Label benennt das Segment am Playhead um. Mit Shift-Klick beginnt ab dem Playhead ein neues Segment mit diesem Label.

## Gut zu wissen

- **Zeitbasis:** Alle Zeiten in `labels_video.csv` sind Sensorzeit, also `t_ms` aus `imu.csv`. Für das Training ordnest du die Labels direkt den IMU-Zeilen zu.
- **Jagdphasen** gehören in eine Sequenz mit der Aktivität „Jagdverhalten“ oder „Spielen“. Eine neue Phase endet automatisch mit dieser Sequenz. Die `hunt_id` wird beim Speichern vergeben.
- **Bildschritt:** ← → springen um 1/30 Sekunde. Das passt zu den 30 Bildern pro Sekunde der App.
- **Ältere Sessions** (Schema v2 und v3) mit der Spur „Verhalten“ lassen sich ebenfalls öffnen.
