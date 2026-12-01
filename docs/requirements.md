# Requirements

## Functional requirements (user stories)
- **FR-001:** Als Eigner möchte ich ein Konto direkt in der Anwendung eröffnen, damit ich ohne Formular ausserhalb des Systems Anträge stellen kann.
- **FR-002:** Als Eigner möchte ich mich einfach anmelden, damit ich sicher auf meine Schiffe und Anträge zugreifen kann.
- **FR-003:** Als Eigner möchte ich die Zulassung für mein Schiff beantragen und dabei See und Anlegestelle angeben, damit das BAHT einen zuständigen Inspektor zuweisen kann.
- **FR-004:** Als Inspektor möchte ich ein Schiff abnehmen und das Ergebnis direkt als Daten erfassen, damit keine Papier- oder Textverarbeitungsformulare mehr nötig sind.
- **FR-005:** Als Inspektor möchte ich die Annahme oder Ablehnung des Schiffs beantragen, damit die Zulassungsstelle darüber verfügen kann.
- **FR-006:** Als Zulassungsstelle möchte ich das Abnahmeprotokoll prüfen und eine positive oder negative Verfügung erlassen, damit der Eigner eine rechtsgültige Entscheidung erhält.
- **FR-007:** Als Eigner möchte ich mit der positiven Verfügung eine Einladung erhalten, Zulassungsausweis und Schild im Amt abzuholen, damit ich mein Schiff einwassern darf.
- **FR-008:** Als Zulassungsstelle möchte ich Zulassungsausweis und Schild erzeugen, damit der Eigner sie im Amt abholen kann.
- **FR-009:** Als Eigner möchte ich Änderungen an meiner Zulassung beantragen, auch einen Eigentümerwechsel, damit die Daten des Schiffs aktuell bleiben.
- **FR-010:** Als Eigner möchte ich meine Zulassung selbständig löschen lassen können, damit mein Schiff nicht mehr geführt wird.
- **FR-011:** Als Zulassungsstelle möchte ich Zulassungen von Amtes wegen löschen, wenn die Inspektion abgelaufen ist, damit nur geprüfte Schiffe zugelassen bleiben.
- **FR-012:** Als Inspektor möchte ich die Löschung beantragen, wenn ein Schiff nicht mehr verkehrstauglich ist, damit es nicht weiter im Verkehr bleibt.
- **FR-013:** Als BAHT möchte ich den Hafen bei Zulassung, Ablehnung und Löschung benachrichtigen, damit er weiss, welche Schiffe an seiner Anlegestelle liegen dürfen und das Schild einziehen kann.
- **FR-014:** Als BAHT möchte ich periodische Nachprüfungen automatisch auslösen und den Eigner zur Terminplanung mit dem Inspektor auffordern, damit zugelassene Schiffe regelmässig geprüft werden.
- **FR-015:** Als Inspektor möchte ich bei gravierenden Beanstandungen eine Nachinspektion nach einem Jahr beantragen, damit Mängel zeitnah erneut geprüft werden.
- **FR-016:** Als Zulassungsstelle möchte ich mit jeder Verfügung eine Rechnung versenden, damit die Gebühr geschuldet ist.
- **FR-017:** Als BAHT möchte ich Zustellnachweise im Dossier ablegen, damit die Zustellung der Verfügungen belegt ist.
- **FR-018:** Als BAHT möchte ich eine gelöschte Zulassungsnummer für 5 Jahre sperren, damit derselbe Eigner sie später wieder erhalten kann.
- **FR-019:** Als Eigner möchte ich nach der Anmeldung meine Schiffe sehen, damit ich den Stand meiner Zulassungen kenne.
- **FR-020:** Als Inspektor möchte ich nach der Anmeldung die mir zugewiesenen Schiffe sehen, damit ich meine Inspektionen planen kann.
- **FR-021:** Als Zulassungsstelle möchte ich alle Schiffe und Dossiers sehen, damit ich Anträge und Verfügungen bearbeiten kann.
- **FR-022:** Als Eigner möchte ich die Behebung eines Mangels melden und bei einem schweren Mangel den Werftbericht beilegen, damit der Inspektor das Schiff abschliessend beurteilen kann.

## Non-functional requirements
- **NFR-001:** Die Anwendung übermittelt jeden Abend um 18:00 Uhr einen Report mit Debitoren- und Rechnungsdaten an SAP. Daten, die nach dem Lauf gesichert werden, sind im nächsten Lauf enthalten.
- **NFR-002:** Die Anwendung ist für externe Benutzer (Eigner, Inspektor) an jedem Tag von Sonnenaufgang bis Sonnenuntergang verfügbar, für interne Benutzer von Montag bis Freitag zwischen 07:00 und 19:00 Uhr. Ausserhalb dieser Zeiten wird die Verfügbarkeit nicht garantiert; die Anwendung wird aber nicht aktiv gesperrt.

## Constraints
- **C-001:** Die Rechnung ist innert 30 Tagen zu bezahlen; Inkasso und Mahnwesen liegen in SAP.
- **C-002:** Die Gebühr der Zulassung richtet sich nach Gewicht und Klasse des Schiffs (Motorboot, Segelboot); Änderungen kosten pauschal CHF 50.00; Inspektionen werden nach Stundenaufwand verrechnet.
- **C-003:** Die positive Verfügung trägt eine elektronische Signatur (PDF) und wird in der Regel per Mail versendet; die negative Verfügung wird per Einschreiben versendet.
- **C-004:** Die Nachprüfung findet in der Regel alle 2 Jahre statt; bei gravierenden Beanstandungen kann der Inspektor sie nach 1 Jahr beantragen; der Eigner plant sie innert 3 Monaten nach der Aufforderung.
- **C-005:** Das Einspracheverfahren und die Kapitänszulassung sind nicht Teil der Anwendung.
- **C-006:** Zehn Jahre nach der Löschung wird das Dossier ins Archiv verschoben; das Archiv ist ausserhalb der Anwendung und wird vom Archiv verwaltet.
- **C-007:** Daten zum Eigner und zu den Inspektionen sind geschützt. Auskünfte zu einzelnen Angaben der Zulassung an Dritte erfolgen auf Anfrage ausserhalb der Anwendung (kein Zugriff für die Öffentlichkeit).
- **C-008:** Der Eigner hat für die Behebung eines Mangels 30 Tage Zeit, bei leichtem wie bei schwerem Mangel. Gelingt die Behebung innerhalb dieser Frist, führt der Mangel nicht zur Ablehnung.
