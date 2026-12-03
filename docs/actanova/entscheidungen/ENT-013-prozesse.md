# ENT-013: Prozesse

**Status:** Entschieden
**Runde:** Prozesse
**Datum:** 2026-12-03

## Frage

Werden in diesem Testlauf Prozessvorlagen spezifiziert?

## Ausgangslage und Quellen

UC-003 bis UC-010 (Status offen, in Inspektion, entschieden); Entity Antrag; ENT-005, ENT-006, ENT-008; vorhandene Prozessvorlagen: keine.

## Optionen

### Option A: Keine Prozessvorlagen in diesem Testlauf (ASSUMPTION)

prozessvorlagen bleibt leer, Prozessstart erforderlich ist falsch.

| | |
|---|---|
| Stärken | Schneller Durchlauf. Es gibt keine bestehenden Vorlagen, auf die verwiesen werden müsste. |
| Schwächen | Die Status der UC-Doku, der Zeitgeber (UC-010), die Hafen-Mails und die Verfügungsschritte sind nicht abgebildet. |
| Chancen | Prozesse können nach dem ersten Import mit echten Erfahrungen entworfen werden. |
| Risiken | Die Ausgabe von Ausweis und Schild (ENT-008) hat keinen Prozess, der das Dossier bis zum Abschluss führt. |

### Option B: Eine Prozessvorlage je Dossiertyp

PV für Zulassung, Jahreskontrolle, Änderung und Löschung mit Status und Schritten.

| | |
|---|---|
| Stärken | Der Ablauf der UC-Doku wäre abgebildet. |
| Schwächen | Prozessvorlagen existieren nicht und werden nicht transportiert. Das Playbook beschreibt nur Verweise auf bestehende Vorlagen. |
| Chancen | Klare Führung durch die Geschäfte. |
| Risiken | Geratenes Verhalten. |

## Empfehlung

Option A für den ersten Testlauf.

## Entscheid

Option A, vom Benutzer am 2026-12-03 entschieden. Die ASSUMPTION «kein Prozess» gilt für diesen Testlauf.

## Warum

Es gibt noch keine Prozessvorlagen, und das Playbook sieht nur Verweise auf bestehende Vorlagen vor. Der Testlauf prüft zuerst Struktur und Transport.

## Rückwirkungen

UC-010 (Zeitgeber), Status, Hafen-Mails und Verfügungsschritte sind nicht abgebildet. Eine spätere Version muss Prozessvorlagen anlegen und mit Dossiertypen verknüpfen.
