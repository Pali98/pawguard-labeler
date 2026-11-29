# Arbeiten mit diesem Repo

**Was ist das?** Der Video-Labeler: eine einzelne Webseite (`index.html`), mit der Sessions nachträglich am Video gelabelt werden. Öffentlich gehostet über GitHub Pages: https://pali98.github.io/pawguard-labeler/

**Ist öffentlich okay?** Ja. Das Repo enthält nur Code, keine Daten. Die Seite verarbeitet Video und Sensordaten lokal im Browser und lädt nichts hoch.

## Gehört zu

| Repo | Rolle |
|---|---|
| [pawguard-collect](https://github.com/Pali98/pawguard-collect) | iOS-App + Firmware: nimmt Sessions auf, lädt sie hoch |
| [data-collection-](https://github.com/Pali98/data-collection-) | Daten + Hannas Pipeline: hier landen Sessions und Video-Labels |
| **pawguard-labeler** (dieses) | Nachlabeln am Video |
| Google Drive `PawGuard Videos` | Videos (zu groß für Git) |

## Labeln

Siehe [README.md](README.md), Abschnitt „Nach einer Session“. Kurz: Session-Ordner + Video aus Drive ins Fenster ziehen, labeln, ⌘S, die zwei Dateien in den Session-Ordner legen, in `data-collection-` committen und pushen.

## Am Labeler entwickeln

- Lokal testen: `index.html` direkt im Browser öffnen, kein Server nötig.
- Nach `git push` auf `main` ist die neue Version nach ca. 1 Minute unter dem Pages-Link live, für alle.
- **Exportformat nicht ohne Absprache ändern.** Dateinamen und Spalten von `<session>_labels_video.csv` und die Felder `review_status` / `labeler` in `<session>_video_sync.json` werden von Hannas Trainingsskript gelesen. Ändert sich das Format: `EXPORT_SCHEMA` hochzählen und Hanna Bescheid geben.
- Ändert sich das Label-Schema in der App, muss der Labeler mitziehen (`LabelSchema.swift` in pawguard-collect ↔ Schema-Verarbeitung hier).
