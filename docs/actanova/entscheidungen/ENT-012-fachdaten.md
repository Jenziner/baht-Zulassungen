# ENT-012: Fachdaten

**Status:** Entschieden
**Runde:** Fachdaten
**Datum:** 2026-12-03

## Frage

Werden in diesem Testlauf Fachdaten spezifiziert?

## Ausgangslage und Quellen

Entity-Modell (Schiff, Zulassung, Eigner, Inspektor, Antrag, Inspektion, Prüfpunkt, Verfügung, Rechnung); ENT-001 bis ENT-004, ENT-010; Beschränkung des Testlaufs auf Dossiertypen und Geschäftsarten.

## Optionen

### Option A: Keine Fachdaten in diesem Testlauf (ASSUMPTION)

Die FDO-Typen sind beschlossen, aber ohne Fachdaten. Die Fachdaten folgen in einer späteren Version.

| | |
|---|---|
| Stärken | Schneller Durchlauf. Der Transport von Dossiertypen und Geschäftsarten lässt sich testen. |
| Schwächen | Die FDO-Typen sind leer und nicht transportierbar. Die Stammdatenverknüpfung (ENT-010) fehlt. |
| Chancen | Erkenntnisse aus dem Import fliessen in die Fachdaten ein. |
| Risiken | Spätere Fachdaten könnten frühere Entscheide verändern. |

### Option B: Volle Spezifikation der Fachdaten

Fachdaten für FDO, Dossiers und Geschäftsvorfälle (Attribute, Pflicht, Wertelisten).

| | |
|---|---|
| Stärken | Vollständige Spezifikation für and. |
| Schwächen | Aufwand von mehreren Runden. Das Playbook v1.0.0 führt Fachdaten in typen.yaml nicht. |
| Chancen | Ein vollständiges Ergebnis. |
| Risiken | Geratenes ActaNova-Verhalten bei Auswahllisten und Verknüpfungen. |

## Empfehlung

Option A für den ersten Testlauf.

## Entscheid

Option A, vom Benutzer am 2026-12-03 entschieden. Die ASSUMPTION «keine Fachdaten» gilt für diesen Testlauf.

## Warum

Das Playbook ist für Fachdaten noch nicht ausgelegt. Der Testlauf prüft zuerst Struktur und Transport.

## Rückwirkungen

ENT-001 bis ENT-004 und ENT-010 sind ohne Fachdaten nicht umgesetzt. Eine spätere Version spezifiziert zuerst Fachdaten für Schiff, Eigner, Inspektor und Konfiguration.
