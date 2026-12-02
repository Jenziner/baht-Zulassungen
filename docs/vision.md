# Vision: BAHT Schiffszulassung

## Purpose
Das Bundesamt für Hoch- und Tiefsee (BAHT) muss für jedes privat betriebene Schiff auf seinen Seen entscheiden können, ob es zugelassen werden darf. Die Anwendung existiert, damit die Feststellungen des Inspektors einmal als Daten erfasst werden und ohne Neuerfassung und Medienbruch zu einer rechtsgültigen Verfügung (positiv oder negativ) an den Eigner führen.

## Actors
- Zulassungsstelle: bedient als einzige Rolle die Anwendung. Sie erfasst die Mails von Eigner und Inspektor, prüft das Abnahmeergebnis, erlässt die Verfügung und stellt Zulassungsausweis und Schild aus.
- Eigner: will sein Schiff zulassen, ändern oder löschen lassen und die Zulassungsdokumente erhalten. Er kommuniziert ausschliesslich per Mail mit zulassung@baht.ch und hat keinen Zugang zur Anwendung.
- Inspektor: nimmt die ihm zugewiesenen Schiffe seines Sees ab und beantragt die Annahme oder Ablehnung. Er sendet seine Ergebnisse ausschliesslich per Mail an zulassung@baht.ch und hat keinen Zugang zur Anwendung.
- Hafen (informierte Stelle): wird über Zulassung, Ablehnung und Löschung von Schiffen an seiner Anlegestelle informiert und arbeitet nicht im System.
- SAP (Fremdsystem): erhält jeden Abend Debitoren- und Rechnungsdaten.

## Core domain nouns
- Schiff: privat betriebenes Motor- oder Segelboot, nach der Zulassung durch seine Zulassungsnummer identifiziert.
- Eigner: Person oder Organisation, die ein Schiff hält und ein Konto besitzt. Das Konto entsteht mit der ersten Mail und wird durch die Mailadresse identifiziert.
- Zulassungsantrag: Antrag des Eigners auf Erstzulassung.
- Änderungsantrag: Antrag des Eigners auf Änderung zugelassener Daten, inklusive Eigentümerwechsel.
- Inspektion: Abnahme eines Schiffs durch einen Inspektor nach den Vorgaben des BAHT.
- Abnahmeprotokoll: Datensatz einer Inspektion mit dem Antrag des Inspektors (Annahme oder Ablehnung).
- Verfügung: rechtliche Entscheidung über einen Antrag; positiv (Zulassung) oder negativ (Ablehnung).
- Zulassungsnummer: eindeutige Nummer eines zugelassenen Schiffs; nach der Löschung 5 Jahre gesperrt.
- Zulassungsausweis: Dokument als Nachweis der Zulassung (vergleichbar mit einem Fahrzeugausweis).
- Schild: Blechschild mit der Zulassungsnummer.
- Rechnung: mit jeder Verfügung versendete Gebührenforderung, zahlbar innert 30 Tagen.
- Anlegestelle: Liegeplatz des Schiffs in einem Hafen an einem See.
- Dossier: Sammlung aller Dokumente eines Schiffs, inklusive Zustellnachweisen und des Mailverkehrs.

## System boundary
**In scope:**
- Konto eröffnen für Eigner und Inspektor (durch die Zulassungsstelle aufgrund einer Mail)
- Erstzulassung (Antrag, Zuweisung Inspektor, Inspektion, Prüfung, Verfügung)
- Änderung der Zulassung, inklusive Eigentümerwechsel
- Löschung der Zulassung (durch den Eigner, von Amtes wegen bei abgelaufener Inspektion, auf Antrag des Inspektors bei fehlender Verkehrstauglichkeit)
- Periodische Nachprüfung (in der Regel alle 2 Jahre; nach 1 Jahr auf Antrag des Inspektors bei gravierenden Beanstandungen)
- Ausstellung von Zulassungsausweis und Schild, Einladung zur Abholung
- Versand von Verfügungen und Benachrichtigungen, Zustellnachweise im Dossier
- Nachfrage fehlender Angaben per Mail und automatischer Versand der Dokumentation nach jeder Änderung
- Rechnungsdaten und nächtlicher Report an SAP
- Sperrung der Zulassungsnummer für 5 Jahre nach der Löschung

**Out of scope:**
- Direkter Zugang von Eigner und Inspektor zur Anwendung
- Automatische Auswertung eingehender Mails (zum Beispiel mit KI); späterer Ausbauschritt
- Spam-Abwehr und Sperrung von Absendern (Mailserver)
- Telefonische Rückrufe
- Kapitänszulassung (Berechtigung der Person, ein Schiff zu steuern)
- Einspracheverfahren gegen Verfügungen (eigene Fachanwendung)
- Inkasso, Zahlungsabwicklung und Mahnwesen (SAP)
- Datenübernahme aus der oder Schnittstelle zur Altanwendung
- Gewerblicher Schiffsbetrieb (nur privater Betrieb)

## Success in 12 months
- Das BAHT kann ein Schiff für den privaten Betrieb auf seinen Seen zulassen oder in begründeten Ausnahmefällen ablehnen, mit einer rechtsgültigen Verfügung.
- Inspektoren senden ihre Inspektionsergebnisse per Mail; die Zulassungsstelle erfasst sie direkt als Daten. Papier und Textverarbeitungsformulare sind nicht mehr im Einsatz.
- Jede Verfügung erreicht den Eigner mit einer Rechnung, und der Zustellnachweis liegt im Dossier.
- Jedes Schiff mit abgelaufener Inspektion wird ohne manuelle Listen erkannt und weiterverfolgt.
- Ein neuer Eigner eröffnet sein Konto mit einer einzigen Mail und kann danach Anträge per Mail stellen.

## Existing process / system (Brownfield only)
Nicht zutreffend. Greenfield; die Altanwendung wird bewusst nicht als Input verwendet.
