# Use Case: Ausweis und Schild ausgeben

## Overview

**Use Case ID:** UC-007
**Use Case Name:** Ausweis und Schild ausgeben
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner
**Goal:** Die Zulassungsstelle übergibt Zulassungsausweis und Schild an den Eigner oder dessen Bevollmächtigten, damit der Eigner sein Schiff einwassern darf.
**Trigger:** Der Eigner oder ein Bevollmächtigter erscheint im Amt zur Abholung von Zulassungsausweis und Schild.
**Status:** Approved
**Requirements:** [FR-007, FR-008](../requirements.md)

## Preconditions

- Die Zulassung besteht, und Zulassungsausweis und Schild liegen zur Übergabe bereit (UC-006 oder UC-008).

## Main Success Scenario

1. Die Zulassungsstelle prüft die Berechtigung der abholenden Person (BR-001).
2. Die Zulassungsstelle erfasst die Ausgabe von Zulassungsausweis und Schild.
3. Das System validates, dass Zulassungsausweis und Schild noch nicht ausgegeben wurden (BR-002).
4. Die Zulassungsstelle übergibt Zulassungsausweis und Schild.
5. Das System vermerkt das Datum der Ausgabe in der Zulassung.

## Alternative Flows

### A1: Person ist nicht berechtigt

**Trigger:** Die Zulassungsstelle stellt fest, dass die Person weder Eigner noch Bevollmächtigter ist (step 1)
**Flow:**

1. Die Zulassungsstelle verweigert die Ausgabe.
2. Use case ends.

### A2: Bereits ausgegeben

**Trigger:** Das System stellt fest, dass Zulassungsausweis und Schild schon ausgegeben wurden (step 3)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass die Ausgabe schon erfolgt ist.
2. Use case ends.

## Postconditions

### Success Postconditions

- Zulassungsausweis und Schild sind an den Berechtigten übergeben.
- Die Zulassung trägt das Datum der Ausgabe.

### Failure Postconditions

- Es ist keine Ausgabe vermerkt, und die Zulassung bleibt unverändert.

## Business Rules

### BR-001: Berechtigung zur Abholung

Abholen darf der Eigner persönlich oder eine Person mit Vollmacht des Eigners. Vorweisen der Vollmacht genügt; sie wird nicht im System abgelegt.

### BR-002: Einmalige Ausgabe je Nummer und Eigner

Zulassungsausweis und Schild werden je Zulassungsnummer und Eigner einmal ausgegeben. Nach einem Übertrag (neuer Eigner) oder einem Seewechsel (neue Nummer) leert UC-008 das Datum der Ausgabe, und die Ausgabe gilt erneut. Ersatz bei Verlust ist nicht Teil der Spezifikation.
