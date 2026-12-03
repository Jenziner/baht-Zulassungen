# ENT-004: Konfiguration (Gebührentarif, Stundensatz, Stammdaten)

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-03

## Frage

Wie werden konfigurative Werte (Gebührentarif, Stundensatz, See, Hafen) in ActaNova abgebildet?

## Ausgangslage und Quellen

C-012 (Gebühren und Stundensatz konfigurativ), C-002; Entity Gebührentarif, Stundensatz; ENT-002.

## Optionen

### Option A: KomponentenKonfiguration

Nach Aussage des Benutzers die vorgesehene Abbildung in ActaNova. Das Playbook v1.0.0 beschreibt sie nicht.

| | |
|---|---|
| Stärken | Entspricht der Konfigurationslogik von ActaNova. |
| Schwächen | Im Playbook nicht beschrieben, kein Beispiel vorhanden. Verhalten wäre geraten. |
| Chancen | Wäre in einem späteren Playbook sauber abbildbar. |
| Risiken | Falsche Annahmen zu ActaNova-Verhalten. |

### Option B: Ein FDO-Typ «Konfiguration-Schiffszulassung»

Ein Registerobjekt, je Wert ein Fachdatum. Gilt für Gebührentarif, Stundensatz sowie See und Hafen (ENT-002).

| | |
|---|---|
| Stärken | Im Playbook beschrieben (FDO mit Fachdaten). Einfach, ein Objekt. |
| Schwächen | Weicht von der vorgesehenen KomponentenKonfiguration ab. Gültig-ab-Logik und Wertelisten sind nicht abgebildet. |
| Chancen | Spätere Umstellung auf KomponentenKonfiguration möglich. |
| Risiken | Die Auswahl der Werte am Schiff muss in Runde 4 geklärt werden. |

## Empfehlung

Option B für die erste Version, weil Option A im Playbook nicht beschrieben ist und das Verhalten sonst geraten wäre.

## Entscheid

Option B, vom Benutzer am 2026-12-03 entschieden: Ein FDO-Typ «Konfiguration-Schiffszulassung», je Wert ein Fachdatum.

## Warum

Das Playbook enthält die KomponentenKonfiguration nicht. Die Arbeit mit einem FDO stützt sich auf bekanntes Verhalten. Es ist ein bewusster Behelf für den ersten Testlauf.

## Rückwirkungen

Das Typ-Kürzel darf nur Buchstaben und Ziffern enthalten (die Bezeichnung bleibt «Konfiguration-Schiffszulassung»). Das Kürzel wird in Runde 4 festgelegt. Gebührentarif mit Klasse, Gewichtsstufe und Gültig-ab sowie Auswahllisten für See und Hafen: Umsetzung in Runde 4. Playbook-Lücke: KomponentenKonfiguration fehlt.
