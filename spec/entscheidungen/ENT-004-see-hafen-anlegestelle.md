# ENT-004: See, Hafen und Anlegestelle

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-07

## Frage

Welche der Stammdaten See, Hafen und Anlegestelle werden Fachdatenobjekttypen?

## Ausgangslage und Quellen

Entity-Modell (See, Hafen, Anlegestelle), UC-003 BR-002, UC-006, UC-008 BR-004, UC-009, FR-013.

## Optionen

### Option A: See und Hafen als Typen, Anlegestelle als Text am Schiff

Der Hafen kennt die Mail für Meldungen und verweist auf den See. Das Schiff verweist per Objektzeiger auf den Hafen und führt die Anlegestelle als Textfeld.

| | |
|---|---|
| Stärken | Die oft wechselnden Anlegestellen müssen nicht als Stammdaten gepflegt werden. Der Hafen ist für die Meldungen verfügbar. |
| Schwächen | Die Prüfung, dass die Anlegestelle zum Hafen gehört (UC-003 BR-002), entfällt für die Anlegestelle selbst. |
| Chancen | Weniger Stammdaten und weniger Pflege. |
| Risiken | Tippfehler im Text der Anlegestelle. |

### Option B: Alle drei als Typen

See, Hafen und Anlegestelle als Fachdatenobjekttypen.

| | |
|---|---|
| Stärken | Saubere Zuordnung bis zum Liegeplatz. |
| Schwächen | Viele Änderungen an den Stammdaten. |
| Chancen | Auswertungen je Anlegestelle. |
| Risiken | Hoher Pflegeaufwand. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Das Schiff erhält einen Objektzeiger auf den Hafen (bestätigt).

## Warum

Anlegestellen ändern zu oft, um sie als Stammdaten zu pflegen. Hafen und See ändern selten und werden für Meldungen und die Nummernvergabe gebraucht.

## Rückwirkungen

Runde 4: Textfeld Anlegestelle und Objektzeiger Hafen am Schiff, Objektzeiger See am Hafen. Der See des Antrags ergibt sich über den Hafen. UC-003 BR-002 und UC-008 BR-002 können nur auf Hafen und See geprüft werden.
