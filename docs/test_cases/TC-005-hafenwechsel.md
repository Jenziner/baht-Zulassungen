# Test Case: Hafenwechsel

**Test Case ID:** TC-005
**Goal:** Ein Eigner wechselt die Anlegestelle in einen anderen Hafen am selben See, und beide Häfen werden informiert.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Zulassung ZUR-00001 (Schiff «Seestern», Eigner Anna Muster, Anlegestelle «Steg B, Platz 14» im Hafen Wollishofen) ist aktiv.

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Anlegestelle am falschen See | Der Eigner nennt eine Anlegestelle an einem anderen See. Das System bittet um eine Anlegestelle am Zürichsee. | «Steg 3» im Hafen Zug (Zugersee) | [UC-008](../use_cases/UC-008-aenderung-beantragen.md) (A2) |
| 2 | Hafenwechsel durchführen | Der Eigner nennt eine Anlegestelle in einem anderen Hafen am Zürichsee. | «Steg A, Platz 3» im Hafen Küsnacht | [UC-008](../use_cases/UC-008-aenderung-beantragen.md) |

## Expected end state
- Nach Schritt 1 ist nichts geändert, und es besteht weder Verfügung noch Rechnung.
- Nach Schritt 2 liegt das Schiff an «Steg A, Platz 3» im Hafen Küsnacht.
- Verfügung und Rechnung (Pauschale CHF 50.00) sind an Anna Muster zugestellt; der Antrag ist «entschieden».
- Die Häfen Wollishofen und Küsnacht sind informiert.
- Nummer ZUR-00001 und «Ausgegeben am» sind unverändert.
