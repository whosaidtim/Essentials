# AGENTS.md – Regeln für dieses Repo

Repo: öffentliches GitHub-Repo `whosaidtim/Essentials` für die persönliche Software-Sammlung „Essentials“. Hauptdatei ist `README.md`.

## README.md – Aufbau

1. `README.md` hat nur die H1-Überschrift „Essentials“ (kein weiterer Einleitungstext darunter, keine „Programme“-Überschrift)
2. „Fast Setup“ in eigener Datei `FASTSETUP.md` (mit H1-Überschrift „Fast Setup“)
   - In der `README.md` direkt unter dem H1-Titel und direkt über der Programm-Tabelle verlinken – **nicht als Überschrift** (H2 erzeugt eine hässliche Unterstreichungslinie), sondern als fettgedruckter Absatz: `<p>⚡ <a href="FASTSETUP.md"><strong>Fast Setup</strong></a></p>`, danach **1 Zeile Abstand** (eine Leerzeile) zur Tabelle. Nicht als Abschnitt in der README führen. (Hinweis: GitHub entfernt Größenangaben wie `<big>`/`font-size` beim Rendern – geprüft per Markdown-API; ein Absatz lässt sich auf GitHub daher nicht größer machen, nur fett.)
   - In der `FASTSETUP.md` oben zurück zur `README.md` verlinken (`[← Zurück zu Essentials](README.md)`)
   - Darunter H2-Überschriften pro Kategorie (z. B. `PC`, `MacBook`, `Android` oder andere sinnvolle Kategorien) – Einträge dort in **identischer Tabellenformatierung wie in der `README.md`** (Bild links, Inhalt rechts, `valign="top"`)
   - Kategorien erst anlegen/befüllen, wenn dort wirklich Inhalte eingetragen werden

## Software-Aufzählungen: Tabelle, Bild links / Inhalt rechts

Programme als **Tabelle mit 2 Spalten** schreiben (ein Programm pro Tabellenzeile, alphabetisch von oben nach unten) – keine freien Blöcke nur mit Trennlinie (`---`). Die Tabelle als HTML-`<table>` schreiben, damit beide Zellen per `valign="top"` **oben ausgerichtet** sind (die rechte Spalte mit Name/Beschreibung/Links steht oben, nicht mittig). Pro Zeile:

- **Linke Spalte (Bild, halbe Breite):** Vorschaubild/Screenshot des Programms von der verlinkten Seite (per Web-Recherche verifiziert – **kein Zuschneiden, keine Letterbox**, der komplette Bildinhalt bleibt erhalten), mit leichtem **Border Radius** (abgerundeten Ecken) versehen und mit `width="100%"` eingebettet, sodass es die halbe Tabellenbreite füllt. Da GitHub `border-radius` im `style`-Attribut entfernt (per Markdown-API geprüft), die Abrundung direkt in der Bilddatei machen: Bild lokal laden, Ecken mit leichtem Radius (ca. 1–2 % der Bildbreite) transparent machen und als `assets/<programm>-rounded.png` im Repo speichern und von dort einbetten.
- **Rechte Spalte (Inhalt):** Programmname **fettgedruckt**, darunter eine kurze deutsche Kurzbeschreibung in normaler Schrift, danach die Links zum Programm (Programm selbst, ggf. Docs / Installationshinweise / Download etc.) – per `<br>` trennen.

Vorlage pro Tabellenzeile:

```html
<table>
  <tr>
    <th>Bild</th>
    <th>Programm</th>
  </tr>
  <tr>
    <td valign="top" width="50%"><img src="assets/name-des-programms-rounded.png" alt="Name des Programms" width="100%"></td>
    <td valign="top" width="50%"><strong>Name des Programms</strong><br>Kurzbeschreibung auf Deutsch in einem Satz, normale Schrift<br><br><strong>Webseite:</strong><br><a href="URL">Linktext</a><br><br><strong>Download:</strong><br><a href="URL">Linktext</a></td>
  </tr>
</table>
```

- **Bilder unverändert lassen:** Keine feste Höhe angeben – das Seitenverhältnis und der komplette Bildinhalt bleiben erhalten (unterschiedliche Höhen je Programm sind dabei in Ordnung). Die Breite kommt aus der halben Tabellenspalte (`width="100%"` in der linken Spalte).
- Jeder Link bekommt eine kurze **fettgedruckte Beschreibung von 1–3 Wörtern**, was das für ein Link ist (z. B. **Webseite:**, **Download:**, **Handbuch:**, **GitHub:**), gefolgt vom eigentlichen Link.
- Zwischen den Links (und zwischen Bild/Name/Beschreibung) immer **1 Zeile leer lassen** (per `<br><br>`), damit es übersichtlicher wirkt.
- Einträge alphabetisch (ABC) nach Programmname sortieren, Groß-/Kleinschreibung ignorieren: von oben nach unten.
- Keine erfundenen Links, Bilder oder Beschreibungen: nur eintragen, was der Nutzer vorgibt, bzw. was per Web-Recherche verifiziert wurde.

## Arbeitsweise

- Änderungen an `README.md` vornehmen, prüfen (Sortierung, Bild links / Name+Beschreibung+Links rechts), committen und auf `main` pushen.
- Commit-Nachrichten immer mit echten Umlauten schreiben (ä, ö, ü, ß – nicht ae/oe/ue/ss), z. B. „Zurück zu …“, „Überschrift“, „größer“.
- Fehlendes (z. B. noch keine Programme/Kategorien genannt) nicht ausdenken, sondern beim Nutzer nachfragen oder als offen kennzeichnen.
