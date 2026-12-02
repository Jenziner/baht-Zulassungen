# Use Case: Mangelbehebung melden

## Overview

**Use Case ID:** UC-005
**Use Case Name:** Mangelbehebung melden
**Primary Actor:** Zulassungsstelle
**Secondary Actors:** Eigner (per Mail)
**Goal:** Die Zulassungsstelle erfasst aus der Mail des Eigners die Behebung der festgestellten Mängel, damit die Behebung im Sub-Dossier Schiff dokumentiert ist und der Inspektor sie in einer Nachkontrolle prüfen kann.
**Trigger:** Eine Mail des Eigners mit der Meldung der Behebung von Mängeln trifft bei zulassung@baht.ch ein.
**Status:** Approved
**Requirements:** [FR-022, FR-023, FR-024, C-008, C-009, C-010](../requirements.md)

## Preconditions

- Zum Schiff besteht eine Inspektion mit Mängeln (UC-004).
- Die Zulassung ist aktiv (UC-006).

## Main Success Scenario

1. Die Zulassungsstelle erfasst aus der Mail zu jedem gemeldeten Mangel den Prüfpunkt, die Art der Meldung und den Bericht.
2. Das System validates, dass der Absender der Eigner des Schiffs ist (BR-001).
3. Das System validates, dass zu jedem gemeldeten Prüfpunkt ein Mangel besteht, für den noch keine Mangelmeldung vorliegt (BR-002).
4. Das System validates, dass bei jedem schweren Mangel der Werftbericht beiliegt (BR-003).
5. Das System legt je Mangel eine Mangelmeldung an, legt Mail und Berichte im Sub-Dossier Schiff ab und legt, falls noch keiner besteht, einen Antrag vom Typ «Nachkontrolle» im Status «in Inspektion» mit dem Inspektor des Schiffs an (BR-004).
6. Das System sendet dem Eigner per Mail eine Bestätigung der erfassten Daten.

## Alternative Flows

### A1: Absender ist nicht der Eigner des Schiffs

**Trigger:** Das System stellt fest, dass der Absender nicht der Eigner des Schiffs ist (step 2)
**Flow:**

1. Das System informiert die Zulassungsstelle, dass die Mail keinem Schiff zugeordnet werden kann.
2. Use case ends.

### A2: Kein offener Mangel zum gemeldeten Prüfpunkt

**Trigger:** Das System stellt fest, dass zu einem gemeldeten Prüfpunkt kein Mangel ohne Mangelmeldung besteht (step 3)
**Flow:**

1. Das System legt die Mail im Sub-Dossier Schiff ab.
2. Das System bittet den Eigner per Mail, die Meldung zu den offenen Mängeln zu prüfen und neu zu senden.
3. Use case ends.

### A3: Werftbericht fehlt

**Trigger:** Das System stellt fest, dass bei einem schweren Mangel der Werftbericht fehlt (step 4)
**Flow:**

1. Das System legt die Mail im Sub-Dossier Schiff ab.
2. Das System bittet den Eigner per Mail um den Werftbericht.
3. Use case ends.

## Postconditions

### Success Postconditions

- Zu jedem gemeldeten Mangel besteht eine Mangelmeldung (Avis Eigner bei leichtem, Werftbericht bei schwerem Mangel).
- Mail und Berichte liegen im Sub-Dossier Schiff.
- Ein Antrag «Nachkontrolle» im Status «in Inspektion» besteht (UC-004).
- Der Eigner hat eine Bestätigung der erfassten Daten erhalten.

### Failure Postconditions

- Es ist keine Mangelmeldung gespeichert, und die Prüfpunkte bleiben unverändert.
- Es ist kein Antrag «Nachkontrolle» angelegt.
- Die Mail ist im Sub-Dossier Schiff abgelegt, oder sie bleibt als nicht zugeordneter Eingang bestehen, bis die Zulassungsstelle sie manuell zuweist.

## Business Rules

### BR-001: Nur der Eigner meldet

Eine Behebung wird nur vom Eigner des Schiffs entgegengenommen.

### BR-002: Mangelmeldung nur zu einem Mangel

Eine Mangelmeldung bezieht sich auf einen Prüfpunkt mit Mangel, zu dem noch keine Mangelmeldung vorliegt.

### BR-003: Werftbericht bei schwerem Mangel

Bei einem schweren Mangel gehört ein Werftbericht zur Mangelmeldung, bei einem leichten Mangel genügt der Avis des Eigners (siehe [entity_model.md](../entity_model.md), Mangelmeldung).

### BR-004: Ein offener Antrag Nachkontrolle je Schiff

Je Schiff besteht höchstens ein offener Antrag «Nachkontrolle». Weitere Meldungen führen zu diesem Antrag. Die Nachkontrolle vereinbart der Eigner direkt mit dem Inspektor, das System informiert ihn nicht.
