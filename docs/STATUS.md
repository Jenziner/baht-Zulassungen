# Specification Status

**System:** BAHT Schiffszulassung
**Mode:** Greenfield
**Last updated:** 2026-12-02

## Artifacts

| Artifact | File | Status | Approved on |
|---|---|---|---|
| Vision | docs/vision.md | Approved (Hauptdossier und Kontodaten ergänzen nachgetragen am 2026-12-02) | 2026-12-02 |
| Requirements | docs/requirements.md | Approved (FR-022, C-001, C-002, C-008 angepasst, C-012 neu am 2026-12-02) | 2026-12-02 |
| Entity model | docs/entity_model.md | Approved (Teil C: Ausgegeben am, Nächste Inspektion am, Nachkontrolle, Stundensatz am 2026-12-02) | 2026-12-02 |
| Use case diagram | docs/use_cases.puml | Approved (ohne gerenderte PNG-Datei; UC-012 ergänzt am 2026-12-02) | 2026-12-02 |

## Use cases

| ID | Name | Status | Approved on | Open points |
|---|---|---|---|---|
| UC-001 | Eigner-Konto eröffnen | Approved | 2026-12-02 | |
| UC-002 | Inspektor-Konto eröffnen | Approved | 2026-12-02 | |
| UC-003 | Zulassung beantragen | Approved | 2026-12-02 | |
| UC-004 | Schiff abnehmen | Approved | 2026-12-02 | |
| UC-005 | Mangelbehebung melden | Approved | 2026-12-02 | |
| UC-006 | Verfügung erlassen | Approved | 2026-12-02 | Verfügung für Änderung und Löschung in UC-008 und UC-009 (Vorlage Änderung/Löschung) |
| UC-007 | Ausweis und Schild ausgeben | Approved | 2026-12-02 | |
| UC-008 | Änderung beantragen | Not started | | Eigentumswechsel (Übertrag, Abmeldung); Seewechsel und Seekürzel; Eigner-Löschantrag; eigene Verfügung mit Vorlage |
| UC-009 | Zulassung löschen | Not started | | Löschung manuell im Ermessen der Zulassungsstelle; Hafenmeldung; Schild einziehen; eigene Verfügung mit Vorlage |
| UC-010 | Nachprüfung auslösen | Not started | | Primary Actor Zeitgeber (ASSUMPTION); Folge bei abgelaufener Inspektion im Ermessen der Zulassungsstelle |
| UC-011 | Kontodaten ergänzen | Not started | | Für Eigner und Inspektor; Rückantworten auf Nachfragen und spätere Änderungen |
| UC-012 | Zustellnachweis ablegen | Approved | 2026-12-02 | |

## Test cases

| ID | Name | Status | Chained UCs |
|---|---|---|---|

## Change log / open decisions

- Dokumentsprache im Repo: Deutsch (Space-Instruktion). Das Playbook nennt noch Englisch und wird vom Benutzer später angepasst. Überschriften der Vorlagen, IDs und Dateinamen bleiben unverändert. Umlaute in Dateinamen werden als ae, oe, ue geschrieben (vom Benutzer bestätigt am 2026-12-02). (type: decision)
- Eigentümerwechsel: Rolle und Zustimmung des Neu-Eigners im Use Case klären; bei Übertrag bleibt die Nummer, bei Abmeldung folgt Neuanmeldung mit neuer Nummer, die alte bleibt reserviert. (type: open question)
- Seewechsel und Hafenwechsel sind Änderungen mit der Pauschale; offen: Bleibt das Seekürzel der Zulassungsnummer nach einem Seewechsel bestehen oder wird eine neue Nummer vergeben? (type: open question)
- Auswirkungen der Mail-Umstellung auf UC-008 bis UC-011: Primary Actor ist die Zulassungsstelle; Eigner und Inspektor sind Secondary Actors (Mail). Bei jedem Use Case prüfen. (type: open question)
- Zugang nur per Mail (vom Benutzer entschieden am 2026-12-02): Eigner und Inspektor haben keinen Zugang zur Anwendung und kommunizieren nur per Mail mit zulassung@baht.ch. Die Zulassungsstelle ist die einzige Anwenderrolle und erfasst manuell. Siehe C-009 bis C-011. (type: decision)
- UC-002 «Anmelden» entfiel; die ID UC-002 gehört zu «Inspektor-Konto eröffnen». UC-001 heisst «Eigner-Konto eröffnen». FR-002, FR-019 und FR-020 sind Obsolete; es gibt nur die Sicht der Zulassungsstelle (FR-021). (type: decision)
- Hauptdossier pro Person, identifiziert über die Mailadresse, mit Sub-Dossiers Eigner-Administration, Inspektor-Administration und je Schiff. Eine Person kann Eigner und Inspektor sein. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Konto: Die erste Mail eröffnet das Konto sofort; nur die Mailadresse ist technisch verpflichtend, die UID (UUID) vergibt das System. Bei Eignern fragt das System fehlende Angaben (Name, Adresse) per Mail nach. Beim Inspektor ist nur die Mailadresse verpflichtend; ein Inspektor ohne See ist zulässig (Pause, Wechsel). Rückrufe finden ausserhalb der Anwendung statt. (type: decision)
- UC-011 «Kontodaten ergänzen» für Eigner und Inspektor; UC-012 «Zustellnachweis ablegen» für den Nachweis beim Einschreiben (vom Benutzer entschieden am 2026-12-02); Zuschnitt jetzt 12 Use Cases. Eine Mail mit ergänzten Angaben zu einem Antrag gilt als neuer Trigger des jeweiligen Use Cases; ohne erwartete Antwort ist sie ein administrativer Eingang, der ad hoc bearbeitet wird. Eine Mail, die das System nicht zuordnen kann, bleibt liegen und wird von der Zulassungsstelle manuell zugewiesen. (type: decision)
- Zuweisung des Inspektors: manuell durch die Zulassungsstelle; ein Inspektor kann mehreren Seen zugeteilt sein, ein See mehrere Inspektoren haben. Ist der Inspektor zugleich der Eigner, weist das System die Zulassungsstelle darauf hin, die entscheidet (UC-003 BR-004). Die Zuweisung löst keine Mail an den Inspektor aus. (type: decision)
- Zulassungsnummer: Vergabe bei der positiven Verfügung (UC-006 BR-002); Seekürzel entspricht dem See der Anlegestelle zum Zeitpunkt des Antrags; Reservierung nur für denselben Eigner. (type: decision)
- Abnahme: Jede Abnahme läuft gleich, auch die Wiederholung nach Mängeln (Art «Nachkontrolle», nur die betroffenen Bereiche). Das System prüft nicht auf Vollständigkeit der Bereiche; der Mensch entscheidet. Nächste Inspektion legt der Inspektor fest. (type: decision)
- Löschung und Ablehnung nach Mängeln: manuell im Ermessen der Zulassungsstelle, nicht automatisiert; UC-004 legt keinen Löschantrag an. Die frühere Entscheidung «Das Amt erhält eine Liste der Löschanträge vom System» entfällt; UC-009 wird in Teil D neu geschnitten. (type: decision)
- Fristablauf der Mängelbehebung: Das System löst nichts aus; juristisch gilt die Zulassung als erloschen (C-008). Wird die Zulassungsstelle anderweitig aufmerksam, handelt sie ausserhalb der Spezifikation, kein Use Case. Die Behebung meldet der Eigner dem Inspektor direkt, ohne das System (UC-005). (type: decision)
- Verfügung: Eine Vorlage je Fall (Zulassung positiv, Zulassung negativ, Änderung/Löschung), konfigurativ; Rechtsmittelbelehrung als Standardtext. UC-006 deckt nur die Erstzulassung ab; UC-008 und UC-009 haben eigene Verfügungsschritte. Die Signatur macht die Zulassungsstelle mit der Standardfunktion. Das System prüft nicht auf offene Mängel. (type: decision)
- Rechnung: Mit der Verfügung; Zahlungsfrist ab Rechtskraft, die die Zulassungsstelle berechnet und erfasst. Einsprache läuft ausserhalb; SAP stoppt dort die Frist. Gebühren und Stundensatz sind konfigurativ (C-012). Kein Use Case. (type: decision)
- Ausgabe von Ausweis und Schild: Erzeugen in UC-006, Übergabe in UC-007; Abholen darf der Eigner oder ein Bevollmächtigter; die Vollmacht wird nur vorgewiesen und nicht festgehalten; Ersatz bei Verlust ausserhalb der Spezifikation. (type: decision)
- Use-Case-Zuschnitt: mehr als die Faustregel 4 bis 8 Use Cases bewusst gewählt wegen mehrerer Akteure und zeitgesteuertem Fall; Benutzer einverstanden am 2026-12-01 (10 Use Cases) und am 2026-12-02 (11, 12). (type: decision)
- UC-010 läuft zeitgesteuert (nächtlicher Batch nach Fälligkeit); Primary Actor Zeitgeber. (type: decision)
- Nächtlicher SAP-Report (18:00 Uhr): NFR/Constraint, nicht Use Case (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Gewerbliche Schiffe sind ausdrücklich nicht Bestandteil der Anwendung (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Öffentlichkeit ist kein Akteur; Auskünfte erfolgen ad hoc ausserhalb der Anwendung (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Schild bei Löschung: Hafen zieht es in der Regel mit dem Eigner ein und übergibt es dem Inspektor; Anwendung informiert den Hafen per Mail. (type: decision)
- Ein Schiff hat genau einen Eigner (Haupteigentümer); Miteigentum wird nicht abgebildet (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- NFR-002 gilt nur noch für die Zulassungsstelle; der Bezugsort für Sonnenaufgang entfällt. (type: decision)

## Next session

PR spec/uc-004-007 mergen (nach Bestätigung des Benutzers). Danach Teil D (UC-008 bis UC-011), Teil E (Test Cases und Spec-Review). Start-Prompts je Teil nach Merge des Vorgängers.
