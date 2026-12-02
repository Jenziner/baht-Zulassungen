# Test Case: Eigentümerwechsel mit Übertrag

**Test Case ID:** TC-006
**Goal:** Ein Schiff geht mit bestehender Nummer auf einen neuen Eigner über, und nur der neue Eigner erhält den neuen Zulassungsausweis.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Zulassung ZUR-00001 (Schiff «Seestern», Eigner Anna Muster) ist aktiv, Zulassungsausweis und Schild sind ausgegeben.

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Konto des Neu-Eigners eröffnen | Die erste Mail des Neu-Eigners eröffnet sein Konto. | Marc Beispiel, marc.beispiel@example.ch, Bahnhofstrasse 5, 8001 Zürich | [UC-001](../use_cases/UC-001-eigner-konto-eroeffnen.md) |
| 2 | Übertrag durchführen | Der bisherige Eigner meldet den Eigentümerwechsel. Das Schiff geht mit Nummer ZUR-00001 an den Neu-Eigner; Verfügung und Rechnung gehen an ihn. | Mail von Anna Muster, Neu-Eigner Marc Beispiel | [UC-008](../use_cases/UC-008-aenderung-beantragen.md) (A3) |
| 3 | Abholung durch Unberechtigte | Der bisherige Eigner erscheint ohne Vollmacht; die Ausgabe wird verweigert. | Anna Muster ohne Vollmacht | [UC-007](../use_cases/UC-007-ausweis-und-schild-ausgeben.md) (A1) |
| 4 | Ausweis übergeben | Der Neu-Eigner holt den neuen Zulassungsausweis ab. | Marc Beispiel persönlich | [UC-007](../use_cases/UC-007-ausweis-und-schild-ausgeben.md) |

## Expected end state
- Marc Beispiel ist Eigner des Schiffs «Seestern» mit Nummer ZUR-00001.
- «Ausgegeben am» trägt das Datum der Abholung durch Marc Beispiel.
- Verfügung und Rechnung (Pauschale CHF 50.00) sind an Marc Beispiel zugestellt; der Antrag ist «entschieden».
