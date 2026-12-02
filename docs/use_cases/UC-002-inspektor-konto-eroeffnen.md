# Use Case: Inspektor-Konto eröffnen

## Overview

**Use Case ID:** UC-002
**Use Case Name:** Inspektor-Konto eröffnen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Inspektor (per Mail)
**Goal:** Die Zulassungsstelle eröffnet aus der Mail eines Inspektors dessen Inspektor-Konto, damit sie ihm Schiffe der ihm zugeteilten Seen zuweisen kann.
**Trigger:** Eine Mail eines Absenders, der noch nicht als Inspektor geführt wird, trifft bei zulassung@baht.ch ein.
**Status:** Approved
**Requirements:** [FR-025, FR-023, C-009, C-010](../requirements.md)

## Preconditions

- Die Mail ist bei zulassung@baht.ch eingegangen und liegt der Zulassungsstelle vor (C-009).

## Main Success Scenario

1. Die Zulassungsstelle erfasst die Absenderadresse und die in der Mail enthaltenen Angaben des Inspektors, dazu die Seen, falls sie ihm welche zuteilt.
2. Das System validates, dass die Absenderadresse noch nicht als Inspektor geführt wird (UC-001 BR-001).
3. Das System legt das Hauptdossier des Absenders mit neuer UID und das Sub-Dossier Inspektor-Administration an.
4. Das System legt die Mail im Sub-Dossier Inspektor-Administration ab.
5. Das System sendet dem Inspektor per Mail eine Bestätigung der erfassten Daten.

## Alternative Flows

### A1: Absender wird bereits als Inspektor geführt

**Trigger:** Das System stellt fest, dass die Absenderadresse schon als Inspektor geführt wird (step 2)
**Flow:**

1. Das System legt die Mail im Sub-Dossier Inspektor-Administration des bestehenden Hauptdossiers ab.
2. Use case ends.

### A2: Absender hat bereits ein Hauptdossier als Eigner

**Trigger:** Das System stellt fest, dass zur Absenderadresse schon ein Hauptdossier besteht (step 3)
**Flow:**

1. Das System legt im bestehenden Hauptdossier das Sub-Dossier Inspektor-Administration an.
2. Use case continues at step 4.

## Postconditions

### Success Postconditions

- Zur Absenderadresse besteht genau ein Hauptdossier mit UID und dem Sub-Dossier Inspektor-Administration.
- Die Mail liegt im Sub-Dossier Inspektor-Administration.
- Der Inspektor hat eine Bestätigung der erfassten Daten erhalten.
- Sind ihm Seen zugeteilt, kann die Zulassungsstelle ihm Schiffe dieser Seen zuweisen.

### Failure Postconditions

- Es entsteht kein zweites Hauptdossier zur selben Mailadresse, und die Daten des bestehenden Hauptdossiers bleiben unverändert.
- Die eingegangene Mail ist abgelegt.

## Business Rules

Keine eigenen Business Rules. Es gilt UC-001 BR-001.
