# Test Case: Löschung von Amtes wegen

**Test Case ID:** TC-009
**Goal:** Die Zulassungsstelle löscht eine Zulassung von Amtes wegen per Einschreiben, und der Zustellnachweis wird genau einmal abgelegt.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Zulassung ZUR-00001 (Schiff «Seestern», Eigner Anna Muster) ist aktiv; die Inspektion ist abgelaufen; zum Schiff sind keine Anträge offen.

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Löschung verfügen | Die Zulassungsstelle entscheidet nach Ermessen und versendet die Verfügung mit Rechnung per Einschreiben. | Löschgrund «Amt», Begründung «Inspektion abgelaufen»; Pauschale CHF 50.00 | [UC-009](../use_cases/UC-009-zulassung-loeschen.md) (A1) |
| 2 | Zustellnachweis ablegen | Der eingegangene Nachweis wird der Verfügung zugeordnet. | Nachweis der Post, Zeitpunkt 03.09.2027 | [UC-012](../use_cases/UC-012-zustellnachweis-ablegen.md) |
| 3 | Zweiten Nachweis ablegen | Ein zweiter Nachweis zur selben Verfügung wird abgewiesen. | Zweite Kopie des Nachweises | [UC-012](../use_cases/UC-012-zustellnachweis-ablegen.md) (A1) |
| 4 | Rechtskraft erfassen | Die Zulassungsstelle erfasst die Rechtskraft; die Zulassung wird gelöscht, die Nummer gesperrt, der Hafen informiert. | Rechtskraft am 20.09.2027; Sperre bis 20.09.2032; Hafen Wollishofen | [UC-009](../use_cases/UC-009-zulassung-loeschen.md) |

## Expected end state
- Die Zulassung ZUR-00001 ist «gelöscht» mit Löschdatum 20.09.2027 und Löschgrund «Amt».
- Die Nummer ist bis 20.09.2032 gesperrt und für Anna Muster reserviert.
- Genau ein Zustellnachweis liegt im Sub-Dossier Schiff.
- Der Hafen Wollishofen ist informiert.
