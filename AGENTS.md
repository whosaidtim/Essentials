# AGENTS.md – Regeln für dieses Repo

Repo: private GitHub-Repo `whosaidtim/Essentials` für die persönliche Software-Sammlung „Essentials“. Hauptdatei ist `README.md`.

## README.md – Aufbau

1. Software-Liste (Programme, alphabetisch nach ABC sortieren)
2. Abschnitt „Fast Setup“ als H1-Überschrift
   - Darunter H2-Überschriften pro Kategorie (z. B. `PC`, `MacBook`, `Android` oder andere sinnvolle Kategorien)
   - Kategorien erst anlegen/befüllen, wenn dort wirklich Inhalte eingetragen werden

## Software-Aufzählungen: immer 2-Spalten-Design

**1 Programm = 1 Spalte**, das nächste Programm steht rechts daneben (also max. 2 Programme pro Zeile, alphabetisch von links nach rechts und oben nach unten gefüllt). In Markdown als Tabelle mit 2 Spalten umsetzen. Innerhalb jeder Zelle gilt diese Reihenfolge von oben nach unten:

1. Bild des Programms (z. B. Vorschaubild/Screenshot von der verlinkten Seite, per Web-Recherche verifiziert) – **alle Bilder exakt gleich groß, aber NICHT zuschneiden** (kein Inhalt darf abgeschnitten werden): Quellbild komplett und unverändert auf eine 480×270-px-Fläche (16:9) einpassen („Letterbox“: Bild proportional einpassen, übrige Fläche mit verwischtem, abgedunkeltem Hintergrund aus demselben Bild füllen), als `assets/<programm>-thumb.png` speichern; für die Großansicht dieselbe Letterbox mit 1200×675 px als `assets/<programm>-large.png`. Im `<img>`-Tag `width="480" height="270"` setzen und per `<a href="assets/<programm>-large.png">` verlinken, sodass ein Klick die große Vorschau öffnet. (Nur gleiche Breite setzen reicht nicht – unterschiedliche Seitenverhältnisse machen die Vorschauen sonst verschieden hoch; Zuschneiden ist falsch, weil Bildinhalte verloren gehen.)
2. Programmname **fettgedruckt**, darunter eine kurze deutsche Kurzbeschreibung in normaler Schrift
3. Links zum Programm (Programm selbst, ggf. Docs / Installationshinweise / Download etc.)

Vorlage pro Zelle (in der Tabelle per `<br>` trennen):

```markdown
<a href="assets/name-des-programms-large.png"><img src="assets/name-des-programms-thumb.png" alt="Name des Programms" width="480" height="270"></a><br><br>**Name des Programms**<br>Kurzbeschreibung auf Deutsch in einem Satz, normale Schrift<br><br>**Webseite:**<br>[Linktext](URL)<br><br>**Download:**<br>[Linktext](URL)
```

- Jeder Link bekommt eine kurze **fettgedruckte Beschreibung von 1–3 Wörtern**, was das für ein Link ist (z. B. **Webseite:**, **Download:**, **Handbuch:**, **GitHub:**), gefolgt vom eigentlichen Link.
- Zwischen den Links (und zwischen Bild/Name/Beschreibung) immer **1 Zeile leer lassen** (per `<br><br>`), damit es übersichtlicher wirkt.
- Einträge alphabetisch (ABC) nach Programmname sortieren, Groß-/Kleinschreibung ignorieren: links oben beginnend, zeilenweise nach rechts, dann nächste Zeile.
- Keine erfundenen Links, Bilder oder Beschreibungen: nur eintragen, was der Nutzer vorgibt, bzw. was per Web-Recherche verifiziert wurde.

## Arbeitsweise

- Änderungen an `README.md` vornehmen, prüfen (Sortierung, Reihenfolge Bild → Name/Beschreibung → Links, 2 Spalten), committen und auf `main` pushen.
- Fehlendes (z. B. noch keine Programme/Kategorien genannt) nicht ausdenken, sondern beim Nutzer nachfragen oder als offen kennzeichnen.
