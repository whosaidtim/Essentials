# AGENTS.md – Regeln für dieses Repo

Repo: private GitHub-Repo `whosaidtim/Essentials` für die persönliche Software-Sammlung „Essentials“. Hauptdatei ist `README.md`.

## README.md – Aufbau

1. Software-Liste (Programme, alphabetisch nach ABC sortieren)
2. „Fast Setup“ in eigener Datei `FASTSETUP.md` (mit H1-Überschrift „Fast Setup“)
   - In der `README.md` oben direkt unter dem Titel als auffällige H2-Überschrift verlinken: `## ⚡ <a href="FASTSETUP.md" style="text-decoration:none;color:inherit">Fast Setup</a>` (kein unterstrichener Fließtext-Link, Abstand zu Titel und Programm-Überschrift lassen), nicht als Abschnitt in der README führen. Kein weiterer Einleitungstext unter dem Titel.
   - In der `FASTSETUP.md` oben zurück zur `README.md` verlinken (`[← Zurück zu Essentials](README.md)`)
   - Darunter H2-Überschriften pro Kategorie (z. B. `PC`, `MacBook`, `Android` oder andere sinnvolle Kategorien)
   - Kategorien erst anlegen/befüllen, wenn dort wirklich Inhalte eingetragen werden

## Software-Aufzählungen: immer 1-spaltige Tabelle

Programme als **Tabelle mit genau 1 Spalte** schreiben (ein Programm pro Tabellenzeile, alphabetisch von oben nach unten) – keine freien Blöcke nur mit Trennlinie (`---`) und keine mehrspaltigen Tabellen. Innerhalb jeder Zelle gilt diese Reihenfolge von oben nach unten (per `<br>` trennen):

1. Bild des Programms (normalen, unveränderten Vorschaubild/Screenshot von der verlinkten Seite verwenden, per Web-Recherche verifiziert – **kein Zuschneiden, keine Letterbox, keine Bearbeitung**, einfach das Originalbild einbetten)
2. Programmname **fettgedruckt**, darunter eine kurze deutsche Kurzbeschreibung in normaler Schrift
3. Links zum Programm (Programm selbst, ggf. Docs / Installationshinweise / Download etc.)

Vorlage pro Tabellenzeile:

```markdown
| Programm |
| --- |
| <img src="Bild-URL" alt="Name des Programms" width="480"><br><br>**Name des Programms**<br>Kurzbeschreibung auf Deutsch in einem Satz, normale Schrift<br><br>**Webseite:**<br>[Linktext](URL)<br><br>**Download:**<br>[Linktext](URL) |
```

- **Bilder nur in der Breite identisch machen:** Alle Bilder mit fester Breite `width="480"` einbetten, **ohne Höhenangabe** – das Seitenverhältnis und der komplette Bildinhalt bleiben unverändert (unterschiedliche Höhen sind dabei in Ordnung).
- Jeder Link bekommt eine kurze **fettgedruckte Beschreibung von 1–3 Wörtern**, was das für ein Link ist (z. B. **Webseite:**, **Download:**, **Handbuch:**, **GitHub:**), gefolgt vom eigentlichen Link.
- Zwischen den Links (und zwischen Bild/Name/Beschreibung) immer **1 Zeile leer lassen** (per `<br><br>`), damit es übersichtlicher wirkt.
- Einträge alphabetisch (ABC) nach Programmname sortieren, Groß-/Kleinschreibung ignorieren: von oben nach unten.
- Keine erfundenen Links, Bilder oder Beschreibungen: nur eintragen, was der Nutzer vorgibt, bzw. was per Web-Recherche verifiziert wurde.

## Arbeitsweise

- Änderungen an `README.md` vornehmen, prüfen (Sortierung, Reihenfolge Bild → Name/Beschreibung → Links, 1-spaltige Tabelle), committen und auf `main` pushen.
- Fehlendes (z. B. noch keine Programme/Kategorien genannt) nicht ausdenken, sondern beim Nutzer nachfragen oder als offen kennzeichnen.
