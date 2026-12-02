# Use Case: Verfügung erlassen

## Overview

**Use Case ID:** UC-006
**Use Case Name:** Verfügung erlassen
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner (per Mail), Hafen (per Mail)
**Goal:** Die Zulassungsstelle erlässt über einen Zulassungsantrag eine rechtsgültige Verfügung mit Rechnung, damit der Eigner eine Entscheidung erhält und der Hafen weiss, ob das Schiff an seiner Anlegestelle liegen darf.
**Trigger:** Das Abnahmeprotokoll mit dem Antrag des Inspektors zu einem Zulassungsantrag liegt vor (UC-004).
**Status:** Approved
**Requirements:** [FR-006, FR-007, FR-008, FR-013, FR-016, FR-017, FR-018, C-001, C-002, C-003, C-012](../requirements.md)

## Preconditions

- Ein Zulassungsantrag im Status «in Inspektion» mit Abnahmeprotokoll besteht (UC-004).

## Main Success Scenario

1. Die Zulassungsstelle erfasst die positive Verfügung mit Begründung und die Frist der Rechnung.
2. Das System validates, dass zum Antrag ein Abnahmeprotokoll mit dem Antrag des Inspektors vorliegt (BR-001).
3. Das System vergibt die Zulassungsnummer (BR-002) und legt die Zulassung mit dem Datum der nächsten Inspektion aus dem Abnahmeprotokoll an.
4. Das System erzeugt die Verfügung aus der Vorlage mit Rechtsmittelbelehrung, die Rechnung sowie Zulassungsausweis und Schild (BR-003, BR-004, BR-005).
5. Die Zulassungsstelle signiert die Verfügung elektronisch und legt sie im System ab.
6. Das System sendet dem Eigner per Mail die signierte Verfügung mit der Rechnung und der Einladung zur Abholung von Zulassungsausweis und Schild, legt den Zustellnachweis im Sub-Dossier Schiff ab und setzt den Antrag auf «entschieden».
7. Das System informiert den Hafen per Mail über die Zulassung mit Schiffsname, Zulassungsnummer und Anlegestelle.

## Alternative Flows

### A1: Negative Verfügung

**Trigger:** Die Zulassungsstelle erfasst eine negative Verfügung (step 1)
**Flow:**

1. Das System erzeugt die negative Verfügung aus der Vorlage mit Rechtsmittelbelehrung und die Rechnung (BR-003, BR-004).
2. Die Zulassungsstelle versendet die Verfügung mit der Rechnung per Einschreiben und legt die Verfügung im System ab.
3. Das System setzt den Antrag auf «entschieden» und informiert den Hafen per Mail über die Ablehnung mit Schiffsname und Anlegestelle.
4. Use case ends.

### A2: Abnahmeprotokoll fehlt

**Trigger:** Das System stellt fest, dass zum Antrag kein Abnahmeprotokoll mit Antrag des Inspektors vorliegt (step 2)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass die Verfügung nicht erlassen werden kann.
2. Use case ends.

## Postconditions

### Success Postconditions

- Bei positiver Verfügung besteht die Zulassung mit eindeutiger Zulassungsnummer und Datum der nächsten Inspektion.
- Zulassungsausweis und Schild liegen zur Übergabe bereit (UC-007).
- Die Verfügung und die Rechnung sind erzeugt, abgelegt und dem Eigner zugestellt beziehungsweise per Einschreiben versendet.
- Bei Mailversand liegt der Zustellnachweis im Sub-Dossier Schiff; bei Einschreiben folgt er mit UC-012.
- Der Antrag ist «entschieden», und der Hafen ist informiert.

### Failure Postconditions

- Es besteht weder Zulassung noch Verfügung noch Rechnung, und der Antrag bleibt unverändert.
- Es ist keine Zulassungsnummer vergeben.

## Business Rules

### BR-001: Verfügung nur mit Abnahmeprotokoll

Eine Verfügung setzt ein Abnahmeprotokoll mit dem Antrag des Inspektors voraus.

### BR-002: Zulassungsnummer

Das Seekürzel entspricht dem See der Anlegestelle zum Zeitpunkt des Antrags. Die Laufnummer vergibt das System fortlaufend je Seekürzel. Gesperrte Nummern werden nicht vergeben, ausser an den Eigner, für den sie reserviert sind (FR-018).

### BR-003: Gebührenbemessung

Die Gebühr der Zulassung richtet sich nach Klasse und Gewichtsstufe des Schiffs, die Inspektion nach Stundenaufwand mal Stundensatz (C-002). Beide Werte sind konfigurativ (C-012).

### BR-004: Zahlungsfrist

Die Frist der Rechnung beträgt 30 Tage ab Rechtskraft der Verfügung (C-001). Die Zulassungsstelle berechnet und erfasst sie.

### BR-005: Inhalt von Ausweis und Schild

Der Zulassungsausweis enthält Zulassungsnummer, Schiffsname, Klasse, Name und Adresse des Eigners, Zugelassen am und Nächste Inspektion fällig am. Das Schild trägt nur die Zulassungsnummer.
