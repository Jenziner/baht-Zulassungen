# Test Case: Löschung durch Eigner, Nummer gesperrt

**Test Case ID:** TC-008
**Goal:** Eine Zulassung wird auf Antrag des Eigners gelöscht, die Nummer bleibt gesperrt, und ein anderer Eigner erhält sie nicht.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Zulassung ZUR-00001 (Schiff «Seestern», Eigner Anna Muster) ist aktiv; zum Schiff sind keine Anträge offen. Marc Beispiel hat ein Eigner-Konto, Peter Keller ist Inspektor am Zürichsee.

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Löschantrag erfassen | Der Eigner beantragt die Löschung per Mail; die Verfügung mit Rechnung geht per Mail an ihn. | Löschgrund «Eigner»; Pauschale CHF 50.00 | [UC-009](../use_cases/UC-009-zulassung-loeschen.md) |
| 2 | Rechtskraft erfassen | Die Zulassungsstelle erfasst die Rechtskraft; die Zulassung wird gelöscht, die Nummer gesperrt, der Hafen informiert. | Rechtskraft am 10.07.2027; Sperre bis 10.07.2032; Hafen Wollishofen | [UC-009](../use_cases/UC-009-zulassung-loeschen.md) |
| 3 | Neuantrag eines anderen Eigners | Marc Beispiel beantragt die Zulassung für sein Schiff, es folgen Abnahme und positive Verfügung. | Schiff «Möwe», Segelboot, 600 kg, Anlegestelle «Steg B, Platz 14»; Inspektor Peter Keller; Abnahme ohne Mängel | [UC-003](../use_cases/UC-003-zulassung-beantragen.md), [UC-004](../use_cases/UC-004-schiff-abnehmen.md), [UC-006](../use_cases/UC-006-verfuegung-erlassen.md) |

## Expected end state
- Die Zulassung ZUR-00001 ist «gelöscht» mit Löschdatum 10.07.2027 und Löschgrund «Eigner»; «Gelöscht am» im Sub-Dossier Schiff ist gesetzt.
- Die Nummer ZUR-00001 ist bis 10.07.2032 für Anna Muster reserviert.
- Das Schiff «Möwe» erhält die Nummer ZUR-00002, nicht ZUR-00001.
