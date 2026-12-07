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

Gesamte Schiffszulassung (UC-001 bis UC-012), zweiter Testlauf des KI-Vorgehens mit bewusst vielen Objekten. Arbeit in Teil-Chats (Schätzung 35 bis 45 Nachrichten); Entscheid über die Aufteilung an der Verzweigung nach Runde 3. Runde 0 gemergt (PR 15), Runde 1 gemergt (PR 16), Runde 2 (Geschäfte) entschieden.

## Entscheidungen

| ID | Thema | Status | Entschieden am |
|---|---|---|---|
| ENT-001 | Eigner und Inspektor als eine Person | Entschieden | 2026-12-07 |
| ENT-002 | Zulassung als Fachdaten am Schiff | Entschieden | 2026-12-07 |
| ENT-003 | Zulassungsnummer als eigener Typ | Entschieden | 2026-12-07 |
| ENT-004 | See, Hafen und Anlegestelle | Entschieden | 2026-12-07 |
| ENT-005 | Zuschnitt der Geschäfte | Entschieden | 2026-12-07 |

## Rückfragen

Siehe `rueckfragen.md`. Offene: 0 (RF-001 und RF-002 beantwortet). Die Abweichung der UC-Doku (Nachprüfung und Nachkontrolle als eigene Anträge) wird auf Wunsch des Benutzers bewusst nicht als Rückfrage geführt.

## Typen

| ID | Art | Typ-Kürzel | Entscheid | Bereit für and |
|---|---|---|---|---|
| FDOT-001 | Fachdatenobjekttyp | Person | ENT-001 | nein (Fachdaten folgen in Runde 4) |
| FDOT-002 | Fachdatenobjekttyp | Schiff | ENT-002 | nein (Fachdaten folgen in Runde 4) |
| FDOT-003 | Fachdatenobjekttyp | Zulassungsnummer | ENT-003 | nein (Fachdaten folgen in Runde 4) |
| FDOT-004 | Fachdatenobjekttyp | See | ENT-004 | nein (Fachdaten folgen in Runde 4) |
| FDOT-005 | Fachdatenobjekttyp | Hafen | ENT-004 | nein (Fachdaten folgen in Runde 4) |
| DT-001 | Dossiertyp | Zulassung | ENT-005 | nein (Ordnungsposition und Fachdaten folgen) |
| DT-002 | Dossiertyp | PeriodischeKontrolle | ENT-005 | nein (Ordnungsposition und Fachdaten folgen) |
| DT-003 | Dossiertyp | Aenderung | ENT-005 | nein (Ordnungsposition und Fachdaten folgen) |
| DT-004 | Dossiertyp | Loeschung | ENT-005 | nein (Ordnungsposition und Fachdaten folgen) |
| GA-001 | Geschäftsart | Inspektion | ENT-005 | nein |
| GA-002 | Geschäftsart | Nachpruefung | ENT-005 | nein |
| GA-003 | Geschäftsart | Nachkontrolle | ENT-005 | nein |

## Vorgaben des Benutzers (Stand Runde 2)

- Sichtbare Bezeichnungen ohne GeKonf-Präfix SZUL; der Präfix steht nur in Bezeichner und TransportID. Risiko: Namenskollision im gemeinsamen Katalog der Fachdatenobjekttypen.
- Anlegestelle ist ein Textfeld am Schiff, kein Typ. Hafen wird per Objektzeiger am Schiff geführt.
- Prüfpunkte werden nicht modelliert (sie stehen im Prüfdokument).
- Gebührentarif und Stundensatz werden Komponentenkonfiguration (Runde 6; GUID der Komponente liefert der Benutzer).
- Vier Geschäfte als Hauptdossiers mit eigener Archivfrist und Ablage (Zulassung, Periodische Kontrolle, Änderung, Löschung). Aufbewahrung ist nicht Teil der Spezifikation.
- Geschäftsarten: Inspektion, Nachprüfung (schwerer Mangel), Nachkontrolle (leichter Mangel), nur bei Zulassung und Periodischer Kontrolle. Inspektion ist initial.
- Die Nachinspektion der UC-Doku ist die Periodische Kontrolle. Intervall grundsätzlich 2 Jahre, bei gravierenden Mängeln 1 Jahr; der Inspektor kann es wieder auf 2 Jahre anheben.
- Laufnummer wird von Hand erfasst; Prüfung auf bestehenden Wert als Absicht (Validierung).
- Nächtlicher Zeitgeber (UC-010) und SAP-Report: offen, Entwicklungsbedarf.

## Next session

Runde 3 (Struktur): Ordnungsposition (ziel_id als TransportID im Zielsystem und Kürzel für die TransportID der Zuordnung liefert der Benutzer), Aktivierung der vier Dossiertypen und Initialwert, wo Dokumente liegen, wie Dossier und Register zusammenhängen (Objektzeiger am Dossier auf Schiff und Person, Stammdatenverknüpfung und Verknüpfungsart, Entwicklungsbedarf für die Kopplung). Danach Verzweigung: Teil-Chats oder weiterarbeiten.
