# ENT-003: Zulassung und Zulassungsnummer

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-03

## Frage

Wie werden die Zulassung und die Zulassungsnummer abgebildet?

## Ausgangslage und Quellen

UC-006 (BR-002: Vergabe bei positiver Verfügung), UC-007, UC-009; Entity Zulassung, Zulassungsnummer; FR-018 (Sperrung 5 Jahre); RF-004.

## Optionen

### Option A: Fachdaten am Schiff, Nummer vom Benutzer erfasst

Zulassung (Status, Zugelassen am, Nächste Inspektion fällig am, Ausgegeben am, Gelöscht am, Löschgrund) und Zulassungsnummer sind Fachdaten des Schiffs. Der Benutzer vergibt die Nummer ohne Prüfung.

| | |
|---|---|
| Stärken | Einfach. Eine Zulassung je Schiff entspricht dem Entity-Modell. |
| Schwächen | Keine Prüfung auf Eindeutigkeit, Sperrfrist und Reservierung. Keine Historie früherer Zulassungen. |
| Chancen | Eine Nummernlogik kann später ergänzt werden. |
| Risiken | Doppelte Nummern oder zu frühe Wiedervergabe bleiben unentdeckt. |

### Option B: Zulassung als eigener FDO-Typ mit Nummer

Jede Zulassung ist ein Registerobjekt mit der Nummer als Fachdatum.

| | |
|---|---|
| Stärken | Historie je Schiff. Nummern sind als Register auswertbar. |
| Schwächen | Zusätzlicher Typ und Verknüpfung zum Schiff. |
| Chancen | Sperrfrist und Reservierung wären später abbildbar. |
| Risiken | Ohne Nummernlogik bringt der Typ in der ersten Version wenig. |

## Empfehlung

Option A für die erste Version.

## Entscheid

Option A, vom Benutzer am 2026-12-03 entschieden. Die Nummer vergibt der Benutzer ohne Prüfung oder Validierung (RF-004).

## Warum

Das Playbook ist für eine Nummernlogik (Sperrfrist, Reservierung, Eindeutigkeit) noch nicht vorbereitet. Für die erste Version genügt die manuelle Eingabe.

## Rückwirkungen

UC-006 BR-002 und FR-018 sind in ActaNova nicht abgebildet (RF-004). Runde 2: UC-006, UC-007 und UC-009 werden Geschäfte, die Fachdaten des Schiffs verändern. Runde 4: Attribute festlegen.
