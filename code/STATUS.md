# and Status

**System:** BAHT Schiffszulassung (GeKonf SZUL)
**Last updated:** 2026-12-07

## Profil

Business Analyst, Profi, Deutsch, Du. and-Version: v2.5.0 (Tag).

## Ausschnitt (Slice)

Gesamte Schiffszulassung (UC-001 bis UC-012), zweiter Testlauf. Branch: and/slice-2-gesamt.

## Erzeugte Dateien (Reihenfolge des Imports)

| Nr. | Datei | Zeilen |
|---|---|---|
| 01 | 01_BaseClassificationType | 4 Dossiertypen, 3 Geschaeftsarten, 2 Registerkarten, 5 Fachdatenobjekttypen, 2 Verknuepfungsarten |
| 02 | 02_FachdatenKatalog | 9 Kataloge, 23 Katalogwerte |
| 03 | 03_FachdatenEigenschaft | 52 Fachdaten, 104 Verwendungen |
| 04 | 04_Prozess | 5 Vorlagen, 5 Prozesse, 15 Platzhalter, 51 Aktivitaeten, 51 Empfaenger |
| 05 | 05_Zuordnungen | 6 Geschaeftsartzuordnungen, 7 Prozessvorlagen |
| 06 | 06_Geschaeftsobjektvorlagen | 4 Dossiervorlagen, 4 Stammordnervorlagen |
| 07 | 07_Aktivierung | 4 Dossiertypzuordnungen (nur Administrator) |

Keine Gruppen und keine Komponentenkonfiguration (ENT-012, ENT-014).

## Warnungen und Entwicklungsbedarf

- FD-002: Pflichtfeld; FD-002 und FD-024: Validierung nur Absicht.
- FD-027, FD-028, FD-029, FD-041: Kopplung Objektzeiger und Stammdatenverknuepfung nicht konfigurierbar (ENT-007).
- FD-005, FD-007, FD-012, FD-013, FD-014, FD-016, FD-026, FD-042, FD-044: Objektzeiger ohne Stammdatenverknuepfung (gemaess Vorgabe).
- Weiterer Bedarf: naechtlicher Zeitgeber, Abendlauf SAP, Mailversand, Berechnung Rechnungsbetrag.

## Import-Stand

Offen. Voraussetzung: Ordnungsposition BAHT-9 existiert im Zielsystem.

## Next session

Tools aus and v2.5.0 auf den Branch legen, PR oeffnen, Dateien 01 bis 06 importieren, 07 durch den Administrator, Ergebnisse in IMPORT-LOG.md festhalten.
