# ENT-010: Schiff im Dossier

**Status:** Entschieden
**Runde:** Struktur
**Datum:** 2026-12-03

## Frage

Wie wird der Bezug eines Dossiers zum Schiff abgebildet?

## Ausgangslage und Quellen

UC-003, UC-004, UC-008, UC-009, UC-010; Entity Schiff, Antrag; ENT-001 bis ENT-003; RF-002.

## Optionen

### Option A: Stammdatenverknüpfung «Schiff» im Dossier

Das Dossier verweist über eine Stammdatenverknüpfung auf das FDO Schiff.

| | |
|---|---|
| Stärken | Eine Quelle, kein doppeltes Erfassen. Alle Dossiers eines Schiffs sind über die Verknüpfung findbar. |
| Schwächen | Ohne Fachdaten (ENT-012) wird die Verknüpfung in diesem Testlauf nicht transportiert. |
| Chancen | Bereit für eine spätere Version. |
| Risiken | Verhalten der Stammdatenverknüpfung ist im Playbook nicht beschrieben. |

### Option B: Schiffsname und Nummer als Textfelder im Dossier

Das Dossier trägt Name und Nummer des Schiffs als freien Text.

| | |
|---|---|
| Stärken | Einfach, keine Verknüpfung nötig. |
| Schwächen | Daten laufen auseinander. Keine Auswertung über das Register. |
| Chancen | Schneller Start. |
| Risiken | Falsche oder veraltete Angaben. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer am 2026-12-03 entschieden: Das Schiff ist eine Stammdatenverknüpfung im Dossier, die auf das FDO zeigt.

## Warum

Das Schiff ist ein Registerobjekt, und das Dossier ist das Geschäft, das es verändert. Der Verweis stellt diesen Zusammenhang her, ohne Daten zu duplizieren.

## Rückwirkungen

ENT-012: Die Verknüpfung gehört zu den Fachdaten und ist in diesem Testlauf nicht Teil der Transportdateien. Eine spätere Version muss sie nachführen.
