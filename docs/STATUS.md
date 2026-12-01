# Specification Status

**System:** BAHT Schiffszulassung
**Mode:** Greenfield
**Last updated:** 2026-12-01

## Artifacts

| Artifact | File | Status | Approved on |
|---|---|---|---|
| Vision | docs/vision.md | Approved | 2026-12-01 |
| Requirements | docs/requirements.md | Not started | |
| Entity model | docs/entity_model.md | Not started | |
| Use case diagram | docs/use_cases.puml | Not started | |

## Use cases

| ID | Name | Status | Approved on | Open points |
|---|---|---|---|---|

## Test cases

| ID | Name | Status | Chained UCs |
|---|---|---|---|

## Change log / open decisions

- Dokumentsprache im Repo: Deutsch (Space-Instruktion). Das Playbook nennt noch Englisch und wird vom Benutzer später angepasst. Überschriften der Vorlagen, IDs und Dateinamen bleiben unverändert. (type: open question)
- Zustellnachweis für das Einschreiben (negative Verfügung): Erfassung durch die Anwendung offen, bei Requirements klären. (type: open question)
- Eigentümerwechsel: Rolle und Zustimmung des Neu-Eigners im Use Case klären. (type: open question)
- Nächtlicher SAP-Report: wird als NFR/Constraint geführt, nicht als Use Case (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Gewerbliche Schiffe sind ausdrücklich nicht Bestandteil der Anwendung (vom Benutzer bestätigt am 2026-12-01). (type: decision)
- Schild bei Löschung: Hafen zieht es in der Regel mit dem Eigner ein und übergibt es dem Inspektor; Anwendung informiert den Hafen per Mail. (type: decision)

## Next session

Teil A (Foundation) fortsetzen: Requirements, Entity-Modell, Use-Case-Diagramm. Geplante Aufteilung: A Foundation; B UC Konto eröffnen, Anmelden, Zulassung beantragen; C UC Schiff abnehmen, Abnahme beurteilen und verfügen, Ausweis und Schild ausgeben; D UC Änderung beantragen, Zulassung löschen, Nachinspektion auslösen; E Test Cases und Spec-Review. Start-Prompts nach Merge der jeweiligen Vorgänger.
