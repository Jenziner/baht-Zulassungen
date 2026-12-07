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

Gesamte Schiffszulassung (UC-001 bis UC-012), zweiter Testlauf des KI-Vorgehens mit bewusst vielen Objekten. Arbeit bisher in einem Chat. Runden 0 bis 4b gemergt (PR 15 bis 20), Runde 5 (Prozesse) entschieden.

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
| ENT-011 | Fachdaten der Dossiers und Geschäftsvorfälle | Entschieden | 2026-12-07 |
| ENT-012 | Empfänger der Aktivitäten | Entschieden | 2026-12-07 |
| ENT-013 | Aufbau der Prozesse | Entschieden | 2026-12-07 |

## Rückfragen

Siehe `rueckfragen.md`. Offene: 0 (RF-001 und RF-002 beantwortet). Die Abweichung der UC-Doku (Nachprüfung und Nachkontrolle als eigene Anträge) wird auf Wunsch des Benutzers bewusst nicht als Rückfrage geführt.

## Typen

| ID | Art | Typ-Kürzel | Entscheid | Bereit für and |
|---|---|---|---|---|
| FDOT-001 bis FDOT-005 | Fachdatenobjekttyp | Person, Schiff, Zulassungsnummer, See, Hafen | ENT-001 bis ENT-004 | ja |
| DT-001 bis DT-004 | Dossiertyp | Zulassung, PeriodischeKontrolle, Aenderung, Loeschung | ENT-005 | ja (mit Prozess PR-001 bis PR-004) |
| GA-001 bis GA-003 | Geschäftsart | Inspektion, Nachpruefung, Nachkontrolle | ENT-005 | ja (mit Prozess PR-005) |
| OP-001 | Ordnungsposition | OP9 (BAHT-9) | ENT-006 | ja (Aktivierung, Zulassung initial) |
| VA-001, VA-002 | Verknüpfungsart | BetroffenesObjekt, Geschaeft | ENT-007 | ja |
| RK-001, RK-002 | Registerkarte | Zulassung, Stammdaten | ENT-009 | ja |
| FK-001 bis FK-003 | Fachdaten-Katalog | Klasse, Zulassungsstatus, Loeschgrund | ENT-010 | ja |
| FK-004 bis FK-009 | Fachdaten-Katalog | Antragsstatus, Versandart, Verfuegungsart, Aenderungsgegenstand, AntragInspektor, Befund | ENT-011 | ja |
| FD-001 bis FD-026 | Fachdatum | Fachdaten der Register | ENT-010 (und ENT-002, 003, 004) | ja |
| FD-027 bis FD-052 | Fachdatum | Fachdaten der Dossiers (DT-) und Geschäftsvorfälle (GA-) | ENT-011 | ja |
| PR-001 bis PR-005 | Prozess | Zulassung, PeriodischeKontrolle, Aenderung, Loeschung, Abnahme | ENT-012, ENT-013 | ja |

## Vorgaben des Benutzers (Stand Runde 5)

- Sichtbare Bezeichnungen ohne GeKonf-Präfix SZUL; der Präfix steht nur in Bezeichner und TransportID. Risiko: Namenskollision im gemeinsamen Katalog der Fachdatenobjekttypen.
- Anlegestelle ist ein Textfeld am Schiff, kein Typ. Hafen wird per Objektzeiger am Schiff geführt.
- Prüfpunkte werden nicht modelliert (sie stehen im Prüfdokument). Die Frist «Behebung bis» ist ein einzelnes Datum am Geschäftsvorfall.
- Gebührentarif und Stundensatz werden Komponentenkonfiguration (Runde 6; GUID der Komponente liefert der Benutzer).
- Vier Geschäfte als Hauptdossiers mit eigener Archivfrist und Ablage; keine Subdossiers (ENT-008). Aufbewahrung ist nicht Teil der Spezifikation.
- Geschäftsarten: Inspektion, Nachprüfung (schwerer Mangel), Nachkontrolle (leichter Mangel), nur bei Zulassung und Periodischer Kontrolle. Inspektion ist initial.
- Die Nachinspektion der UC-Doku ist die Periodische Kontrolle. Intervall grundsätzlich 2 Jahre, bei gravierenden Mängeln 1 Jahr; der Inspektor kann es wieder auf 2 Jahre anheben.
- Objektzeiger am Dossier plus generische Stammdatenverknüpfung nur für Schiff und Person; die Verknüpfung wird zunächst von Hand angelegt (ENT-007, Entwicklungsbedarf zurückgestellt).
- Mail der Person ist Pflichtfeld. Ja/Nein-Felder sind Pflicht mit Initialwert Falsch. Gewicht in kg. Keine UID (ActaNova vergibt eine GUID).
- Laufnummer wird von Hand erfasst; Prüfung auf bestehenden Wert als Absicht (Validierung). Aktivierungsbedingungen sind vorerst nicht Teil der Spezifikation.
- Status des Antrags ist ein Fachdatum am Dossier (Antragsstatus, initial Offen). Eingereicht am wird beim Anlegen mit dem aktuellen Datum vorbelegt (`jetzt_initial`).
- Verfügung und Rechnung sind Dokumente (ohne Dokumentfelder und ohne Dokumentvorlage). Der Betrag der Rechnung ist ein Fachdatum; der Übertrag ins Dokument erfolgt von Hand.
- Die Art der Mangelmeldung entfällt: Nachkontrolle bei leichtem, Nachprüfung bei schwerem Mangel. Eigner am Dossier bleibt neben dem Eigner am Schiff.
- Prozesse sind linear (Perlenschnur), ohne Verzweigung, mit freien Aktivitäten und Empfänger Prozesseigentümer ohne Gruppe; keine GeKonf-Gruppen (ENT-012, ENT-013). Mails an Externe sind Aktivitäten «Mail versenden», die der Prozesseigentümer von Hand erledigt. Aktivitätsnamen nur auf Deutsch (ASSUMPTION).
- Nachprüfung und Nachkontrolle legt die Zulassungsstelle von Hand als Geschäftsvorfall an.
- Entwicklungsbedarf: nächtlicher Zeitgeber (UC-010), Abendlauf SAP (An SAP gemeldet am), automatischer Mailversand, Kopplung Objektzeiger und Stammdatenverknüpfung (ENT-007), Verzweigung nach Befund.

## Next session

Runde 6 (Konfiguration und Vorlagen): Komponentenkonfiguration für Gebührentarif und Stundensatz (der Benutzer liefert die Konfigurationstyp-ID als GUID und die Eigenschaftsnamen; ohne sie wird sie nicht spezifiziert), Geschäftsobjektvorlagen je Dossiertyp (Prozess vorbelegen, Skript vor dem Erstellen nur bei Bedarf). Danach Abschluss: Review mit ans_check.py, Zusammenfassung des Repo-Stands, Bereitschaft für and.
