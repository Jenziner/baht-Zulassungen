# ENT-001: Person als FDO-Typen

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-03

## Frage

Wie werden Eigner und Inspektor im Register von ActaNova abgebildet?

## Ausgangslage und Quellen

UC-001, UC-002, UC-011; Entity Eigner, Inspektor, Hauptdossier; RF-001 (Person ist ein Registerobjekt, kein Dossier). Der Inspektor hat zusätzlich zugeteilte Seen. Eine Person kann Eigner und Inspektor sein.

## Optionen

### Option A: Zwei FDO-Typen (Eigner, Inspektor)

Je Rolle ein Register mit eigenen Fachdaten.

| | |
|---|---|
| Stärken | Attribute sind getrennt (Seen nur beim Inspektor). Klare Register für die Zulassungsstelle. |
| Schwächen | Eine Person mit beiden Rollen steht in zwei Registern. |
| Chancen | Jedes Register kann rollenspezifisch ausgebaut werden. |
| Risiken | Mailadresse und Personendaten können auseinanderlaufen. Der Abgleich ist manuell. |

### Option B: Ein FDO-Typ Person mit Rolle

Eine Person einmal erfasst, die Rolle ist ein Fachdatum.

| | |
|---|---|
| Stärken | Eine Person nur einmal. Keine doppelten Stammdaten. |
| Schwächen | Viele leere Felder je nach Rolle. Rolle als Attribut statt als Typ. |
| Chancen | Weitere Rollen sind einfach ergänzbar. |
| Risiken | Mischung der Attribute, Auswertungen je Rolle werden aufwendiger. |

## Empfehlung

Option A. Die Attribute der beiden Rollen unterscheiden sich deutlich, und die getrennten Register passen zur Arbeit der Zulassungsstelle.

## Entscheid

Option A, vom Benutzer am 2026-12-03 entschieden.

## Warum

Eigner und Inspektor haben recht unterschiedliche Attribute. Zwei Typen halten die Register übersichtlich. Die doppelte Erfassung bei Doppelrolle wird in Kauf genommen.

## Rückwirkungen

Runde 4 (Fachdaten): Attribute je Typ festlegen. Die Mailadresse ist je Typ eindeutig, aber nicht typübergreifend. Der Hinweis in UC-003 BR-004 (Inspektor ist Eigner) wird ohne Systemprüfung manuell erkannt, falls die Verknüpfung nicht über die Mailadresse abgebildet wird. Das klärt Runde 4.
