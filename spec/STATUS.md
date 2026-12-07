# ActaNova-Spezifikation Status

**System:** BAHT Schiffszulassung (GeKonf SZUL)
**Last updated:** 2026-12-07

## Profil und Sprache

| Punkt | Festlegung |
|---|---|
| Gesprächspartner (Rolle) | Business Analyst |
| Niveau | Profi |
| Gesprächssprache / Dokumentsprache | Deutsch / Deutsch (Bezeichnungen: de, fr) |
| Anrede | Du |
| Freigabe | Benutzer (Business Analyst) |
| ans-Version | v2.5.0 |
| ucg-Version der UC-Doku | main@5a1fa93 (UC-001 bis UC-012, alle Approved am 2026-12-02) |

## Ausschnitt (Durchstich)

Gesamte Schiffszulassung (UC-001 bis UC-012), zweiter Testlauf des KI-Vorgehens mit bewusst vielen Objekten. Arbeit in Teil-Chats (Schätzung 35 bis 45 Nachrichten); Entscheid über die Aufteilung an der Verzweigung nach Runde 3. Runde 0 gemergt (PR 15), Runde 1 (Register) entschieden.

## Entscheidungen

| ID | Thema | Status | Entschieden am |
|---|---|---|---|
| ENT-001 | Eigner und Inspektor als eine Person | Entschieden | 2026-12-07 |
| ENT-002 | Zulassung als Fachdaten am Schiff | Entschieden | 2026-12-07 |
| ENT-003 | Zulassungsnummer als eigener Typ | Entschieden | 2026-12-07 |
| ENT-004 | See, Hafen und Anlegestelle | Entschieden | 2026-12-07 |

## Rückfragen

Siehe `rueckfragen.md`. Offene: 0 (RF-001 und RF-002 beantwortet)

## Typen

| ID | Art | Typ-Kürzel | Entscheid | Bereit für and |
|---|---|---|---|---|
| FDOT-001 | Fachdatenobjekttyp | Person | ENT-001 | nein (Fachdaten folgen in Runde 4) |
| FDOT-002 | Fachdatenobjekttyp | Schiff | ENT-002 | nein (Fachdaten folgen in Runde 4) |
| FDOT-003 | Fachdatenobjekttyp | Zulassungsnummer | ENT-003 | nein (Fachdaten folgen in Runde 4) |
| FDOT-004 | Fachdatenobjekttyp | See | ENT-004 | nein (Fachdaten folgen in Runde 4) |
| FDOT-005 | Fachdatenobjekttyp | Hafen | ENT-004 | nein (Fachdaten folgen in Runde 4) |

## Vorgaben des Benutzers (Stand Runde 1)

- Sichtbare Bezeichnungen ohne GeKonf-Präfix SZUL; der Präfix steht nur in Bezeichner und TransportID. Risiko: Namenskollision im gemeinsamen Katalog der Fachdatenobjekttypen.
- Anlegestelle ist ein Textfeld am Schiff, kein Typ. Hafen wird per Objektzeiger am Schiff geführt.
- Prüfpunkte werden nicht modelliert (sie stehen im Prüfdokument).
- Gebührentarif und Stundensatz werden Komponentenkonfiguration (Runde 6; GUID der Komponente liefert der Benutzer).
- Vier Geschäfte als Hauptdossiers (Zulassung, Änderung, Löschung, Nachprüfung mit Nachkontrolle), je mit eigener Archivfrist und Ablage. Aufbewahrung ist nicht Teil der Spezifikation.
- Laufnummer wird von Hand erfasst; Prüfung auf bestehenden Wert als Absicht (Validierung).
- Nächtlicher Zeitgeber (UC-010) und SAP-Report: offen, Entwicklungsbedarf.

## Next session

Runde 2 (Geschäfte): Die vier Geschäfte (Zulassung, Änderung, Löschung, Nachprüfung) als Dossiertypen und Geschäftsarten bestätigen und festlegen, wo Nachkontrolle liegt und wie die Antragstypen aus dem Entity-Modell zugeordnet werden. UC-002, UC-007, UC-011 und UC-012 vor der Runde lesen. Danach Runde 3 (Struktur) mit Ordnungsposition (TransportID und Kürzel liefert der Benutzer).
