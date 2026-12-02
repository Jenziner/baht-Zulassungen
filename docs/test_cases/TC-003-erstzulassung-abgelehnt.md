# Test Case: Erstzulassung abgelehnt

**Test Case ID:** TC-003
**Goal:** Ein Zulassungsantrag wird nach negativer Abnahme per Einschreiben abgelehnt, und die Zustellung ist belegt.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Konten von Anna Muster (Eigner) und Peter Keller (Inspektor, See Zürichsee) bestehen.

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Antrag erfassen und Inspektor zuweisen | Wie TC-001 Schritte 3 und 4. | Schiff «Seestern», Peter Keller | [UC-003](../use_cases/UC-003-zulassung-beantragen.md) |
| 2 | Abnahme mit Ablehnung erfassen | Der Inspektor beantragt die Ablehnung. | Begründung «Rumpf nicht seetüchtig» | [UC-004](../use_cases/UC-004-schiff-abnehmen.md) |
| 3 | Negative Verfügung erlassen | Die Verfügung geht per Einschreiben an den Eigner; der Hafen wird über die Ablehnung informiert. | Hafen Wollishofen, Anlegestelle «Steg B, Platz 14» | [UC-006](../use_cases/UC-006-verfuegung-erlassen.md) (A1) |
| 4 | Zustellnachweis ablegen | Der Nachweis des Einschreibens wird abgelegt. | Nachweis der Post, Zeitpunkt 12.04.2027 | [UC-012](../use_cases/UC-012-zustellnachweis-ablegen.md) |

## Expected end state
- Es besteht keine Zulassung und keine Zulassungsnummer.
- Der Antrag ist «entschieden».
- Verfügung, Rechnung und Zustellnachweis liegen im Sub-Dossier Schiff.
- Der Hafen Wollishofen ist über die Ablehnung informiert.
