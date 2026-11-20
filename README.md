# PawGuard Video-Labeler

Mit dem Video-Labeler schärfst du die Live-Labels einer Session am Video nach. Er besteht aus einer einzigen Datei (`video-labeler.html`), läuft im Browser auf dem Mac und lädt nichts hoch.

## Spuren (Schema v5)

| Taste | Spur | Inhalt |
|---|---|---|
| 1 | Verhalten | Immer genau ein Label, lückenlos: Liegen, Sitzen, Stehen, Kauern, Laufen, Fressen, Putzen … |
| 2 | Kopfbewegung | Kurze Ereignisse vom Anfang bis zum Ende einer Bewegung (Drehen links/rechts, Heben, Senken). Dazwischen bleibt die Spur leer. Wird nur hier gelabelt, nicht live. |
| 3 | Jagdphase | Nur innerhalb von „Jagdverhalten“ oder „Spielen“ |

Sessions mit dem alten Schema v4 werden beim Öffnen automatisch umgerechnet: Aus Haltung und Aktivität wird „Verhalten“. Aus jedem Wechsel der Kopfhaltung wird eine kurze Kopfbewegung, als unsicher markiert, damit du sie am Video prüfst.

## Nach einer Session

Einmalig vorab: das Daten-Repo klonen und Videos vom Hochladen ausschließen.

```
cd ~/Documents/Pawguard
git clone git@github.com:Pali98/data-collection-.git data-collection
cd data-collection
printf '*.mov\n*.mp4\n' >> .gitignore
git add .gitignore && git commit -m "Videos nicht hochladen" && git push
```

Dann nach jeder Session:

1. **Neue Daten holen:** im Ordner `data-collection` `git pull` ausführen.
2. **Video einsortieren:** `video.mov` in den passenden Ordner unter `data-collection/sessions/` legen. Er heißt genauso wie auf dem iPhone.
3. **Labeler öffnen:** `video-labeler.html` in Safari öffnen und den Session-Ordner ins Fenster ziehen.
4. **Synchronisieren:** Video an einer gut sichtbaren Bewegung anhalten (Sync-Tap, Sprung, Schütteln), „Sync-Punkt setzen“ klicken und den passenden Ausschlag in den Sensorkurven anklicken.
5. **Nachschärfen:** Spur für Spur. Mit `.` zur nächsten Grenze, mit ← → bildgenau zum richtigen Moment, mit `B` die Grenze dorthin setzen.
6. **Speichern** (⌘S): `<session>_labels_video.csv` und `<session>_video_sync.json` aus dem Download-Ordner in den Session-Ordner legen.
7. **Hochladen:** `git add sessions`, `git commit -m "Video-Labels <session>"`, `git push`. Lehnt GitHub ab, weil die App inzwischen etwas hochgeladen hat: erst `git pull`, dann nochmal `git push`.

Liegen beide Dateien im Session-Ordner, arbeitest du beim nächsten Öffnen an dieser Fassung weiter. Die Live-Labels in `labels.csv` bleiben unverändert. Ungespeicherte Änderungen sichert der Browser zusätzlich als Entwurf.

## Bedienung

| Taste | Funktion |
|---|---|
| Leertaste | Abspielen / Pause |
| ← → | 1 Bild zurück / vor (mit ⇧: 1 Sekunde) |
| `,` `.` | Vorige / nächste Grenze der aktiven Spur |
| `B` | Nächstgelegene Grenze auf den Playhead setzen |
| `S` | Segment am Playhead teilen |
| `U` | Segment als unsicher markieren |
| ⌫ | Segment löschen (linker Nachbar übernimmt) |
| 1 bis 3, ↑ ↓ | Spur wählen |
| `+` `−` `0` | Zoom rein / raus / ganze Session |
| ⌘Z, ⇧⌘Z | Rückgängig / Wiederholen |
| ⌘S | Speichern |

- **Verhalten und Jagdphase:** Klick auf ein Label benennt das Segment am Playhead um. Shift-Klick beginnt ab dem Playhead ein neues Segment.
- **Kopfbewegung:** Playhead an den Anfang der Bewegung, Label anklicken. Es entsteht eine Bewegung von 0,5 s, deren Ende du mit der Maus oder mit `B` anpasst. „Leer“ entfernt sie wieder.
- **Eigene Labels:** unten in der Liste der Verhaltens-Labels. Sie bleiben im Browser gespeichert und landen mit Titel in `video_sync.json`. In der App angelegte eigene Labels erscheinen automatisch.

## Gut zu wissen

- **Zeitbasis:** Alle Zeiten in `labels_video.csv` sind Sensorzeit, also `t_ms` aus `imu.csv`. Für das Training ordnest du die Labels direkt den IMU-Zeilen zu.
- **Format:** `labels_video.csv` hat dieselben Spalten wie `labels.csv` und enthält die Spuren `behavior`, `head_motion` und `hunt_phase`. Eigene Labels haben Keys mit `custom_`.
- **Bildschritt:** ← → springen um 1/30 Sekunde, passend zu den 30 Bildern pro Sekunde der App.
