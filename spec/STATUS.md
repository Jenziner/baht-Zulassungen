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

Gesamte Schiffszulassung (UC-001 bis UC-012), zweiter Testlauf des KI-Vorgehens mit bewusst vielen Objekten. Arbeit bisher in einem Chat; der Benutzer löst die Aufteilung in Teil-Chats an einem sinnvollen Ort aus. Runden 0 bis 3 gemergt (PR 15 bis 18), Runde 4a (Fachdaten der Register) entschieden.

## Entscheidungen

| ID | Thema | Status | Entschieden am |
|---|---|---|---|
| ENT-001 | Eigner und Inspektor als eine Person | Entschieden | 2026-12-07 |
| ENT-002 | Zulassung als Fachdaten am Schiff | Entschieden | 2026-12-07 |
| ENT-003 | Zulassungsnummer als eigener Typ | Entschieden | 2026-12-07 |
| ENT-004 | See, Hafen und Anlegestelle | Entschieden | 2026-12-07 |
| ENT-005 | Zuschnitt der Geschäfte | Entschieden | 2026-12-07 |
| ENT-006 | Ordnungsposition und Aktivierung | Entschieden | 2026-12-07 |
| ENT-007 | Zusammenhang von Dossier und Register | Entschieden | 2026-12-07 |
| ENT-008 | Ablage der Dokumente im Dossier | Entschieden | 2026-12-07 |
| ENT-009 | Registerkarten | Entschieden | 2026-12-07 |
| ENT-010 | Fachdaten der Register | Entschieden | 2026-12-07 |

## Rückfragen

Siehe `rueckfragen.md`. Offene: 0 (RF-001 und RF-002 beantwortet). Die Abweichung der UC-Doku (Nachprüfung und Nachkontrolle als eigene Anträge) wird auf Wunsch des Benutzers bewusst nicht als Rückfrage geführt.

## Typen

| ID | Art | Typ-Kürzel | Entscheid | Bereit für and |
|---|---|---|---|---|
| FDOT-001 bis FDOT-005 | Fachdatenobjekttyp | Person, Schiff, Zulassungsnummer, See, Hafen | ENT-001 bis ENT-004 | ja (Fachdaten der Register in Runde 4a) |
| DT-001 bis DT-004 | Dossiertyp | Zulassung, PeriodischeKontrolle, Aenderung, Loeschung | ENT-005 | nein (Fachdaten und Prozess folgen) |
| GA-001 bis GA-003 | Geschäftsart | Inspektion, Nachpruefung, Nachkontrolle | ENT-005 | nein |
| OP-001 | Ordnungsposition | OP9 (BAHT-9) | ENT-006 | ja (Aktivierung, Zulassung initial) |
| VA-001, VA-002 | Verknüpfungsart | BetroffenesObjekt, Geschaeft | ENT-007 | ja |
| RK-001, RK-002 | Registerkarte | Zulassung, Stammdaten | ENT-009 | ja |
| FK-001 bis FK-003 | Fachdaten-Katalog | Klasse, Zulassungsstatus, Loeschgrund | ENT-010 | ja |
| FD-001 bis FD-026 | Fachdatum | Fachdaten der Register | ENT-010 (und ENT-002, 003, 004) | ja |

## Vorgaben des Benutzers (Stand Runde 4a)

- Sichtbare Bezeichnungen ohne GeKonf-Präfix SZUL; der Präfix steht nur in Bezeichner und TransportID. Risiko: Namenskollision im gemeinsamen Katalog der Fachdatenobjekttypen.
- Anlegestelle ist ein Textfeld am Schiff, kein Typ. Hafen wird per Objektzeiger am Schiff geführt.
- Prüfpunkte werden nicht modelliert (sie stehen im Prüfdokument). Die Frist «Behebung bis» wird ein einzelnes Datum am Geschäftsvorfall.
- Gebührentarif und Stundensatz werden Komponentenkonfiguration (Runde 6; GUID der Komponente liefert der Benutzer).
- Vier Geschäfte als Hauptdossiers mit eigener Archivfrist und Ablage; keine Subdossiers (ENT-008). Aufbewahrung ist nicht Teil der Spezifikation.
- Geschäftsarten: Inspektion, Nachprüfung (schwerer Mangel), Nachkontrolle (leichter Mangel), nur bei Zulassung und Periodischer Kontrolle. Inspektion ist initial.
- Die Nachinspektion der UC-Doku ist die Periodische Kontrolle. Intervall grundsätzlich 2 Jahre, bei gravierenden Mängeln 1 Jahr; der Inspektor kann es wieder auf 2 Jahre anheben.
- Objektzeiger am Dossier plus generische Stammdatenverknüpfung nur für Schiff und Person; die Verknüpfung wird zunächst von Hand angelegt (ENT-007, Entwicklungsbedarf zurückgestellt).
- Mail der Person ist Pflichtfeld. Ja/Nein-Felder sind Pflicht mit Initialwert Falsch. Gewicht in kg. Keine UID (ActaNova vergibt eine GUID).
- Laufnummer wird von Hand erfasst; Prüfung auf bestehenden Wert als Absicht (Validierung). Aktivierungsbedingungen sind vorerst nicht Teil der Spezifikation.
- Der Status des Antrags wird ein Fachdatum am Dossier (Runde 4b), damit er auswertbar ist.
- Nächtlicher Zeitgeber (UC-010) und SAP-Report: offen, Entwicklungsbedarf.

## Next session

Runde 4b (Fachdaten der Dossiers, Geschäftsvorfälle und Kataloge): Fachdaten je Dossiertyp (Eingereicht am, Schiff, Eigner, Inspektor als Objektzeiger mit Verknüpfung VA-001 für Schiff und Person, Status des Antrags als Katalog, Verfügung mit Art, Versandart, Rechtskraft am, Rechnung mit Betrag, Fällig am, An SAP gemeldet am), Änderung (Änderungsgegenstand, neuer Eigner, neue Anlegestelle, neuer Hafen), Löschung (Löschgrund), je Geschäftsart (Inspektion, Nachprüfung, Nachkontrolle: Inspektor, durchgeführt am, Aufwand in Stunden, Antrag des Inspektors, Befund, Frist Behebung bis, Mangelmeldung). Pflichtfelder zurückhaltend; Verfügungsdokumente sind Dokumentfelder und noch nicht Teil. Danach Runde 5 (Prozesse).
