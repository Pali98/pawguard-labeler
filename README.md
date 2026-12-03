# PawGuard Video-Labeler

Mit dem Video-Labeler schärfst du die Live-Labels einer Session am Video nach. Er besteht aus einer einzigen Datei (`index.html`), läuft im Browser und lädt nichts hoch: Video und Daten bleiben auf deinem Rechner, auch wenn die Seite über GitHub Pages geöffnet wird.

## Spuren (Schema v6)

| Taste | Spur | Inhalt |
|---|---|---|
| 1 | Verhalten | Immer genau ein Label, lückenlos: Liegen, Sitzen, Stehen, Kauern, Laufen, Fressen, Putzen … |
| 2 | Kopfbewegung | Kurze Ereignisse vom Anfang bis zum Ende einer Bewegung (Drehen links/rechts, Heben, Senken, Kopfschütteln). Dazwischen bleibt die Spur leer. Wird nur hier gelabelt, nicht live. |
| 3 | Jagdphase | Nur innerhalb von „Jagdverhalten“ oder „Spielen“ |

Bei Videos im Hochformat steht das Video links über die volle Höhe, rechts kommen Zeitleiste, Labels und Vorschläge. Querformat-Videos behalten das klassische Layout.

Sessions mit dem alten Schema v4 werden beim Öffnen automatisch umgerechnet: Aus Haltung und Aktivität wird „Verhalten“. Aus jedem Wechsel der Kopfhaltung wird eine kurze Kopfbewegung, als unsicher markiert, damit du sie am Video prüfst.

**Öffnen:** https://pali98.github.io/pawguard-labeler/ (Safari oder Chrome). Beim ersten Öffnen fragt der Labeler nach deinem Namen. Er steht danach oben rechts (👤) und kommt beim Speichern als `labeler` in die Sync-Datei.

## Nach einer Session

1. **Neue Daten holen:** im Ordner `data-collection-` `git pull` ausführen.
2. **Video holen:** Das Video liegt in Google Drive unter `PawGuard Videos/<session-ordner>/`.
3. **Labeler öffnen** und den Session-Ordner aus `data-collection-/sessions/` **zusammen mit dem Video** ins Fenster ziehen (beide markieren, dann ziehen). Alternativ das Video vorher in den Session-Ordner legen; Videos werden von Git ignoriert.
4. **Synchronisieren:** Video an einer gut sichtbaren Bewegung anhalten (Sync-Tap, Sprung, Schütteln), „Sync-Punkt setzen“ klicken und den passenden Ausschlag in den Sensorkurven anklicken.
5. **Vorschläge prüfen:** Mit `N` von Vorschlag zu Vorschlag springen, mit ↩ übernehmen, mit `X` verwerfen (siehe unten).
6. **Nachschärfen:** Fenster anklicken und Label wählen. Grenzen mit ← → bildgenau suchen und mit `B` setzen. Einen neuen Abschnitt schneidest du mit `S` (Anfang) und `B` (Ende), siehe „Abschnitt schneiden“.
7. **Speichern** (⌘S): Sind noch Vorschläge offen, fragt der Labeler nach: „Später weitermachen“ speichert den Stand als „in Arbeit“, „Trotzdem abschließen“ als „fertig geprüft“. Danach `<session>_labels_video.csv` und `<session>_video_sync.json` aus dem Download-Ordner in den Session-Ordner legen.
8. **Hochladen:** im Ordner `data-collection-`: `git add sessions`, `git commit -m "Video-Labels <session> (<name>)"`, `git pull --rebase`, `git push`.

Die Dateinamen bitte nicht ändern: Hannas Trainingsskript (`backend/activity_model.py` in `data-collection-`) liest genau `<session>_labels_video.csv` und verwendet sie nur, wenn in `<session>_video_sync.json` `review_status: done` steht.

Liegen beide Dateien im Session-Ordner, arbeitest du beim nächsten Öffnen an dieser Fassung weiter. Die Live-Labels in `labels.csv` bleiben unverändert. Ungespeicherte Änderungen sichert der Browser zusätzlich als Entwurf.

## Automatische Vorarbeit

Beim ersten Öffnen einer Session rechnet der Labeler Vorschläge aus den Sensordaten aus:

- **Grenzvorschläge** (orange gestrichelt): Stellen, an denen sich Bewegungsstärke oder Lage des Halsbands deutlich ändern. ↩ verschiebt die nächstgelegene Grenze (bis 2 s entfernt) dorthin oder setzt eine neue. Bei einer neuen Grenze ist das neue Fenster direkt ausgewählt, du klickst nur noch das Label.
- **Kopfbewegungen** (gestrichelter Rahmen, Label „Unklar“): kurze Drehungen, während der Körper davor und danach ruhig ist. Label anklicken oder mit ↩ übernehmen, mit `X` verwerfen.
- Die **Empfindlichkeit** (niedrig, mittel, hoch) stellst du im Bereich „Vorschläge“ ein. „Neu berechnen“ ersetzt die offenen Grenzvorschläge.
- Oben rechts steht, wie viele Vorschläge noch offen sind. Ein Klick darauf springt zum nächsten.
- In `video_sync.json` steht der Prüfstatus (`review_status`: `in_progress` oder `done`) samt offenen Vorschlägen. **Für das Training nur Sessions mit `done` verwenden.** Beim Abschließen werden offene Grenzvorschläge verworfen und ungeprüfte Kopfbewegungen als unsicher markiert.

## Bedienung

| Taste | Funktion |
|---|---|
| Leertaste | Abspielen / Pause |
| ← → | 1 Bild zurück / vor (mit ⇧: 1 Sekunde) |
| `,` `.` | Vorige / nächste Grenze der aktiven Spur |
| `S` | Segment am Playhead teilen (Anfang eines Abschnitts) |
| `B` | Direkt nach `S`: Ende des Abschnitts am Playhead setzen. Sonst: nächstgelegene Grenze auf den Playhead setzen |
| `U` | Segment als unsicher markieren |
| ⌫ | Segment löschen (linker Nachbar übernimmt) |
| 1 bis 3, ↑ ↓ | Spur wählen |
| `+` `−` `0` | Zoom rein / raus / ganze Session |
| ⌘Z, ⇧⌘Z | Rückgängig / Wiederholen |
| ⌘S | Speichern |
| `N`, ⇧`N` | Nächster / voriger offener Vorschlag |
| ↩ | Vorschlag übernehmen |
| `X` | Vorschlag verwerfen |
| Esc | Auswahl aufheben |

- **Auswahl:** Ein Klick auf ein Fenster wählt es aus (blau umrandet). Ein Label-Klick gilt dann für das ganze ausgewählte Fenster, auch wenn der rote Strich inzwischen woanders steht. Ohne Auswahl gilt das Fenster am roten Strich. Shift-Klick auf ein Label beginnt ab dem roten Strich ein neues Fenster.
- **Kopfbewegung:** Wie bei Verhalten: Ein Label-Klick gilt für das ausgewählte Fenster bzw. das Fenster am roten Strich. Am genauesten schneidest du die Bewegung vorher mit `S` und `B` aus (siehe unten). Schnell geht es mit **Shift-Klick** auf ein Label: In einer Lücke entsteht am roten Strich eine Bewegung von 0,5 s, deren Ende du mit der Maus anpasst. „Leer“ entfernt eine Bewegung wieder.
- **Abschnitt schneiden (`S` + `B`):** So markierst du ein Stück, z. B. eine Kopfbewegung oder ein kurzes Verhalten:
  1. Playhead an den **Anfang** setzen und `S` drücken.
  2. Zum **Ende** spulen (Abspielen oder ← →) und `B` drücken.
  3. Der Abschnitt dazwischen ist jetzt ausgewählt (blau umrandet). Label anklicken, fertig.

  Der Anfang bleibt dabei stehen. Das funktioniert auch rückwärts: Spulst du nach `S` zurück, wird das Stück davor geschnitten. Machst du zwischen `S` und `B` etwas anderes (andere Änderung, Spurwechsel, ⌘Z), verhält sich `B` wieder normal und zieht die nächstgelegene Grenze.
- **Lange Lücken:** Klickst du in der Kopfbewegungs-Spur ohne Schnitt ein Label in eine lange Lücke (über 10 s), bekommt die ganze Lücke das Label. Der Labeler weist dich darauf hin, mit ⌘Z machst du es rückgängig.
- **Eigene Labels:** Jede Kategorie in allen drei Spuren hat ein `+`. Damit legst du dort ein eigenes Label an, z. B. „Ohren“ unter Putzen oder „Nicken“ bei den Kopfbewegungen. Eigene Labels bleiben im Browser gespeichert und landen mit Titel und Kategorie in `video_sync.json`. In der App angelegte eigene Labels erscheinen automatisch.

## Gut zu wissen

- **Zeitbasis:** Alle Zeiten in `labels_video.csv` sind Sensorzeit, also `t_ms` aus `imu.csv`. Für das Training ordnest du die Labels direkt den IMU-Zeilen zu.
- **Format:** `labels_video.csv` hat dieselben Spalten wie `labels.csv` und enthält die Spuren `behavior`, `head_motion` und `hunt_phase`. Eigene Labels haben Keys mit `custom_`, ihre Kategorie steht in `video_sync.json` unter `custom_labels`.
- **Kopfschütteln** (`head_shake`) ist nur der Kopf. Schüttelt sich die Katze am ganzen Körper, ist das „Schütteln“ in der Spur Verhalten.
- **Bildschritt:** ← → springen um 1/30 Sekunde, passend zu den 30 Bildern pro Sekunde der App.

## Änderungen

**03.12.2026**
- `S` + `B` schneidet jetzt einen Abschnitt: `B` setzt nach `S` das Ende, statt den gerade gesetzten Anfang zu verschieben. Vorher ging dabei der Anfang verloren und das Stück wurde zu groß.
- Kopfbewegung: Ein Label-Klick labelt das ausgewählte Fenster wie bei Verhalten und setzt keinen neuen Schnitt mehr am roten Strich. Die schnelle Bewegung von 0,5 s gibt es weiter per Shift-Klick.
