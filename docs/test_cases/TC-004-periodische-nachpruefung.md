# Test Case: Periodische Nachprüfung

**Test Case ID:** TC-004
**Goal:** Das System löst die Nachprüfung genau einmal aus, und der feste Inspektor schliesst sie ab.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Zulassung ZUR-00001 (Schiff «Seestern», Eigner Anna Muster) ist aktiv, die nächste Inspektion ist fällig am 15.03.2029, der Inspektor am Schiff ist Peter Keller.

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Nachprüfung auslösen | Der nächtliche Lauf legt einen Antrag «Nachprüfung» an und informiert Eigner und Inspektor. | Lauf am 15.12.2028; Mail an Anna Muster und Peter Keller mit Schiffsname, Nummer, Fälligkeit und Kontaktdaten | [UC-010](../use_cases/UC-010-nachpruefung-ausloesen.md) |
| 2 | Zweiter Lauf | Der nächste Lauf legt keinen zweiten Antrag an. | Lauf am 16.12.2028 | [UC-010](../use_cases/UC-010-nachpruefung-ausloesen.md) |
| 3 | Abnahme erfassen | Der Inspektor meldet das Ergebnis der Nachprüfung. | Periodische Nachprüfung; Aufwand 2 Stunden; nächste Inspektion 15.03.2031 | [UC-004](../use_cases/UC-004-schiff-abnehmen.md) |
| 4 | Verfügung und Rechnung zustellen | Die Zulassungsstelle stellt Verfügung und Rechnung zu. | Pauschale CHF 50.00 plus 2 Stunden Aufwand | [UC-004](../use_cases/UC-004-schiff-abnehmen.md) (A4) |

## Expected end state
- Zur Fälligkeit 15.03.2029 besteht genau ein Antrag «Nachprüfung»; er ist «entschieden».
- «Nächste Inspektion fällig am» ist der 15.03.2031.
- Anna Muster hat Verfügung und Rechnung erhalten; der Zustellnachweis liegt im Sub-Dossier Schiff.
