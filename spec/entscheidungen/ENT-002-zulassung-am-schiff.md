# ENT-002: Zulassung als Fachdaten am Schiff

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-07

## Frage

Wird die Zulassung als eigener Fachdatenobjekttyp oder als Fachdaten des Schiffs abgebildet?

## Ausgangslage und Quellen

Entity-Modell (Zulassung, Schiff ||--o| Zulassung), UC-006, UC-007, UC-008, UC-009, UC-010, RF-002.

## Optionen

### Option A: Fachdaten am Schiff

Registerkarte «Zulassung» am Schiff mit Status, Zugelassen am, Nächste Inspektion fällig am, Ausgegeben am, Gelöscht am und Löschgrund.

| | |
|---|---|
| Stärken | Einfach; ein Schiff hat höchstens eine Zulassung. Die Historie liegt in den Dossiers der Geschäfte. |
| Schwächen | Frühere Zulassungen sind nur über die Geschäfte nachvollziehbar. |
| Chancen | Kein zusätzlicher Typ und keine zusätzliche Verknüpfung. |
| Risiken | Eine Wiederzulassung überschreibt die Felder. |

### Option B: Eigener Typ Zulassung

Ein Fachdatenobjekttyp Zulassung, verknüpft mit dem Schiff.

| | |
|---|---|
| Stärken | Eigene Historie je Zulassung. |
| Schwächen | Zusätzlicher Typ und Verknüpfung, in der UC-Doku nicht verlangt. |
| Chancen | Auswertungen über alle Zulassungen. |
| Risiken | Mehr Pflegeaufwand und mehr Komplexität. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07.

## Warum

Das Schiff ist bereits das Fachdatenobjekt, und die Historie ergibt sich über die Dossiers der Geschäfte. Ein eigener Typ wäre zu komplex und brächte keinen Nutzen.

## Rückwirkungen

Runde 4: Registerkarte «Zulassung» am Schiff. Der Status «aktiv» oder «gelöscht» wird dort geführt und ist für die Prozesse (UC-010) relevant.
