# Use Case: Nachprüfung auslösen

## Overview

**Use Case ID:** UC-010
**Use Case Name:** Nachprüfung auslösen
**Primary Actor:** Zeitgeber
**Secondary Actors:** Eigner (per Mail), Inspektor (per Mail)
**Goal:** Das System informiert Eigner und Inspektor drei Monate vor der Fälligkeit über die anstehende Nachprüfung und legt dazu einen Antrag an, damit die beiden den Termin direkt vereinbaren können.
**Trigger:** Der nächtliche Lauf des Zeitgebers findet eine aktive Zulassung, bei der «Nächste Inspektion fällig am» in höchstens drei Monaten erreicht ist.
**Status:** Approved
**Requirements:** [FR-014, FR-023, C-004, C-008, C-013](../requirements.md)

## Preconditions

- Die Zulassung ist aktiv.
- Dem Schiff ist ein Inspektor zugewiesen.

## Main Success Scenario

1. Der Zeitgeber startet den nächtlichen Lauf.
2. Das System ermittelt die aktiven Zulassungen, bei denen die Fälligkeit in höchstens drei Monaten liegt und zu dieser Fälligkeit noch keine Nachprüfung ausgelöst wurde (BR-001).
3. Das System legt je Zulassung einen Antrag vom Typ «Nachprüfung» im Status «in Inspektion» an, mit dem Inspektor des Schiffs.
4. Das System sendet dem Eigner und dem Inspektor je eine Mail mit Schiffsname, Zulassungsnummer, Fälligkeitsdatum sowie Name und Mail des jeweils anderen (BR-002).
5. Das System legt die Mails im Sub-Dossier Schiff ab.

## Alternative Flows

### A1: Dem Schiff ist kein Inspektor zugewiesen

**Trigger:** Das System stellt fest, dass dem Schiff kein Inspektor zugewiesen ist (step 3)
**Flow:**

1. Das System legt den Antrag nicht an und informiert die Zulassungsstelle.
2. Das System prüft das Schiff beim nächsten Lauf erneut.
3. Use case ends.

## Postconditions

### Success Postconditions

- Pro fällige Zulassung besteht genau ein Antrag «Nachprüfung».
- Eigner und Inspektor haben die Information erhalten, und die Mails liegen im Sub-Dossier Schiff.

### Failure Postconditions

- Es ist kein Antrag angelegt, und es sind keine Mails versendet.
- Das System versucht es beim nächsten Lauf erneut.

## Business Rules

### BR-001: Einmal je Fälligkeit

Pro Fälligkeit löst das System genau eine Nachprüfung aus, auch wenn ein Lauf ausgefallen ist.

### BR-002: Rein informativ

Die Mail ist rein informativ. Den Termin vereinbaren Eigner und Inspektor direkt, und das System trägt ihn nicht nach. Verantwortlich ist der Eigner, nicht die Zulassungsstelle.

### BR-003: Keine Folge im System

Plant der Eigner nicht rechtzeitig, passiert im System nichts. Juristisch verliert das Schiff die Zulassung (C-013). Das System informiert weder Inspektor noch Hafen. Die Zulassung bleibt im System aktiv, bis die Zulassungsstelle sie über UC-009 löscht.
