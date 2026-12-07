# ENT-014: Komponentenkonfiguration für Gebührentarif und Stundensatz

**Status:** Entschieden
**Runde:** Konfiguration und Vorlagen
**Datum:** 2026-12-07

## Frage

Braucht die GeKonf eine Komponentenkonfiguration (KK-) für Gebührentarif und Stundensatz?

## Ausgangslage und Quellen

UC-004 BR-004, UC-006 BR-003 (Gebühren konfigurativ, C-012), ENT-011 (Betrag der Rechnung als Fachdatum, Übertrag von Hand), Playbook 4g (Konfiguration nur, wenn ein Wert einstellbar sein soll und im Code oder Skript nicht fest stehen darf). Das Beispiel-Excel des Benutzers (Transportkanal für Komponentenkonfiguration) zeigt eine Konfiguration einer Signaturprüf-Komponente: Eigenschaften wie WebserviceUrl, HttpTimeoutInSeconds und VaultKey, alle Werte als Text, mit der Konfigurationstyp-ID der Komponente. Für einen Gebührentarif liefert es weder eine Komponente noch deren Konfigurationstyp-ID.

## Optionen

### Option A: Keine Komponentenkonfiguration

Der Betrag der Rechnung ist ein Handfeld. Kein Prozess und kein Skript liest einen Tarif oder Stundensatz.

| | |
|---|---|
| Stärken | Nichts Unbestätigtes im Transport, kein Importfehler wegen unbekannter Komponente. |
| Schwächen | Tarif und Stundensatz sind nirgends einstellbar festgehalten. |
| Chancen | Eine passende Komponente lässt sich später in einer eigenen Runde ergänzen. |
| Risiken | Bei einer späteren automatischen Berechnung braucht es eine Nacharbeit. |

### Option B: Komponentenkonfiguration mit angenommener Konfigurationstyp-ID

Eine Konfiguration KK-001 mit Eigenschaften Stundensatz und Pauschale, die Konfigurationstyp-ID aus dem Beispiel-Excel.

| | |
|---|---|
| Stärken | Die Werte stehen im System und sind einstellbar. |
| Schwächen | Die ID gehört zur Signaturprüf-Komponente. Diese kennt keine Eigenschaften Stundensatz oder Pauschale. |
| Chancen | Zeigt, wie eine Konfiguration im Transport aussieht. |
| Risiken | Der Import kann scheitern oder die Werte bleiben wirkungslos. Das entspricht einer erfundenen Spezifikation. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Es gibt keine Komponentenkonfiguration in dieser Version.

## Warum

Werte sind nur einstellbar zu machen, wenn etwas sie liest. Der Betrag ist ein Handfeld, und die Konfigurationstyp-ID einer passenden Komponente ist unbekannt. Die ID aus dem Beispiel gehört zu einer anderen Komponente und darf nicht umgenutzt werden.

## Rückwirkungen

`komponentenkonfigurationen` bleibt leer. Folgt eine automatische Berechnung (Betrag aus Klasse, Gewichtsstufe und Stundenaufwand, UC-006 BR-003), liefert der Benutzer die Konfigurationstyp-ID und die Eigenschaftsnamen der Komponente, und die Runde wird nachgeholt. Alle Werte einer Konfiguration sind Text.
