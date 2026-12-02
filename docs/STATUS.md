# Specification Status

**System:** BAHT Schiffszulassung
**Mode:** Greenfield
**Last updated:** 2026-12-02

## Artifacts

| Artifact | File | Status | Approved on |
|---|---|---|---|
| Vision | docs/vision.md | Approved (Hauptdossier und Kontodaten ergänzen nachgetragen am 2026-12-02) | 2026-12-02 |
| Requirements | docs/requirements.md | Approved (Teil D: FR-013, FR-026, C-002, C-003 angepasst, C-013 neu am 2026-12-02) | 2026-12-02 |
| Entity model | docs/entity_model.md | Approved (Teil D: Antrag Nachprüfung, Schiff Inspektor, Verfügung Vorlage, Rechnung Löschung, Telefonnummer; Teil E: Antrag Typ Nachkontrolle am 2026-12-02) | 2026-12-02 |
| Use case diagram | docs/use_cases.puml | Approved (ohne gerenderte PNG-Datei; UC-012 ergänzt; Teil E: Empfänger bei UC-008, UC-009, UC-010 ergänzt am 2026-12-02) | 2026-12-02 |
| Spec-Review | docs/spec-review.md | Approved (Advisory-Punkte bewusst offen) | 2026-12-02 |

## Use cases

| ID | Name | Status | Approved on | Open points |
|---|---|---|---|---|
| UC-001 | Eigner-Konto eröffnen | Approved | 2026-12-02 | |
| UC-002 | Inspektor-Konto eröffnen | Approved | 2026-12-02 | |
| UC-003 | Zulassung beantragen | Approved | 2026-12-02 | Teil E: Inspektor wird im Antrag und am Schiff festgehalten (Benutzer am 2026-12-02 freigegeben) |
| UC-004 | Schiff abnehmen | Approved | 2026-12-02 | Teil D: A4 Abrechnung bei Nachprüfung ergänzt; Teil E: Precondition um UC-005 ergänzt |
| UC-005 | Mangelbehebung melden | Approved | 2026-12-02 | Teil E: legt Antrag Nachkontrolle an (BR-004), Precondition aktive Zulassung |
| UC-006 | Verfügung erlassen | Approved | 2026-12-02 | |
| UC-007 | Ausweis und Schild ausgeben | Approved | 2026-12-02 | Teil D: BR-002 je Nummer und Eigner |
| UC-008 | Änderung beantragen | Approved | 2026-12-02 | Teil E: Hafenmeldung beim Seewechsel nur noch in Schritt 8 |
| UC-009 | Zulassung löschen | Approved | 2026-12-02 | |
| UC-010 | Nachprüfung auslösen | Approved | 2026-12-02 | Primary Actor Zeitgeber |
| UC-011 | Kontodaten ergänzen | Approved | 2026-12-02 | |
| UC-012 | Zustellnachweis ablegen | Approved | 2026-12-02 | Teil E: Goal und Precondition für jede Verfügung per Einschreiben |

## Test cases

| ID | Name | Status | Chained UCs |
|---|---|---|---|
| TC-001 | Erstzulassung positiv bis Übergabe | Approved | UC-001, UC-002, UC-003, UC-004, UC-006, UC-007 |
| TC-002 | Erstzulassung mit Mängeln und Nachkontrolle | Approved | UC-003, UC-004, UC-005, UC-006 |
| TC-003 | Erstzulassung abgelehnt | Approved | UC-003, UC-004, UC-006, UC-012 |
| TC-004 | Periodische Nachprüfung | Approved | UC-010, UC-004 |
| TC-005 | Hafenwechsel | Approved | UC-008 |
| TC-006 | Eigentümerwechsel mit Übertrag | Approved | UC-001, UC-008, UC-007 |
| TC-007 | Seewechsel mit neuem Inspektor | Approved | UC-002, UC-008, UC-007, UC-010 |
| TC-008 | Löschung durch Eigner, Nummer gesperrt | Approved | UC-009, UC-003, UC-004, UC-006 |
| TC-009 | Löschung von Amtes wegen | Approved | UC-009, UC-012 |

## Change log / open decisions

- Dokumentsprache im Repo: Deutsch (Space-Instruktion). Das Playbook nennt noch Englisch und wird vom Benutzer später angepasst. Überschriften der Vorlagen, IDs und Dateinamen bleiben unverändert. Umlaute in Dateinamen werden als ae, oe, ue geschrieben (vom Benutzer bestätigt am 2026-12-02). (type: decision)
- Spec-Review (Teil E): Der Bericht liegt in docs/spec-review.md. Die Advisory-Punkte (FR-021 ohne UC, CHF 50.00 in mehreren UCs ausgeschrieben, UC-009 mit 10 Hauptschritten, Wiedervergabe der reservierten Nummer (UC-006 BR-002), NFR-002 und nächtlicher Lauf, Sprache in UC-004 BR-001) bleiben bewusst unverändert offen (vom Benutzer entschieden am 2026-12-02). (type: decision)
- Nachkontrolle (Teil E): UC-005 legt mit der ersten Mangelmeldung einen Antrag Typ Nachkontrolle im Status in Inspektion an (ein offener Antrag je Schiff, UC-005 BR-004). Die Nachinspektion läuft als Nachprüfung mit Frist 1 Jahr. Die Nachkontrolle setzt eine aktive Zulassung voraus. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Nachprüfung und Seen-Entzug (Teil E): UC-010 nimmt den Inspektor des Schiffs auch dann, wenn ihm der See inzwischen entzogen wurde. Bewusst offen gelassen, organisatorisch noch nie vorgekommen. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Erstzulassung mit Mängeln (Teil E): Der Inspektor kann ein Schiff mit Mängeln erstzulassen (Antrag Annahme); UC-006 verfügt dann positiv, die Mängel laufen über UC-005. (vom Benutzer bestätigt am 2026-12-02) (type: decision)
- Änderung (UC-008): Keine Inspektion; Übertrag ist Teil von UC-008 (Abmeldung plus Neuanmeldung mit bestehender Nummer); die Abmeldung mit neuer Nummer läuft als UC-009 plus UC-003. Seewechsel kommt selten vor, die Zulassungsstelle entscheidet über die Nummer (Laufnummer behalten oder neue), die alte Nummer bleibt beim Eigner reserviert, der Inspektor wird neu bestimmt. Änderungen werden praktisch nie abgelehnt, es gibt keinen negativen Fluss. Adressänderungen laufen über UC-011. Hafenmeldung bei Hafen- und Seewechsel. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Löschung (UC-009): Immer mit Verfügung und Pauschale CHF 50.00; Löschung gilt ab Rechtskraft (zweiter Trigger im selben Use Case); bei Amt oder Inspektorantrag Einschreiben; Antrag des Inspektors nach Ermessen; Nummer bei jedem Löschgrund 5 Jahre für den Eigner gesperrt; Schildeinzug und offene Anträge ausserhalb der Systemprüfung. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Nachprüfung (UC-010): Der Zeitgeber informiert Eigner und Inspektor 3 Monate vor Fälligkeit (rein informativ); neuer Antrag Typ Nachprüfung; Inspektor ist fest am Schiff; keine Systemfolge bei Fristablauf (C-013). Abrechnung bei Nachprüfung, Nachinspektion und Nachkontrolle: Aufwand plus Pauschale CHF 50.00 mit Verfügung (Vorlage Änderung/Löschung) in UC-004 A4. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Kontodaten (UC-011): Name, Adresse, Telefonnummer; beim Inspektor zusätzlich Seen; keine Verfügung, keine Pauschale; Wechsel der Mailadresse und Seenentzug ohne Systemprüfung ausserhalb der Spezifikation. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Zugang nur per Mail (vom Benutzer entschieden am 2026-12-02): Eigner und Inspektor haben keinen Zugang zur Anwendung und kommunizieren nur per Mail mit zulassung@baht.ch. Die Zulassungsstelle ist die einzige Anwenderrolle und erfasst manuell. Siehe C-009 bis C-011. (type: decision)
- UC-002 «Anmelden» entfiel; die ID UC-002 gehört zu «Inspektor-Konto eröffnen». UC-001 heisst «Eigner-Konto eröffnen». FR-002, FR-019 und FR-020 sind Obsolete; es gibt nur die Sicht der Zulassungsstelle (FR-021). (type: decision)
- Hauptdossier pro Person, identifiziert über die Mailadresse, mit Sub-Dossiers Eigner-Administration, Inspektor-Administration und je Schiff. Eine Person kann Eigner und Inspektor sein. (vom Benutzer entschieden am 2026-12-02) (type: decision)
- Konto: Die erste Mail eröffnet das Konto sofort; nur die Mailadresse ist technisch verpflichtend, die UID (UUID) vergibt das System. Bei Eignern fragt das System fehlende Angaben (Name, Adresse) per Mail nach. Beim Inspektor ist nur die Mailadresse verpflichtend; ein Inspektor ohne See ist zulässig (Pause, Wechsel). Rückrufe finden ausserhalb der Anwendung statt. (type: decision)
- UC-011 «Kontodaten ergänzen» für Eigner und Inspektor; UC-012 «Zustellnachweis ablegen» für den Nachweis beim Einschreiben (vom Benutzer entschieden am 2026-12-02); Zuschnitt 12 Use Cases. Eine Mail mit ergänzten Angaben zu einem Antrag gilt als neuer Trigger des jeweiligen Use Cases; ohne erwartete Antwort ist sie ein administrativer Eingang, der ad hoc bearbeitet wird. Eine Mail, die das System nicht zuordnen kann, bleibt liegen und wird von der Zulassungsstelle manuell zugewiesen. (type: decision)
- Zuweisung des Inspektors: manuell durch die Zulassungsstelle; ein Inspektor kann mehreren Seen zugeteilt sein, ein See mehrere Inspektoren haben. Ist der Inspektor zugleich der Eigner, weist das System die Zulassungsstelle darauf hin, die entscheidet (UC-003 BR-004). Die Zuweisung löst keine Mail an den Inspektor aus. (type: decision)
- Zulassungsnummer: Vergabe bei der positiven Verfügung (UC-006 BR-002); Seekürzel entspricht dem See der Anlegestelle zum Zeitpunkt des Antrags; Reservierung nur für denselben Eigner. (type: decision)
- Abnahme: Jede Abnahme läuft gleich, auch die Wiederholung nach Mängeln (Art «Nachkontrolle», nur die betroffenen Bereiche). Das System prüft nicht auf Vollständigkeit der Bereiche; der Mensch entscheidet. Nächste Inspektion legt der Inspektor fest. (type: decision)
- Löschung und Ablehnung nach Mängeln: manuell im Ermessen der Zulassungsstelle, nicht automatisiert; UC-004 legt keinen Löschantrag an. (type: decision)
- Fristablauf der Mängelbehebung: Das System löst nichts aus; juristisch gilt die Zulassung als erloschen (C-008). Wird die Zulassungsstelle anderweitig aufmerksam, handelt sie ausserhalb der Spezifikation, kein Use Case. Die Behebung meldet der Eigner dem Inspektor direkt, ohne das System (UC-005). (type: decision)
- Verfügung: Eine Vorlage je Fall (Zulassung positiv, Zulassung negativ, Änderung/Löschung), konfigurativ; Rechtsmittelbelehrung als Standardtext. UC-006 deckt nur die Erstzulassung ab. Die Signatur macht die Zulassungsstelle mit der Standardfunktion. Das System prüft nicht auf offene Mängel. (type: decision)
- Rechnung: Mit der Verfügung; Zahlungsfrist ab Rechtskraft, die die Zulassungsstelle berechnet und erfasst. Einsprache läuft ausserhalb; SAP stoppt dort die Frist. Gebühren und Stundensatz sind konfigurativ (C-012). Kein Use Case. (type: decision)
- Ausgabe von Ausweis und Schild: Erzeugen in UC-006, Übergabe in UC-007; Abholen darf der Eigner oder ein Bevollmächtigter; die Vollmacht wird nur vorgewiesen und nicht festgehalten; Ersatz bei Verlust ausserhalb der Spezifikation; nach Übertrag oder Seewechsel erneute Ausgabe (UC-007 BR-002). (type: decision)
- Use-Case-Zuschnitt: mehr als die Faustregel 4 bis 8 Use Cases bewusst gewählt wegen mehrerer Akteure und zeitgesteuertem Fall; Benutzer einverstanden am 2026-12-01 (10 Use Cases) und am 2026-12-02 (11, 12). (type: decision)
- Nächtlicher SAP-Report (18:00 Uhr): NFR/Constraint, nicht Use Case (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Gewerbliche Schiffe sind ausdrücklich nicht Bestandteil der Anwendung (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Öffentlichkeit ist kein Akteur; Auskünfte erfolgen ad hoc ausserhalb der Anwendung (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Schild bei Löschung: Hafen zieht es in der Regel mit dem Eigner ein und übergibt es dem Inspektor; Anwendung informiert den Hafen per Mail; der Vollzug liegt ausserhalb. (type: decision)
- Ein Schiff hat genau einen Eigner (Haupteigentümer); Miteigentum wird nicht abgebildet (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- NFR-002 gilt nur noch für die Zulassungsstelle; der Bezugsort für Sonnenaufgang entfällt. (type: decision)
- Das Diagramm use_cases.puml zeigt bei UC-010, UC-009 und UC-008 jetzt die Empfänger (erledigt in Teil E am 2026-12-02). (type: decision)

## Next session

Keine. Das vereinbarte Dokumentenset (Vision, Requirements, Entity-Modell, Use-Case-Diagramm, UC-001 bis UC-012, TC-001 bis TC-009, Spec-Review) ist freigegeben. Weitere Änderungen laufen über die Spezifikation zuerst (neuer Chat im Fortsetzungsmodus).
