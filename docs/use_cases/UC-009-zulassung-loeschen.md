# Use Case: Zulassung löschen

## Overview

**Use Case ID:** UC-009
**Use Case Name:** Zulassung löschen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner (per Mail), Inspektor (per Mail), Hafen (per Mail)
**Goal:** Die Zulassungsstelle verfügt die Löschung einer Zulassung und vollzieht sie mit Eintritt der Rechtskraft, damit nur geprüfte Schiffe zugelassen bleiben und die Nummer gesperrt ist.
**Trigger:** Eine Mail des Eigners mit Löschantrag trifft ein, oder eine Mail des Inspektors mit Löschantrag (Schiff nicht mehr verkehrstauglich), oder die Zulassungsstelle entscheidet von Amtes wegen.
**Status:** Approved
**Requirements:** [FR-010, FR-011, FR-012, FR-013, FR-016, FR-017, FR-018, C-001, C-002, C-003, C-005, C-006, C-012](../requirements.md)

## Preconditions

- Die Zulassung ist aktiv.
- Die Zulassungsstelle hat sichergestellt, dass zum Schiff keine Anträge mehr offen sind (BR-002).

## Main Success Scenario

1. Die Zulassungsstelle erfasst den Löschantrag mit Löschgrund «Eigner».
2. Das System validates, dass der Absender der Eigner des Schiffs ist (BR-001).
3. Das System erzeugt die Verfügung aus der Vorlage «Änderung/Löschung» mit Rechtsmittelbelehrung und die Rechnung über die Pauschale CHF 50.00 (BR-003).
4. Die Zulassungsstelle erfasst die Frist der Rechnung, signiert die Verfügung elektronisch und legt sie ab.
5. Das System sendet dem Eigner per Mail die Verfügung mit Rechnung und der Bestätigung der erfassten Daten und legt den Zustellnachweis im Sub-Dossier Schiff ab.
6. Nach Eintritt der Rechtskraft erfasst die Zulassungsstelle das Datum der Rechtskraft. Diese Erfassung ist ein neuer Trigger desselben Use Cases.
7. Das System setzt die Zulassung auf «gelöscht» mit dem Löschdatum (Rechtskraft) und dem Löschgrund.
8. Das System sperrt die Nummer für 5 Jahre und reserviert sie für den bisherigen Eigner (BR-004).
9. Das System setzt «Gelöscht am» im Sub-Dossier Schiff (Start der 10 Jahre bis zur Archivierung, C-006).
10. Das System informiert den Hafen per Mail über die Löschung mit Schiffsname, Zulassungsnummer und Anlegestelle.

## Alternative Flows

### A1: Löschung von Amtes wegen oder auf Antrag des Inspektors

**Trigger:** Die Löschung erfolgt von Amtes wegen oder auf Antrag des Inspektors (step 1)
**Flow:**

1. Die Zulassungsstelle entscheidet nach Ermessen und erfasst den Löschgrund «Amt» oder «Inspektor» mit Begründung.
2. Bei einem Antrag des Inspektors validates das System, dass der Absender ein Inspektor des Sees ist (BR-001). Ist er es nicht, informiert das System die Zulassungsstelle, und der Use Case endet.
3. Die Zulassungsstelle versendet die Verfügung mit der Rechnung per Einschreiben (C-003) und legt sie im System ab.
4. Die Zulassungsstelle legt den Zustellnachweis in UC-012 ab.
5. Use case continues at step 6.

### A2: Absender ist nicht der Eigner

**Trigger:** Das System stellt fest, dass der Absender nicht der Eigner des Schiffs ist (step 2)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass die Mail keinem Schiff zugeordnet werden kann.
2. Use case ends.

### A3: Verfügung wird nicht rechtskräftig

**Trigger:** Die Verfügung wird auf Einsprache aufgehoben (before step 6)
**Flow:**

1. Die Zulassungsstelle vermerkt die Aufhebung im Sub-Dossier Schiff. Das Einspracheverfahren liegt ausserhalb der Anwendung (C-005).
2. Use case ends.

## Postconditions

### Success Postconditions

- Die Zulassung ist «gelöscht» mit Löschdatum (Rechtskraft) und Löschgrund.
- Die Nummer ist 5 Jahre gesperrt und für den bisherigen Eigner reserviert.
- Die Verfügung, die Rechnung (CHF 50.00) und der Zustellnachweis liegen im Sub-Dossier Schiff.
- Der Hafen ist informiert. Der Vollzug der Schildeinziehung liegt ausserhalb des Systems.

### Failure Postconditions

- Die Zulassung bleibt aktiv, und es besteht weder Verfügung noch Rechnung noch Sperre.
- Bei einer Einsprache bleiben Verfügung und Rechnung im Dossier, und die Zulassung bleibt aktiv.

## Business Rules

### BR-001: Wer die Löschung beantragt

Löschanträge nimmt nur der Eigner des Schiffs oder ein Inspektor des Sees entgegen. Von Amtes wegen entscheidet die Zulassungsstelle nach Ermessen. Auch ein Antrag des Inspektors wird nach Ermessen beurteilt.

### BR-002: Nichts bleibt offen

Die Zulassungsstelle stellt sicher, dass nach der Löschung nichts mehr offen ist. Das System prüft das nicht.

### BR-003: Verfügung und Pauschale

Jede Löschung wird verfügt und kostet CHF 50.00 (C-002, C-012). Die Verfügung geht bei Antrag des Eigners per Mail mit Signatur, bei Löschung von Amtes wegen oder auf Antrag des Inspektors per Einschreiben.

### BR-004: Rechtskraft und Sperre

Die Löschung gilt ab Rechtskraft. Die Nummer wird für 5 Jahre gesperrt und nur an den bisherigen Eigner vergeben (FR-018), bei jedem Löschgrund.
