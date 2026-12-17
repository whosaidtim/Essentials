# AGENTS.md – Regeln für dieses Repo

Repo: private GitHub-Repo `whosaidtim/Essentials` für die persönliche Software-Sammlung „Essentials“. Hauptdatei ist `README.md`.

## README.md – Aufbau

1. Software-Liste (Programme, alphabetisch nach ABC sortieren)
2. „Fast Setup“ in eigener Datei `FASTSETUP.md` (mit H1-Überschrift „Fast Setup“)
   - In der `README.md` oben direkt unter dem Titel als auffällige H2-Überschrift `## ⚡ [Fast Setup](FASTSETUP.md)` verlinken (nicht als unauffälligen Fließtext-Link), nicht als Abschnitt in der README führen. Kein weiterer Einleitungstext unter dem Titel.
   - In der `FASTSETUP.md` oben zurück zur `README.md` verlinken (`[← Zurück zu Essentials](README.md)`)
   - Darunter H2-Überschriften pro Kategorie (z. B. `PC`, `MacBook`, `Android` oder andere sinnvolle Kategorien)
   - Kategorien erst anlegen/befüllen, wenn dort wirklich Inhalte eingetragen werden

## Software-Aufzählungen: immer 1-Spalten-Design

Programme **nicht** als Tabelle schreiben (weder Link-Spalte noch ein Programm pro Spalte), sondern vertikal untereinander in einer Spalte, in dieser Reihenfolge:

1. Bild des Programms (normalen, unveränderten Vorschaubild/Screenshot von der verlinkten Seite verwenden, per Web-Recherche verifiziert – **kein Zuschneiden, keine Letterbox, keine Bearbeitung**, einfach das Originalbild einbetten)
2. Programmname **fettgedruckt**, darunter eine kurze deutsche Kurzbeschreibung in normaler Schrift
3. Links zum Programm (Programm selbst, ggf. Docs / Installationshinweise / Download etc.)

Vorlage pro Programm:

```markdown
<img src="Bild-URL" alt="Name des Programms" width="480">

**Name des Programms**
Kurzbeschreibung auf Deutsch in einem Satz, normale Schrift

**Webseite:**
[Linktext](URL)

**Download:**
[Linktext](URL)

---
```

- **Bilder nur in der Breite identisch machen:** Alle Bilder mit fester Breite `width="480"` einbetten, **ohne Höhenangabe** – das Seitenverhältnis und der komplette Bildinhalt bleiben unverändert (unterschiedliche Höhen sind dabei in Ordnung).
- Jeder Link bekommt eine kurze **fettgedruckte Beschreibung von 1–3 Wörtern**, was das für ein Link ist (z. B. **Webseite:**, **Download:**, **Handbuch:**, **GitHub:**), gefolgt vom eigentlichen Link in der nächsten Zeile.
- Zwischen den Links immer **1 Zeile leer lassen**, damit es übersichtlicher wirkt.
- Nach jedem Programm eine Trennlinie (`---`) setzen, damit die Einträge klar getrennt sind.
- Einträge alphabetisch (ABC) nach Programmname sortieren, Groß-/Kleinschreibung ignorieren.
- Keine erfundenen Links, Bilder oder Beschreibungen: nur eintragen, was der Nutzer vorgibt, bzw. was per Web-Recherche verifiziert wurde.

## Arbeitsweise

- Änderungen an `README.md` vornehmen, prüfen (Sortierung, Reihenfolge Bild → Name/Beschreibung → Links), committen und auf `main` pushen.
- Fehlendes (z. B. noch keine Programme/Kategorien genannt) nicht ausdenken, sondern beim Nutzer nachfragen oder als offen kennzeichnen.
