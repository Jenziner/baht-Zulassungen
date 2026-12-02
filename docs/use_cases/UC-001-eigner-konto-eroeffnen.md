# Use Case: Eigner-Konto eröffnen

## Overview

**Use Case ID:** UC-001
**Use Case Name:** Eigner-Konto eröffnen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner (per Mail)
**Goal:** Die Zulassungsstelle eröffnet aus der ersten Mail eines Absenders ein Eigner-Konto, damit der Eigner danach Geschäfte, zum Beispiel einen Zulassungsantrag, per Mail führen kann.
**Trigger:** Eine Mail eines Absenders, der noch nicht als Eigner geführt wird, trifft bei zulassung@baht.ch ein.
**Status:** Approved
**Requirements:** [FR-001, FR-023, FR-024, C-009, C-010](../requirements.md)

## Preconditions

- Die Mail ist bei zulassung@baht.ch eingegangen und liegt der Zulassungsstelle vor (C-009).

## Main Success Scenario

1. Die Zulassungsstelle erfasst die Absenderadresse und die in der Mail enthaltenen Angaben des Eigners.
2. Das System validates, dass die Absenderadresse noch nicht als Eigner geführt wird (BR-001).
3. Das System legt das Hauptdossier des Absenders mit neuer UID und das Sub-Dossier Eigner-Administration an.
4. Das System legt die Mail im Sub-Dossier Eigner-Administration ab.
5. Das System validates, dass Name und Adresse des Eigners vorliegen (BR-002).
6. Das System sendet dem Eigner per Mail eine Bestätigung der erfassten Daten.

## Alternative Flows

### A1: Absender wird bereits als Eigner geführt

**Trigger:** Das System stellt fest, dass die Absenderadresse schon als Eigner geführt wird (step 2)
**Flow:**

1. Das System legt die Mail im Sub-Dossier Eigner-Administration des bestehenden Hauptdossiers ab.
2. Use case ends.

### A2: Absender hat bereits ein Hauptdossier als Inspektor

**Trigger:** Das System stellt fest, dass zur Absenderadresse schon ein Hauptdossier besteht (step 3)
**Flow:**

1. Das System legt im bestehenden Hauptdossier das Sub-Dossier Eigner-Administration an.
2. Use case continues at step 4.

### A3: Angaben unvollständig

**Trigger:** Das System stellt fest, dass Name oder Adresse fehlen (step 5)
**Flow:**

1. Das System ergänzt die Bestätigung um die Liste der fehlenden Angaben und die Bitte, sie per Mail nachzureichen.
2. Use case continues at step 6.

## Postconditions

### Success Postconditions

- Zur Absenderadresse besteht genau ein Hauptdossier mit UID und dem Sub-Dossier Eigner-Administration.
- Die Mail liegt im Sub-Dossier Eigner-Administration.
- Der Eigner hat eine Bestätigung der erfassten Daten erhalten, bei Bedarf mit der Liste der fehlenden Angaben.

### Failure Postconditions

- Es entsteht kein zweites Hauptdossier zur selben Mailadresse, und die Daten des bestehenden Hauptdossiers bleiben unverändert.
- Die eingegangene Mail ist abgelegt.

## Business Rules

### BR-001: Eine Mailadresse, ein Hauptdossier

Eine Mailadresse gehört zu höchstens einem Hauptdossier und je Rolle zu höchstens einem Sub-Dossier (Eigner-Administration oder Inspektor-Administration).

### BR-002: Vollständigkeit der Kontodaten

Ein Eigner-Konto gilt als vollständig, wenn die fachlich verpflichtenden Angaben des Eigners vorliegen (siehe [entity_model.md](../entity_model.md), Eigner). Fehlende Angaben verhindern die Kontoeröffnung nicht.
