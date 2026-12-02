# Requirements

## Functional requirements (user stories)
- **FR-001:** Als Eigner möchte ich mit einer Mail an zulassung@baht.ch ein Konto eröffnen, damit ich ohne direkten Zugang zur Anwendung Anträge stellen kann.
- **FR-002:** Obsolete (keine Anmeldung; Identifikation über die Absenderadresse, siehe C-009).
- **FR-003:** Als Eigner möchte ich die Zulassung für mein Schiff per Mail beantragen und dabei See und Anlegestelle angeben, damit das BAHT einen zuständigen Inspektor zuweisen kann.
- **FR-004:** Als Inspektor möchte ich das Ergebnis der Abnahme per Mail senden, damit die Zulassungsstelle es direkt als Daten erfasst und keine Papier- oder Textverarbeitungsformulare mehr nötig sind.
- **FR-005:** Als Inspektor möchte ich per Mail die Annahme oder Ablehnung des Schiffs beantragen, damit die Zulassungsstelle darüber verfügen kann.
- **FR-006:** Als Zulassungsstelle möchte ich das Abnahmeprotokoll prüfen und eine positive oder negative Verfügung erlassen, damit der Eigner eine rechtsgültige Entscheidung erhält.
- **FR-007:** Als Eigner möchte ich mit der positiven Verfügung eine Einladung erhalten, Zulassungsausweis und Schild im Amt abzuholen, damit ich mein Schiff einwassern darf.
- **FR-008:** Als Zulassungsstelle möchte ich Zulassungsausweis und Schild erzeugen, damit der Eigner sie im Amt abholen kann.
- **FR-009:** Als Eigner möchte ich Änderungen an meiner Zulassung per Mail beantragen, auch einen Eigentümerwechsel, damit die Daten des Schiffs aktuell bleiben.
- **FR-010:** Als Eigner möchte ich meine Zulassung per Mail selbständig löschen lassen können, damit mein Schiff nicht mehr geführt wird.
- **FR-011:** Als Zulassungsstelle möchte ich Zulassungen von Amtes wegen löschen, wenn die Inspektion abgelaufen ist, damit nur geprüfte Schiffe zugelassen bleiben.
- **FR-012:** Als Inspektor möchte ich per Mail die Löschung beantragen, wenn ein Schiff nicht mehr verkehrstauglich ist, damit es nicht weiter im Verkehr bleibt.
- **FR-013:** Als BAHT möchte ich den Hafen bei Zulassung, Ablehnung und Löschung sowie bei einem Hafen- oder Seewechsel benachrichtigen, damit er weiss, welche Schiffe an seiner Anlegestelle liegen dürfen und das Schild einziehen kann.
- **FR-014:** Als BAHT möchte ich periodische Nachprüfungen automatisch auslösen und den Eigner zur Terminplanung mit dem Inspektor auffordern, damit zugelassene Schiffe regelmässig geprüft werden.
- **FR-015:** Als Inspektor möchte ich bei gravierenden Beanstandungen per Mail eine Nachinspektion nach einem Jahr beantragen, damit Mängel zeitnah erneut geprüft werden.
- **FR-016:** Als Zulassungsstelle möchte ich mit jeder Verfügung eine Rechnung versenden, damit die Gebühr geschuldet ist.
- **FR-017:** Als BAHT möchte ich Zustellnachweise im Sub-Dossier des Schiffs ablegen, damit die Zustellung der Verfügungen belegt ist.
- **FR-018:** Als BAHT möchte ich eine gelöschte Zulassungsnummer für 5 Jahre sperren, damit derselbe Eigner sie später wieder erhalten kann.
- **FR-019:** Obsolete (Eigner haben keinen Zugang zur Anwendung, siehe C-009).
- **FR-020:** Obsolete (Inspektoren haben keinen Zugang zur Anwendung, siehe C-009).
- **FR-021:** Als Zulassungsstelle möchte ich alle Schiffe, Dossiers und Konten sehen, damit ich Anträge und Verfügungen bearbeiten kann.
- **FR-022:** Als Eigner möchte ich die Behebung eines Mangels per Mail melden und bei einem schweren Mangel den Werftbericht beilegen, damit die Behebung dokumentiert ist und der Inspektor das Schiff in einer Nachkontrolle abschliessend beurteilen kann.
- **FR-023:** Als Eigner und als Inspektor möchte ich nach jeder Änderung meiner Daten die aktuelle Dokumentation per Mail erhalten, damit ich den erfassten Stand prüfen kann.
- **FR-024:** Als Zulassungsstelle möchte ich bei unvollständigen Angaben das System den Absender per Mail um die fehlenden Angaben bitten lassen, damit ich sie nach Eingang der Antwort nachtragen kann.
- **FR-025:** Als Inspektor möchte ich mit einer Mail an zulassung@baht.ch mein Konto eröffnen lassen, damit die Zulassungsstelle mir Schiffe der mir zugeteilten Seen zuweisen kann.
- **FR-026:** Als Eigner und als Inspektor möchte ich Änderungen meiner Kontodaten, zum Beispiel eine neue Adresse, eine Telefonnummer oder andere Seen, per Mail melden, damit meine Daten aktuell bleiben.

## Non-functional requirements
- **NFR-001:** Die Anwendung übermittelt jeden Abend um 18:00 Uhr einen Report mit Debitoren- und Rechnungsdaten an SAP. Daten, die nach dem Lauf gesichert werden, sind im nächsten Lauf enthalten.
- **NFR-002:** Die Anwendung ist für ihre Benutzer (Zulassungsstelle) von Montag bis Freitag zwischen 07:00 und 19:00 Uhr verfügbar. Ausserhalb dieser Zeiten wird die Verfügbarkeit nicht garantiert; die Anwendung wird aber nicht aktiv gesperrt. Für den Mailempfang an zulassung@baht.ch gilt keine Verfügbarkeitsanforderung dieser Spezifikation.

## Constraints
- **C-001:** Die Rechnung ist innert 30 Tagen nach Rechtskraft der Verfügung zu bezahlen; Inkasso, Mahnwesen und das Stoppen der Frist bei einer Einsprache liegen in SAP.
- **C-002:** Die Gebühr der Zulassung richtet sich nach Gewicht und Klasse des Schiffs (Motorboot, Segelboot). Änderungen und Löschungen kosten pauschal CHF 50.00. Inspektionen werden nach Stundenaufwand verrechnet; bei Nachprüfung, Nachinspektion und Nachkontrolle kommt die Pauschale von CHF 50.00 für den administrativen Aufwand hinzu (Stundensatz und Gebühren gemäss C-012).
- **C-003:** Die positive Verfügung trägt eine elektronische Signatur (PDF) und wird in der Regel per Mail versendet; die negative Verfügung wird per Einschreiben versendet. Eine Löschung von Amtes wegen oder auf Antrag des Inspektors wird per Einschreiben versendet.
- **C-004:** Die Nachprüfung findet in der Regel alle 2 Jahre statt; bei gravierenden Beanstandungen kann der Inspektor sie nach 1 Jahr beantragen; der Eigner plant sie innert 3 Monaten nach der Aufforderung.
- **C-005:** Das Einspracheverfahren und die Kapitänszulassung sind nicht Teil der Anwendung.
- **C-006:** Zehn Jahre nach der Löschung wird das Sub-Dossier des Schiffs ins Archiv verschoben; das Archiv ist ausserhalb der Anwendung und wird vom Archiv verwaltet.
- **C-007:** Daten zum Eigner und zu den Inspektionen sind geschützt. Eigner und Inspektoren haben keinen Zugang zur Anwendung. Auskünfte zu einzelnen Angaben der Zulassung an Dritte erfolgen auf Anfrage ausserhalb der Anwendung (kein Zugriff für die Öffentlichkeit).
- **C-008:** Der Eigner hat für die Behebung eines Mangels 30 Tage Zeit, bei leichtem wie bei schwerem Mangel. Gelingt die Behebung innerhalb dieser Frist, führt der Mangel nicht zur Ablehnung. Hält er die Frist nicht ein, gilt juristisch die Zulassung als erloschen; das System löst nichts aus.
- **C-009:** Eigner und Inspektor kommunizieren ausschliesslich per Mail mit zulassung@baht.ch. Die Absenderadresse gilt als identifiziert. Spam-Abwehr und die Sperrung von Absendern liegen im Mailserver, ausserhalb der Anwendung. ASSUMPTION (bestätigt am 2026-12-02): Es gelangen nur vertrauenswürdige Absender durch.
- **C-010:** Die Zulassungsstelle erfasst die Angaben aus eingehenden Mails manuell. Eine Automatisierung (zum Beispiel mit KI) ist ein späterer Ausbauschritt und nicht Teil dieser Spezifikation.
- **C-011:** Rückrufe und Telefonate finden ausserhalb der Anwendung statt und werden nicht erfasst.
- **C-012:** Gebühren und Stundensatz sind in einer Verordnung für alle gleich festgelegt und werden als konfigurative Werte hinterlegt.
- **C-013:** Führt der Eigner die Nachprüfung nicht fristgerecht durch, verliert das Schiff juristisch die Zulassung. Das System löst nichts aus und informiert weder Inspektor noch Hafen. Kontrollen vor Ort sind nicht Teil der Zulassung (andere Sektion).
