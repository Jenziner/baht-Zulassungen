# Test Case: Erstzulassung positiv bis Übergabe

**Test Case ID:** TC-001
**Goal:** Ein Eigner erhält für sein Schiff die Zulassung und übernimmt Zulassungsausweis und Schild im Amt.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Eigner-Konto eröffnen | Die erste Mail des Eigners eröffnet sein Konto. | Anna Muster, anna.muster@example.ch, Seestrasse 12, 8002 Zürich | [UC-001](../use_cases/UC-001-eigner-konto-eroeffnen.md) |
| 2 | Inspektor-Konto eröffnen | Die erste Mail des Inspektors eröffnet sein Konto mit seinem See. | Peter Keller, peter.keller@example.ch, See Zürichsee | [UC-002](../use_cases/UC-002-inspektor-konto-eroeffnen.md) |
| 3 | Antrag erfassen | Der Eigner beantragt per Mail die Zulassung seines Schiffs. | Schiff «Seestern», Segelboot, 800 kg, ohne Motor, ohne Schraube, Anlegestelle «Steg B, Platz 14» im Hafen Wollishofen | [UC-003](../use_cases/UC-003-zulassung-beantragen.md) |
| 4 | Inspektor zuweisen | Die Zulassungsstelle weist dem Schiff den Inspektor zu. Der Antrag steht «in Inspektion». | Peter Keller | [UC-003](../use_cases/UC-003-zulassung-beantragen.md) |
| 5 | Abnahme erfassen | Der Inspektor meldet das Ergebnis der Erstabnahme per Mail. | Erstabnahme am 15.03.2027; Rumpf, Elektronik/Navigation/Funk und Dokumente ok; Aufwand 2 Stunden; Antrag Annahme; nächste Inspektion 15.03.2029 | [UC-004](../use_cases/UC-004-schiff-abnehmen.md) |
| 6 | Verfügung erlassen | Die Zulassungsstelle erlässt die positive Verfügung mit Rechnung. Der Hafen wird informiert. | Positive Verfügung, Mail an Anna Muster, Hafen Wollishofen | [UC-006](../use_cases/UC-006-verfuegung-erlassen.md) |
| 7 | Ausweis und Schild übergeben | Der Eigner holt Zulassungsausweis und Schild im Amt ab. | Anna Muster persönlich | [UC-007](../use_cases/UC-007-ausweis-und-schild-ausgeben.md) |

## Expected end state
- Die Zulassung mit der Nummer ZUR-00001 ist aktiv, die nächste Inspektion ist fällig am 15.03.2029.
- Der Inspektor Peter Keller ist am Schiff festgehalten.
- Der Antrag ist «entschieden», «Ausgegeben am» ist gesetzt.
- Anna Muster hat Bestätigungen, Verfügung und Rechnung erhalten; alle Mails und der Zustellnachweis liegen im Sub-Dossier Schiff.
- Der Hafen Wollishofen ist über die Zulassung informiert.
