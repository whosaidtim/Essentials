# AGENTS.md – Regeln für dieses Repo

Repo: private GitHub-Repo `whosaidtim/Essentials` für die persönliche Software-Sammlung „Essentials“. Hauptdatei ist `README.md`.

## README.md – Aufbau

1. Software-Liste (Programme, alphabetisch nach ABC sortieren)
2. Abschnitt „Fast Setup“ als H1-Überschrift
   - Darunter H2-Überschriften pro Kategorie (z. B. `PC`, `MacBook`, `Android` oder andere sinnvolle Kategorien)
   - Kategorien erst anlegen/befüllen, wenn dort wirklich Inhalte eingetragen werden

## Software-Aufzählungen: immer 2-Spalten-Design

**1 Programm = 1 Spalte**, das nächste Programm steht rechts daneben (also max. 2 Programme pro Zeile, alphabetisch von links nach rechts und oben nach unten gefüllt). In Markdown als Tabelle mit 2 Spalten umsetzen. Innerhalb jeder Zelle gilt diese Reihenfolge von oben nach unten:

1. Bild des Programms (z. B. Vorschaubild/Screenshot von der verlinkten Seite, idealerweise per Web-Recherche verifiziert) – **alle Bilder gleich groß** mit fester Breite `width="480"` per `<img>`-Tag einbetten und mit der Original-Bild-URL verlinken (`<a href="...">`), sodass ein Klick auf das Bild die große Vorschau öffnet
2. Programmname **fettgedruckt**, darunter eine kurze deutsche Kurzbeschreibung in normaler Schrift
3. Links zum Programm (Programm selbst, ggf. Docs / Installationshinweise / Download etc.)

Vorlage pro Zelle (in der Tabelle per `<br>` trennen):

```markdown
<a href="Bild-URL (große Vorschau)"><img src="Bild-URL" alt="Name des Programms" width="480"></a><br><br>**Name des Programms**<br>Kurzbeschreibung auf Deutsch in einem Satz, normale Schrift<br><br>**Webseite:**<br>[Linktext](URL)<br><br>**Download:**<br>[Linktext](URL)
```

- Jeder Link bekommt eine kurze **fettgedruckte Beschreibung von 1–3 Wörtern**, was das für ein Link ist (z. B. **Webseite:**, **Download:**, **Handbuch:**, **GitHub:**), gefolgt vom eigentlichen Link.
- Zwischen den Links (und zwischen Bild/Name/Beschreibung) immer **1 Zeile leer lassen** (per `<br><br>`), damit es übersichtlicher wirkt.
- Einträge alphabetisch (ABC) nach Programmname sortieren, Groß-/Kleinschreibung ignorieren: links oben beginnend, zeilenweise nach rechts, dann nächste Zeile.
- Keine erfundenen Links, Bilder oder Beschreibungen: nur eintragen, was der Nutzer vorgibt, bzw. was per Web-Recherche verifiziert wurde.

## Arbeitsweise

- Änderungen an `README.md` vornehmen, prüfen (Sortierung, Reihenfolge Bild → Name/Beschreibung → Links, 2 Spalten), committen und auf `main` pushen.
- Fehlendes (z. B. noch keine Programme/Kategorien genannt) nicht ausdenken, sondern beim Nutzer nachfragen oder als offen kennzeichnen.
