# ENT-012: Empfänger der Aktivitäten

**Status:** Entschieden
**Runde:** Prozesse
**Datum:** 2026-12-07

## Frage

An wen gehen die Aktivitäten der Prozesse PR-001 bis PR-005?

## Ausgangslage und Quellen

UC-003 bis UC-010 und UC-012 (Primärakteur ist immer die Zulassungsstelle; Eigner, Inspektor und Hafen sind nur Mail-Partner), Playbook 4c und 4d (Entscheidungsreihenfolge für Empfänger), ENT-006 (Ordnungsposition OP9).

## Optionen

### Option A: Prozesseigentümer ohne Gruppe

Alle Aktivitäten gehen an den Prozesseigentümer (`ProzesseigentuemerOhneGruppe`). Es gibt keine GeKonf-spezifischen Gruppen.

| | |
|---|---|
| Stärken | Einfach, immer definiert, passt zu einem einzigen Aktor (Zulassungsstelle). |
| Schwächen | Keine Vertretung über eine Gruppe. |
| Chancen | Später lassen sich Gruppen ergänzen, falls die Aktoren wechseln. |
| Risiken | Der Prozesseigentümer ist eine Einzelperson und bei Abwesenheit ein Engpass. |

### Option B: Federführende Organisationseinheit

Alle Aktivitäten gehen an die federführende Organisationseinheit der Ordnungsposition (`Federfuehrung`).

| | |
|---|---|
| Stärken | Eine Gruppe steht bei jedem Dossier, Vertretung ist gelöst. |
| Schwächen | Alle Mitglieder sehen jede Aktivität. |
| Chancen | Passt, wenn mehrere Personen in der Zulassungsstelle arbeiten. |
| Risiken | Die Federführung der Ordnungsposition ist im Zielsystem zu prüfen. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Es gibt keine GeKonf-Gruppen und keine Stellen.

## Warum

Der Aktor ist immer die Zulassungsstelle. Eine Gruppe oder Stelle wäre nur bei wechselnden Aktoren nötig (Playbook 4d). Für den ersten Test soll nichts Zusätzliches eingerichtet werden.

## Rückwirkungen

Keine Gruppen (GR-) in `typen.yaml`. Wechseln die Aktoren später (zum Beispiel Inspektor als interner Benutzer), kommen Gruppen und der Befehl SetRecipient hinzu.
