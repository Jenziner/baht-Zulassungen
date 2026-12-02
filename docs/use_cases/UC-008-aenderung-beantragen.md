# Use Case: Änderung beantragen

## Overview

**Use Case ID:** UC-008
**Use Case Name:** Änderung beantragen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner (per Mail), Neu-Eigner (per Mail), Hafen (per Mail)
**Goal:** Die Zulassungsstelle führt eine beantragte Änderung an einer aktiven Zulassung nach und verfügt sie, damit die Daten des Schiffs aktuell sind und der Eigner eine rechtsgültige Verfügung hat.
**Trigger:** Eine Mail des Eigners mit einem Änderungsantrag trifft bei zulassung@baht.ch ein. Bei einem Übertrag ist es die Meldung des bisherigen Eigners.
**Status:** Approved
**Requirements:** [FR-009, FR-013, FR-016, FR-017, FR-018, FR-023, C-001, C-002, C-003, C-009, C-010, C-012](../requirements.md)

## Preconditions

- Die Zulassung ist aktiv.
- Bei einem Übertrag hat der Neu-Eigner ein Konto (UC-001).

## Main Success Scenario

1. Die Zulassungsstelle erfasst den Änderungsantrag mit Gegenstand und neuer Anlegestelle.
2. Das System validates, dass der Absender der Eigner des Schiffs ist (BR-001).
3. Das System validates, dass die neue Anlegestelle zu einem Hafen am See der Zulassung gehört (BR-002).
4. Das System speichert die neue Anlegestelle am Schiff.
5. Das System erzeugt die Verfügung aus der Vorlage «Änderung/Löschung» mit Rechtsmittelbelehrung und die Rechnung über die Pauschale CHF 50.00 (BR-003).
6. Die Zulassungsstelle erfasst die Frist der Rechnung, signiert die Verfügung elektronisch und legt sie ab.
7. Das System sendet dem Eigner per Mail die Verfügung mit der Rechnung und der Bestätigung der erfassten Daten, legt den Zustellnachweis im Sub-Dossier Schiff ab und setzt den Antrag auf «entschieden».
8. Bei einem Hafenwechsel informiert das System den bisherigen und den neuen Hafen per Mail (BR-004).

## Alternative Flows

### A1: Absender ist nicht der Eigner

**Trigger:** Das System stellt fest, dass der Absender nicht der Eigner des Schiffs ist (step 2)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass die Mail keinem Schiff zugeordnet werden kann.
2. Use case ends.

### A2: Anlegestelle passt nicht zum See

**Trigger:** Das System stellt fest, dass die neue Anlegestelle nicht zu einem Hafen am See der Zulassung gehört (step 3)
**Flow:**

1. Das System bittet den Eigner per Mail um eine Anlegestelle an einem Hafen am See der Zulassung.
2. Use case ends.

### A3: Eigentümerwechsel mit Übertrag

**Trigger:** Der Antrag betrifft einen Eigentümerwechsel mit Übertrag (step 1)
**Flow:**

1. Die Zulassungsstelle legt die Meldung des bisherigen Eigners im Sub-Dossier Schiff ab und erfasst den Neu-Eigner.
2. Das System validates, dass der Absender der bisherige Eigner ist (BR-001) und dass der Neu-Eigner ein Konto hat (BR-005).
3. Das System ordnet das Schiff dem Neu-Eigner zu und behält die Zulassungsnummer.
4. Das System leert «Ausgegeben am», damit ein neuer Zulassungsausweis für den Neu-Eigner ausgegeben werden kann (UC-007).
5. Use case continues at step 5. Die Verfügung und die Rechnung gehen an den Neu-Eigner.

### A4: Seewechsel

**Trigger:** Der Antrag betrifft einen Seewechsel (step 1)
**Flow:**

1. Die Zulassungsstelle erfasst die neue Anlegestelle und entscheidet, ob die Laufnummer mit dem neuen Seekürzel behalten oder eine neue Laufnummer vergeben wird.
2. Das System validates, dass die gewählte Kombination aus Seekürzel und Laufnummer frei ist (BR-006).
3. Das System ordnet die neue Zulassungsnummer zu, sperrt die alte Nummer für 5 Jahre und reserviert sie für den Eigner (FR-018).
4. Die Zulassungsstelle weist dem Schiff den Inspektor des neuen Sees neu zu.
5. Das System leert «Ausgegeben am», damit neuer Zulassungsausweis und neues Schild ausgegeben werden können (UC-007).
6. Das System informiert den bisherigen und den neuen Hafen per Mail.
7. Use case continues at step 5.

## Postconditions

### Success Postconditions

- Die Änderung ist am Schiff und in der Zulassung nachgeführt.
- Die Verfügung und die Rechnung (CHF 50.00) sind erzeugt und zugestellt, und der Zustellnachweis liegt im Sub-Dossier Schiff.
- Der Antrag ist «entschieden».
- Bei Übertrag oder Seewechsel liegt ein neuer Zulassungsausweis (beim Seewechsel auch ein neues Schild) zur Ausgabe bereit.
- Betroffene Häfen sind informiert.

### Failure Postconditions

- Es ist keine Änderung gespeichert, und Schiff und Zulassung bleiben unverändert.
- Es besteht weder Verfügung noch Rechnung, und keine Nummer ist vergeben oder gesperrt.

## Business Rules

### BR-001: Nur der Eigner beantragt

Eine Änderung nimmt nur der Eigner entgegen, bei Übertrag der bisherige Eigner. Eine Inspektion löst die Änderung nicht aus.

### BR-002: Anlegestelle am See der Zulassung

Die Anlegestelle gehört zu einem Hafen am See der Zulassung. Ein Seewechsel folgt dem Ablauf A4.

### BR-003: Pauschale

Jede Änderung kostet CHF 50.00 pauschal (C-002, C-012). Eine Ablehnung ist nicht Teil der Spezifikation, und die Verfügung ist immer positiv.

### BR-004: Hafenmeldung

Das System informiert den Hafen bei einem Hafenwechsel oder Seewechsel (FR-013). Bei einer neuen Anlegestelle im selben Hafen und bei einer Adressänderung (UC-011) gibt es keine Hafenmeldung.

### BR-005: Konto des Neu-Eigners

Bei einem Übertrag hat der Neu-Eigner vorher ein Konto (UC-001). Die Zustimmung des Neu-Eigners prüft das System nicht.

### BR-006: Eindeutige Nummer

Seekürzel plus Laufnummer sind eindeutig. Gesperrte Nummern werden nicht vergeben, ausser an den Eigner, für den sie reserviert sind. Welche Nummer vergeben wird, entscheidet die Zulassungsstelle.
