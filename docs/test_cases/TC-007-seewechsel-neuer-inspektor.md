# Test Case: Seewechsel mit neuem Inspektor

**Test Case ID:** TC-007
**Goal:** Ein Schiff wechselt an einen anderen See, erhält eine neue Nummer und einen neuen Inspektor, und die Nachprüfung geht an den neuen Inspektor.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Zulassung ZUR-00001 (Schiff «Seestern», Eigner Anna Muster, Inspektor Peter Keller) ist aktiv. Hafen Zug am Zugersee (Kürzel ZUG) mit «Steg 3» ist als Stammdatum erfasst.

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Konto der neuen Inspektorin eröffnen | Die erste Mail der Inspektorin eröffnet ihr Konto mit dem Zugersee. | Sandra Berger, sandra.berger@example.ch, See Zugersee | [UC-002](../use_cases/UC-002-inspektor-konto-eroeffnen.md) |
| 2 | Seewechsel durchführen | Die Zulassungsstelle behält die Laufnummer und vergibt das neue Seekürzel, weist die neue Inspektorin zu und informiert beide Häfen. | Neue Nummer ZUG-00001; alte Nummer ZUR-00001 für 5 Jahre gesperrt und für Anna Muster reserviert; Inspektorin Sandra Berger | [UC-008](../use_cases/UC-008-aenderung-beantragen.md) (A4) |
| 3 | Ausweis und Schild übergeben | Der Eigner holt neuen Zulassungsausweis und neues Schild ab. | Anna Muster persönlich | [UC-007](../use_cases/UC-007-ausweis-und-schild-ausgeben.md) |
| 4 | Nachprüfung auslösen | Bei Fälligkeit informiert das System Eigner und die neue Inspektorin. | Mail an Anna Muster und Sandra Berger, nicht an Peter Keller | [UC-010](../use_cases/UC-010-nachpruefung-ausloesen.md) |

## Expected end state
- Das Schiff trägt die Nummer ZUG-00001 und liegt an «Steg 3» im Hafen Zug; Inspektorin am Schiff ist Sandra Berger.
- Die Nummer ZUR-00001 ist 5 Jahre gesperrt und für Anna Muster reserviert.
- Die Häfen Wollishofen und Zug sind informiert.
- Verfügung und Rechnung (Pauschale CHF 50.00) sind zugestellt.
- Es besteht ein Antrag «Nachprüfung» mit Sandra Berger.
