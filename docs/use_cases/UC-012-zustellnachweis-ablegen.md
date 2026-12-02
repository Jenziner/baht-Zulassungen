# Use Case: Zustellnachweis ablegen

## Overview

**Use Case ID:** UC-012
**Use Case Name:** Zustellnachweis ablegen
**Primary Actor:** Zulassungsstelle
**Goal:** Die Zulassungsstelle legt den Zustellnachweis eines Einschreibens im Sub-Dossier Schiff ab, damit die Zustellung der negativen Verfügung belegt ist.
**Trigger:** Ein Zustellnachweis zu einem Einschreiben trifft ein.
**Status:** Approved
**Requirements:** [FR-017, C-003, C-010](../requirements.md)

## Preconditions

- Eine negative Verfügung wurde per Einschreiben versendet (UC-006).

## Main Success Scenario

1. Die Zulassungsstelle erfasst den Zustellnachweis mit Zeitpunkt und Dokument zur Verfügung.
2. Das System validates, dass zur Verfügung ein Einschreiben ohne Zustellnachweis besteht (BR-001).
3. Das System legt den Zustellnachweis im Sub-Dossier Schiff ab.

## Alternative Flows

### A1: Kein Einschreiben ohne Zustellnachweis zur Verfügung

**Trigger:** Das System stellt fest, dass zur Verfügung kein Einschreiben ohne Zustellnachweis besteht (step 2)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass der Zustellnachweis keiner Verfügung zugeordnet werden kann.
2. Use case ends.

## Postconditions

### Success Postconditions

- Der Zustellnachweis liegt mit Zeitpunkt im Sub-Dossier Schiff und gehört zur Verfügung.

### Failure Postconditions

- Es ist kein Zustellnachweis gespeichert, und die Verfügung bleibt unverändert.

## Business Rules

### BR-001: Ein Nachweis je Einschreiben

Zu einer Verfügung mit Versandart Einschreiben gehört höchstens ein Zustellnachweis.
