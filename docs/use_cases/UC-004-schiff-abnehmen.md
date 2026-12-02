# Use Case: Schiff abnehmen

## Overview

**Use Case ID:** UC-004
**Use Case Name:** Schiff abnehmen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Inspektor (per Mail), Eigner (per Mail)
**Goal:** Die Zulassungsstelle erfasst das Ergebnis einer Abnahme aus der Mail des zugewiesenen Inspektors, damit sie über den Antrag verfügen kann oder die Behebung von Mängeln verfolgt wird.
**Trigger:** Eine Mail des zugewiesenen Inspektors mit dem Ergebnis einer Abnahme trifft bei zulassung@baht.ch ein.
**Status:** Approved
**Requirements:** [FR-004, FR-005, FR-014, FR-015, FR-016, FR-023, C-001, C-002, C-003, C-004, C-008, C-009, C-010, C-012](../requirements.md)

## Preconditions

- Ein Antrag im Status «in Inspektion» mit dem zugewiesenen Inspektor besteht (UC-003, UC-005 oder UC-010).

## Main Success Scenario

1. Die Zulassungsstelle erfasst aus der Mail die Art der Inspektion (Erstabnahme, periodische Nachprüfung, Nachinspektion, Nachkontrolle), die Prüfpunkte je Bereich mit Ergebnis und Bemerkung, den Aufwand in Stunden, den Antrag des Inspektors und das Datum der nächsten Inspektion.
2. Das System validates, dass der Absender der dem Antrag zugewiesene Inspektor ist (BR-001).
3. Das System validates, dass zu jedem Mangel eine Bemerkung vorliegt (BR-002).
4. Das System legt die Inspektion mit Prüfpunkten, Abnahmeprotokoll und Aufwand an und setzt bei jedem Mangel die Frist «Behebung bis» (BR-003).
5. Das System legt die Mail im Sub-Dossier Schiff ab.
6. Das System sendet dem Inspektor per Mail eine Bestätigung der erfassten Daten.

## Alternative Flows

### A1: Absender ist nicht der zugewiesene Inspektor

**Trigger:** Das System stellt fest, dass der Absender nicht der zugewiesene Inspektor ist (step 2)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass die Mail keinem Antrag zugeordnet werden kann.
2. Use case ends.

### A2: Bemerkung zu einem Mangel fehlt

**Trigger:** Das System stellt fest, dass bei einem Mangel die Bemerkung fehlt (step 3)
**Flow:**

1. Das System legt die Mail im Sub-Dossier Schiff ab.
2. Das System bittet den Inspektor per Mail um die Bemerkung zum Mangel.
3. Use case ends.

### A3: Mängel festgestellt

**Trigger:** Das System stellt fest, dass die Abnahme Mängel enthält (step 4)
**Flow:**

1. Das System sendet dem Eigner per Mail die Liste der Mängel mit den Fristen zur Behebung.
2. Use case continues at step 5.

### A4: Nachprüfung, Nachinspektion oder Nachkontrolle

**Trigger:** Die Art der Inspektion ist periodische Nachprüfung, Nachinspektion oder Nachkontrolle (step 4)
**Flow:**

1. Das System führt in der Zulassung «Nächste Inspektion fällig am» aus dem Datum im Abnahmeprotokoll nach, sofern das Protokoll ein Datum enthält.
2. Das System erzeugt die Verfügung aus der Vorlage «Änderung/Löschung» mit Rechtsmittelbelehrung und die Rechnung über die Pauschale CHF 50.00 plus den Aufwand (BR-004).
3. Die Zulassungsstelle erfasst die Frist der Rechnung, signiert die Verfügung elektronisch und legt sie ab.
4. Das System sendet dem Eigner per Mail die Verfügung mit der Rechnung, legt den Zustellnachweis im Sub-Dossier Schiff ab und setzt den Antrag auf «entschieden».
5. Use case continues at step 5.

## Postconditions

### Success Postconditions

- Die Inspektion mit ihren Prüfpunkten und dem Abnahmeprotokoll ist gespeichert.
- Jeder Mangel hat eine Frist «Behebung bis».
- Die Mail liegt im Sub-Dossier Schiff.
- Der Inspektor hat eine Bestätigung erhalten, und bei Mängeln hat der Eigner die Mängelliste erhalten.
- Bei einer Erstabnahme kann die Zulassungsstelle über den Antrag in UC-006 verfügen. Löschung und Ablehnung nach Mängeln entscheidet sie nach eigenem Ermessen (UC-009); das System löst nichts aus.
- Bei Nachprüfung, Nachinspektion oder Nachkontrolle sind das Datum der nächsten Inspektion nachgeführt und Verfügung und Rechnung zugestellt.

### Failure Postconditions

- Es ist keine Inspektion gespeichert, und der Antrag bleibt unverändert.
- Die Mail ist im Sub-Dossier Schiff abgelegt, oder sie bleibt als nicht zugeordneter Eingang bestehen, bis die Zulassungsstelle sie manuell zuweist.

## Business Rules

### BR-001: Nur der zugewiesene Inspektor

Eine Abnahme wird nur vom dem Antrag zugewiesenen Inspektor entgegengenommen.

### BR-002: Bemerkung bei Mangel

Zu jedem Mangel gehört eine Bemerkung (siehe [entity_model.md](../entity_model.md), Prüfpunkt).

### BR-003: Frist zur Behebung

Die Frist zur Behebung eines Mangels beträgt 30 Tage ab dem Datum der Inspektion (C-008).

### BR-004: Abrechnung bei Nachprüfung

Bei Nachprüfung, Nachinspektion und Nachkontrolle wird der Aufwand (Stunden mal Stundensatz) zuzüglich der Pauschale von CHF 50.00 für den administrativen Aufwand verrechnet (C-002, C-012). Die Erstabnahme wird mit der Verfügung in UC-006 abgerechnet.
