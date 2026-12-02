# Use Case: Zulassung beantragen

## Overview

**Use Case ID:** UC-003
**Use Case Name:** Zulassung beantragen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner (per Mail)
**Goal:** Die Zulassungsstelle erfasst aus der Mail eines Eigners dessen Zulassungsantrag und weist dem Schiff einen Inspektor fest zu, damit das Schiff abgenommen werden kann.
**Trigger:** Eine Mail eines Eigners mit einem Zulassungsantrag oder mit ergänzten Angaben dazu trifft bei zulassung@baht.ch ein.
**Status:** Approved
**Requirements:** [FR-003, FR-023, FR-024, C-009, C-010](../requirements.md)

## Preconditions

- Der Absender wird als Eigner geführt (UC-001).
- Seen, Häfen und Anlegestellen sind als Stammdaten erfasst.

## Main Success Scenario

1. Die Zulassungsstelle erfasst die Angaben zum Schiff sowie See und Anlegestelle aus der Mail.
2. Das System validates, dass die Angaben zum Schiff vollständig sind (BR-001).
3. Das System validates, dass die Anlegestelle zu einem Hafen am gewählten See gehört (BR-002).
4. Das System legt das Schiff mit seinem Sub-Dossier Schiff im Hauptdossier des Eigners und den Zulassungsantrag mit Status «offen» an und legt die Mail im Sub-Dossier Schiff ab.
5. Die Zulassungsstelle weist dem Schiff einen Inspektor zu.
6. Das System validates, dass der Inspektor dem See des Antrags zugeteilt (BR-003) und nicht der Eigner des Schiffs ist (BR-004).
7. Das System setzt den Antrag auf den Status «in Inspektion» und hält den Inspektor im Antrag und am Schiff fest.
8. Das System sendet dem Eigner per Mail eine Bestätigung der erfassten Daten.

## Alternative Flows

### A1: Angaben zum Schiff unvollständig

**Trigger:** Das System stellt fest, dass verpflichtende Angaben fehlen (step 2)
**Flow:**

1. Das System legt die Mail im Sub-Dossier Eigner-Administration ab.
2. Das System bittet den Eigner per Mail um die fehlenden Angaben.
3. Use case ends.

### A2: Anlegestelle passt nicht zum See

**Trigger:** Das System stellt fest, dass die Anlegestelle nicht zu einem Hafen am gewählten See gehört (step 3)
**Flow:**

1. Das System legt die Mail im Sub-Dossier Eigner-Administration ab.
2. Das System bittet den Eigner per Mail, See und Anlegestelle zu korrigieren.
3. Use case ends.

### A3: Inspektor nicht zuständig

**Trigger:** Das System stellt fest, dass der Inspektor dem See des Antrags nicht zugeteilt ist (step 6)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass der Inspektor dem Antrag nicht zugewiesen werden kann.
2. Use case continues at step 5.

### A4: Inspektor ist der Eigner

**Trigger:** Das System stellt fest, dass der Inspektor der Eigner des Schiffs ist (step 6)
**Flow:**

1. Das System weist die Zulassungsstelle darauf hin, dass Inspektor und Eigner dieselbe Person sind.
2. Die Zulassungsstelle bestätigt die Zuweisung oder weist einen anderen Inspektor zu.
3. Use case continues at step 7.

## Postconditions

### Success Postconditions

- Das Schiff besteht mit seinem Sub-Dossier Schiff im Hauptdossier des Eigners, und die Mail liegt darin.
- Ein Zulassungsantrag im Status «in Inspektion» besteht. Der zugewiesene Inspektor ist im Antrag und am Schiff festgehalten und betreut das Schiff auch bei späteren Anträgen (UC-004, UC-005, UC-010).
- Der Eigner hat eine Bestätigung der erfassten Daten erhalten.
- Eine Zulassungsnummer ist noch nicht vergeben (Vergabe bei der positiven Verfügung, UC-006).

### Failure Postconditions

- Es sind weder Schiff noch Antrag gespeichert, und die Daten des Eigners bleiben unverändert.
- Die eingegangene Mail ist im Sub-Dossier Eigner-Administration abgelegt.

## Business Rules

### BR-001: Vollständigkeit der Angaben zum Schiff

Die verpflichtenden Angaben zum Schiff und zur Anlegestelle müssen vorliegen (siehe [entity_model.md](../entity_model.md), Schiff).

### BR-002: Anlegestelle am See des Antrags

Die Anlegestelle gehört zu einem Hafen am See des Antrags (siehe [entity_model.md](../entity_model.md), Schiff).

### BR-003: Zuständigkeit des Inspektors

Ein Inspektor kann einem Antrag nur zugewiesen werden, wenn er dem See des Antrags zugeteilt ist. Ein Inspektor ohne See erhält keine Zuweisung.

### BR-004: Befangenheit

Ist der Inspektor zugleich der Eigner des Schiffs, weist das System die Zulassungsstelle darauf hin. Die Zulassungsstelle entscheidet über die Zuweisung.
