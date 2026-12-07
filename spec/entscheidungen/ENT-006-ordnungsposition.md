# ENT-006: Ordnungsposition und Aktivierung

**Status:** Entschieden
**Runde:** Struktur
**Datum:** 2026-12-07

## Frage

In welcher Ziel-Ordnungsposition werden die vier Dossiertypen aktiviert, und welcher Dossiertyp wird bei der Neuanlage vorgeschlagen?

## Ausgangslage und Quellen

ENT-005 (vier Dossiertypen). Die Ordnungsposition besteht im Zielsystem und wird nicht verändert (Playbook 4b). Der Benutzer nennt die TransportID BAHT-9, den Namen «Verschiedenes» (Testsystem) und die Nummer 9.

## Optionen

### Option A: Alle vier Dossiertypen in einer Position

OP-001 (Kürzel OP9, ziel_id BAHT-9) mit DT-001 bis DT-004. Initial vorgeschlagen wird die Zulassung.

| | |
|---|---|
| Stärken | Eine Zuordnung und ein Einstieg im GUI; die Geschäfte unterscheiden sich über den Dossiertyp. |
| Schwächen | Alle Geschäfte liegen in demselben Ordner. |
| Chancen | Später lässt sich eine weitere Position ergänzen. |
| Risiken | «Verschiedenes» ist nur für das Testsystem passend. |

### Option B: Eine Position je Dossiertyp

Vier Positionen mit je einem Dossiertyp (jeder automatisch initial).

| | |
|---|---|
| Stärken | Saubere Trennung der Ablage. |
| Schwächen | Vier Positionen und vier Zuordnungen im Zielsystem. |
| Chancen | Berechtigungen je Position. |
| Risiken | Mehr Aufwand für den Administrator, im Testsystem nicht nötig. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Kürzel OP9 bestätigt. Die Zulassung ist der initiale Dossiertyp.

## Warum

Die vier Geschäfte lassen sich über ihre Typen gut auseinanderhalten; mehrere Positionen brächten im Test keinen Nutzen. Die Zulassung ist das erste Geschäft, auf dem die anderen aufbauen.

## Rückwirkungen

Die Aktivierung ist der Transport, den nur der Administrator importiert. Bei einem Wechsel auf ein Produktivsystem ist die Zielposition neu zu nennen.
