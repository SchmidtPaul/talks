# talks

Vortragsfolien von Paul Schmidt, ausgeliefert über GitHub Pages unter
<https://schmidtpaul.github.io/talks/>. Die Übersicht mit Links steht auf der
Startseite <https://schmidtpaul.github.io/#talks>; die Wurzel dieses Repos leitet
dorthin weiter.

## Aufbau

Ein Ordner je Vortrag, `JJJJ-kurzname/`:

- `index.html` - Online-Fassung (Quarto-reveal.js-Präsentation, mit `img/`,
  `media/`, `index_files/` und CSS daneben), erreichbar als
  `schmidtpaul.github.io/talks/JJJJ-kurzname/`

| Ordner | Vortrag | Anlass |
|---|---|---|
| `2026-versuchsserien-zweistufig/` | Erst einzeln, dann gemeinsam: Versuchsserien zweistufig auswerten | OFE-Workshop 2026, HfWU Nürtingen |
| `2026-wiederholung-randomisation/` | Wiederholung und Randomisation – warum beide zusammengehören | OFE-Workshop 2026, HfWU Nürtingen |
| `2025-wiederholungen-feldversuche/` | Wiederholungen in landwirtschaftlichen Feldversuchen – Bedeutung und Definition | OFE-Workshop 2025, LWK Niedersachsen |

Hier liegen nur gerenderte Folien (bewusst keine PDFs), keine Quellen (`.qmd`, Skripte, Notizen).
Die Quellen bleiben in den privaten Arbeitsordnern bzw. -repos. Der Vortrag von 2025
lag früher im eigenen Repo `vortrag_wdh`; die alte Adresse
<https://schmidtpaul.github.io/vortrag_wdh/> leitet hierher weiter.

## Neuen Vortrag ergänzen

1. Ordner `JJJJ-kurzname/` anlegen, gerenderte Präsentation hineinkopieren,
   Haupt-HTML in `index.html` umbenennen.
   Sprechernotizen (`<aside class="notes">`) und alle Kommentare in den
   eigenen CSS-Dateien (`/* … */`) entfernen.
   Videos fürs Netz vorbereiten:
   - MP4 verlustfrei auf Faststart umschreiben, sonst startet die Wiedergabe online
     verzögert: `ffmpeg -i in.mp4 -map 0 -c copy -movflags +faststart out.mp4`
   - in `index.html` `<video src=` durch `<video data-src=` ersetzen; dann lädt
     reveal.js ein Video erst, wenn seine Folie nahe ist, statt alle beim Öffnen.
2. Eintrag im Abschnitt „Talks“ in `index.qmd` des Repos `Schmidtpaul.github.io`.
3. Wo der Vortrag sonst gelistet ist (z. B. `ag-lvw`), nur hierher verlinken,
   keine Kopie ablegen.

## Prüfung vor dem Commit

`.githooks/pre-commit` prüft die gestagte Fassung (nicht die Arbeitskopie) auf
Sprechernotizen, `<video src=`, Kommentare in eigenen CSS-Dateien, MP4 ohne
Faststart und Quell- oder Werkstattdateien (`.qmd`, Skripte, `.claude/`, `tmp/`).
Einmal je Klon aktivieren:

```
git config core.hooksPath .githooks
```

Den ganzen Bestand prüfen: `python .githooks/pre-commit --all`.

Pages: Branch `main`, Ordner `/` (`.nojekyll` liegt in der Wurzel).
