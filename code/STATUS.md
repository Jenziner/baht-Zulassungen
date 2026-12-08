# an-machinator Status

**System:** BAHT Schiffszulassung (GeKonf SZUL)
**Last updated:** 2026-12-07

## Profil

Business Analyst, Profi, Deutsch, Du. an-machinator-Version: v2.6.0 (Tag).

## Ausschnitt (Slice)

Gesamte Schiffszulassung (UC-001 bis UC-012), zweiter Testlauf. PR #23 (Tools, Action, code/) gemergt; Import-Log in an-machinator/slice-2-importlog.

## Erzeugte Dateien (Reihenfolge des Imports)

| Nr. | Datei | Zeilen | Import |
|---|---|---|---|
| 01 | 01_BaseClassificationType | 4 Dossiertypen, 3 Geschaeftsarten, 2 Registerkarten, 5 Fachdatenobjekttypen, 2 Verknuepfungsarten | OK |
| 02 | 02_FachdatenKatalog | 9 Kataloge, 23 Katalogwerte | OK |
| 03 | 03_FachdatenEigenschaft | 52 Fachdaten, 104 Verwendungen | OK |
| 04 | 04_Prozess | 5 Vorlagen, 5 Prozesse, 15 Platzhalter, 51 Aktivitaeten, 51 Empfaenger | OK |
| 05 | 05_Zuordnungen | 6 Geschaeftsartzuordnungen, 7 Prozessvorlagen | OK |
| 06 | 06_Geschaeftsobjektvorlagen | 4 Dossiervorlagen, 4 Stammordnervorlagen | OK |
| 07 | 07_Aktivierung | 4 Dossiertypzuordnungen | OK (Administrator) |

Keine Gruppen und keine Komponentenkonfiguration (ENT-012, ENT-014).

## Import-Stand

Alle 7 Dateien am 2026-12-07 ohne Fehler und ohne Warnung importiert (siehe IMPORT-LOG.md). Die GeKonf SZUL gilt als Version 1 und kann in die Produktion.

## Entwicklungsbedarf (nicht konfigurierbar)

- FD-027, FD-028, FD-029, FD-041: Kopplung Objektzeiger und Stammdatenverknuepfung (ENT-007); Verknuepfung wird von Hand angelegt.
- Naechtlicher Zeitgeber (UC-010), Abendlauf SAP (FD-039), automatischer Mailversand, Berechnung des Rechnungsbetrags.
- Validierungen (FD-002, FD-024) nur als Absicht.

## Next session

Keine. Weiterentwicklung der Werkzeuge beginnt bei scriba, fliesst in an-mensor ein und wird mit an-machinator umgesetzt; sie ist nicht Teil der GeKonf SZUL.
