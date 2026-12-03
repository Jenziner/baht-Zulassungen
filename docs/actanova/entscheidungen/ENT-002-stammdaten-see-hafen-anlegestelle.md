# ENT-002: See, Hafen und Anlegestelle

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-03

## Frage

Wie werden See, Hafen und Anlegestelle abgebildet?

## Ausgangslage und Quellen

UC-003 (BR-002: Anlegestelle gehört zu einem Hafen am See des Antrags); Entity See, Hafen, Anlegestelle, Schiff; FR-013 (Hafen wird per Mail benachrichtigt); RF-005.

## Optionen

### Option A: See und Hafen als Konfiguration, Anlegestelle als Textfeld am Schiff

See und Hafen sind Konfigurationswerte, die beim Schiff ausgewählt werden. Die Anlegestelle ist ein freier Text am Schiff.

| | |
|---|---|
| Stärken | Einfach. Wenige Typen. Stammdaten werden selten geändert. |
| Schwächen | Die Prüfung, dass die Anlegestelle zum Hafen und zum See gehört, entfällt. Freitext ist nicht auswertbar. |
| Chancen | Spätere Auswertung lässt sich über einen eigenen Typ nachrüsten. |
| Risiken | Tippfehler bei der Anlegestelle. Die Hafen-Mail für Meldungen (FR-013) muss in der Konfiguration geführt werden. |

### Option B: See, Hafen und Anlegestelle als FDO-Typen

Drei Register mit Verknüpfungen.

| | |
|---|---|
| Stärken | Beziehungen sind abgebildet. Auswertung je Hafen möglich. |
| Schwächen | Drei Typen für selten ändernde Stammdaten. Mehr Pflegeaufwand. |
| Chancen | Prüfung Anlegestelle zu Hafen zu See wäre abbildbar. |
| Risiken | Überdimensioniert für die erste Version. |

## Empfehlung

Option A. Für die erste Version genügt die einfache Lösung.

## Entscheid

Option A, vom Benutzer am 2026-12-03 entschieden. Die Prüfung Anlegestelle zu Hafen und See entfällt bewusst (RF-005).

## Warum

See und Hafen sind Stammdaten mit geringer Änderungshäufigkeit, die Anlegestelle ist nur eine Ortsangabe. Die Mehrkosten von drei Registern stehen in keinem Verhältnis zum Nutzen der ersten Version.

## Rückwirkungen

ENT-004: See und Hafen liegen als Konfigurationswerte im FDO Konfiguration-Schiffszulassung. Runde 4: Wie eine Auswahl aus Konfigurationswerten am Schiff in ActaNova funktioniert, ist offen. Die Hafen-Mail (FR-013) muss als Fachdatum geführt werden.
