# Specification Status

**System:** BAHT Schiffszulassung
**Mode:** Greenfield
**Last updated:** 2026-12-02

## Artifacts

| Artifact | File | Status | Approved on |
|---|---|---|---|
| Vision | docs/vision.md | Approved (Zugang nur per Mail, geändert am 2026-12-02) | 2026-12-02 |
| Requirements | docs/requirements.md | Approved (FR-022 und C-008 am 2026-12-01; Zugang per Mail am 2026-12-02) | 2026-12-02 |
| Entity model | docs/entity_model.md | Approved (Eigner, Inspektor, Dokument geändert am 2026-12-02) | 2026-12-02 |
| Use case diagram | docs/use_cases.puml | Approved (ohne gerenderte PNG-Datei; geändert am 2026-12-02) | 2026-12-02 |

## Use cases

| ID | Name | Status | Approved on | Open points |
|---|---|---|---|---|
| UC-001 | Eigner-Konto eröffnen | Not started | | |
| UC-002 | Inspektor-Konto eröffnen | Not started | | |
| UC-003 | Zulassung beantragen | Not started | | Inspektor-Zuweisung nach See; Seekürzel der Nummer |
| UC-004 | Schiff abnehmen | Not started | | Folgen von Mängeln nach Fristablauf; Löschantrag und Nachinspektion als Ergebnis |
| UC-005 | Mangelbehebung melden | Not started | | |
| UC-006 | Verfügung erlassen | Not started | | Zustellnachweis beim Einschreiben; Gebührentarif-Beträge |
| UC-007 | Ausweis und Schild ausgeben | Not started | | |
| UC-008 | Änderung beantragen | Not started | | Eigentumswechsel (Übertrag, Abmeldung); Seewechsel und Seekürzel; Eigner-Löschantrag |
| UC-009 | Zulassung löschen | Not started | | Verarbeitet Löschanträge aus UC-004, UC-008 und UC-010; Hafenmeldung |
| UC-010 | Nachprüfung auslösen | Not started | | Primary Actor Zeitgeber (ASSUMPTION); erzeugt Löschantrag von Amtes wegen |

## Test cases

| ID | Name | Status | Chained UCs |
|---|---|---|---|

## Change log / open decisions

- Dokumentsprache im Repo: Deutsch (Space-Instruktion). Das Playbook nennt noch Englisch und wird vom Benutzer später angepasst. Überschriften der Vorlagen, IDs und Dateinamen bleiben unverändert. (type: open question)
- Zustellnachweis für das Einschreiben (negative Verfügung): Erfassung durch die Anwendung offen, bei Use Case klären. (type: open question)
- Eigentümerwechsel: Rolle und Zustimmung des Neu-Eigners im Use Case klären; bei Übertrag bleibt die Nummer, bei Abmeldung folgt Neuanmeldung mit neuer Nummer, die alte bleibt reserviert. (type: open question)
- Seewechsel und Hafenwechsel sind Änderungen mit der Pauschale; offen: Bleibt das Seekürzel der Zulassungsnummer nach einem Seewechsel bestehen oder wird eine neue Nummer vergeben? (type: open question)
- Seekürzel der Nummer: Bezug zum See der Anlegestelle zum Zeitpunkt des Antrags bestätigen (Teil B/D). (type: open question)
- Folgen eines schweren Mangels: 30 Tage Behebungsfrist, bei Erfolg keine Ablehnung (C-008); Ablauf nach Fristablauf im Use Case Teil C klären. (type: open question)
- Gebührentarif: 3 Gewichtsstufen je Klasse; Beträge noch nicht geliefert. (type: open question)
- Zugang nur per Mail (vom Benutzer entschieden am 2026-12-02): Eigner und Inspektor haben keinen Zugang zur Anwendung und kommunizieren nur per Mail mit zulassung@baht.ch. Die Zulassungsstelle ist die einzige Anwenderrolle und erfasst manuell. Siehe C-009 bis C-011. (type: decision)
- UC-002 «Anmelden» entfällt; die ID UC-002 wird für «Inspektor-Konto eröffnen» verwendet. UC-001 heisst «Eigner-Konto eröffnen». Die Zuordnung des Inspektors zu einem See macht die Zulassungsstelle. (type: decision)
- FR-002, FR-019 und FR-020 sind Obsolete; Sichtbarkeit je Rolle entfällt (nur Sicht der Zulassungsstelle, FR-021). (type: decision)
- Konto: Die erste Mail eröffnet das Konto sofort; nur die Mailadresse ist technisch verpflichtend, die UID (UUID) vergibt das System. Fehlende fachliche Angaben fragt das System per Mail nach (FR-024). Rückrufe finden ausserhalb der Anwendung statt. (type: decision)
- Nach jeder Änderung sendet das System die Dokumentation (Bestätigung der erfassten Daten, nicht die Verfügung) an Eigner beziehungsweise Inspektor (FR-023). Mailverkehr wird als Dokument im Dossier abgelegt. (type: decision)
- NFR-002 gilt nur noch für die Zulassungsstelle; der Bezugsort für Sonnenaufgang entfällt. (type: decision)
- Auswirkungen der Mail-Umstellung auf UC-003 bis UC-010: Primary Actor ist die Zulassungsstelle; Eigner und Inspektor sind Secondary Actors (Mail). Bei jedem Use Case prüfen. (type: open question)
- Use-Case-Zuschnitt: 10 Use Cases (mehr als die Faustregel 4 bis 8) bewusst gewählt wegen mehrerer Akteure und zeitgesteuertem Fall; Benutzer einverstanden am 2026-12-01. (type: decision)
- Löschung: Ein Use Case (UC-009) mit Primary Actor Zulassungsstelle, da juristisch immer das Amt löscht. Auslöser sind Löschanträge: vom Eigner (UC-008), vom Inspektor (Ergebnis von UC-004) und von Amtes wegen bei abgelaufener Inspektion (UC-010). Das Amt erhält eine Liste der Löschanträge vom System. Eigner-Anträge werden nicht hinterfragt; beim Inspektor prüft das Amt die Begründung. (type: decision)
- UC-010 läuft zeitgesteuert (nächtlicher Batch nach Fälligkeit); Primary Actor Zeitgeber. (type: decision)
- Automatische Zuweisung des Inspektors nach See: Business Rule im Use Case «Zulassung beantragen». (type: decision)
- Nächtlicher SAP-Report (18:00 Uhr): NFR/Constraint, nicht Use Case (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Gewerbliche Schiffe sind ausdrücklich nicht Bestandteil der Anwendung (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Öffentlichkeit ist kein Akteur; Auskünfte erfolgen ad hoc ausserhalb der Anwendung (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Schild bei Löschung: Hafen zieht es in der Regel mit dem Eigner ein und übergibt es dem Inspektor; Anwendung informiert den Hafen per Mail. (type: decision)
- Ein Schiff hat genau einen Eigner (Haupteigentümer); Miteigentum wird nicht abgebildet (vom Benutzer bestätigt am 2026-12-01). (type: decision)

## Next session

PR spec/foundation-3 mergen (nach Bestätigung des Benutzers). Danach Teil B (UC-001 Eigner-Konto eröffnen, UC-002 Inspektor-Konto eröffnen, UC-003 Zulassung beantragen) im selben Chat auf Branch spec/uc-001-003. Danach Teil C (UC-004 bis UC-007), Teil D (UC-008 bis UC-010), Teil E (Test Cases und Spec-Review). Start-Prompts je Teil nach Merge des Vorgängers.
