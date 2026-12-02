# Use Case: Kontodaten ergänzen

## Overview

**Use Case ID:** UC-011
**Use Case Name:** Kontodaten ergänzen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner (per Mail), Inspektor (per Mail)
**Goal:** Die Zulassungsstelle trägt Ergänzungen und Änderungen der Kontodaten aus der Mail des Eigners oder Inspektors nach, damit das Konto vollständig und aktuell ist.
**Trigger:** Eine Mail des Eigners oder Inspektors mit geänderten Kontodaten trifft bei zulassung@baht.ch ein, oder die Antwort auf die Nachfrage des Systems nach fehlenden Angaben.
**Status:** Approved
**Requirements:** [FR-023, FR-024, FR-026, C-009, C-010, C-011, NFR-001](../requirements.md)

## Preconditions

- Zur Mailadresse des Absenders besteht ein Hauptdossier mit der Rolle Eigner oder Inspektor (UC-001, UC-002).

## Main Success Scenario

1. Die Zulassungsstelle erfasst aus der Mail die Kontodaten: Name, Adresse und Telefonnummer, beim Inspektor zusätzlich die Seen.
2. Das System validates, dass zur Mailadresse des Absenders ein Hauptdossier besteht (BR-001).
3. Das System validates, dass beim Eigner Name und Adresse ausgefüllt sind und dass Seen nur beim Inspektor erfasst werden (BR-002, BR-003).
4. Das System speichert die Kontodaten im Hauptdossier und die Seen beim Inspektor.
5. Das System legt die Mail im passenden Sub-Dossier ab (Eigner-Administration oder Inspektor-Administration).
6. Das System sendet dem Absender per Mail die Bestätigung der erfassten Daten (BR-004).

## Alternative Flows

### A1: Kein Hauptdossier zur Absenderadresse

**Trigger:** Das System stellt fest, dass zur Absenderadresse kein Hauptdossier besteht (step 2)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass die Mail keinem Konto zugeordnet werden kann.
2. Die Mail bleibt liegen, und die Zulassungsstelle eröffnet bei Bedarf das Konto (UC-001 oder UC-002) oder weist die Mail manuell zu.
3. Use case ends.

### A2: Angaben beim Eigner bleiben unvollständig

**Trigger:** Das System stellt fest, dass beim Eigner Name oder Adresse fehlt (step 3)
**Flow:**

1. Das System speichert nichts und bittet den Absender per Mail um die fehlenden Angaben (FR-024).
2. Die Antwort ist ein neuer Trigger dieses Use Cases.
3. Use case ends.

## Postconditions

### Success Postconditions

- Die Kontodaten sind im Hauptdossier gespeichert, bei Inspektoren auch die Seen.
- Die Mail liegt im Sub-Dossier der Rolle.
- Der Absender hat die Bestätigung erhalten.
- Die geänderte Adresse geht mit dem nächsten Abendlauf an SAP (NFR-001).

### Failure Postconditions

- Es sind keine Daten geändert.
- Die Mail ist im Sub-Dossier abgelegt oder bleibt als nicht zugeordneter Eingang liegen.

## Business Rules

### BR-001: Bestehendes Hauptdossier

Kontodaten werden nur zu einem bestehenden Hauptdossier erfasst. Die Mailadresse (C-009) identifiziert den Absender. Der Wechsel der Mailadresse liegt ausserhalb der Spezifikation.

### BR-002: Pflichtangaben beim Eigner

Beim Eigner sind Name und Adresse Pflicht (UC-001 BR-002).

### BR-003: Seen nur beim Inspektor

Seen gehören nur zum Inspektor. Ein Entzug von Seen prüft das System nicht. Fälle mit zugewiesenen Schiffen löst die Zulassungsstelle organisatorisch.

### BR-004: Keine Verfügung

Es gibt keine Verfügung und keine Pauschale, nur die Bestätigung der erfassten Daten (FR-023).
