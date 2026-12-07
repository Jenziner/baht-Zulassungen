# ENT-003: Zulassungsnummer als eigener Typ

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-07

## Frage

Wird die Zulassungsnummer als eigener Fachdatenobjekttyp oder als Textfeld am Schiff geführt?

## Ausgangslage und Quellen

Entity-Modell (Zulassungsnummer), UC-006 BR-002, UC-008 A4 und BR-006, UC-009 BR-004, FR-018.

## Optionen

### Option A: Eigener Typ Zulassungsnummer

Seekürzel, Laufnummer, gesperrt bis, reserviert für Person. Das Schiff verweist per Objektzeiger auf die Nummer.

| | |
|---|---|
| Stärken | Die Nummer überlebt das Schiff. Sperre und Reservierung sind abbildbar, und die alte Nummer kann nach einem Seewechsel an ein anderes Schiff gehen. |
| Schwächen | Ein Typ mehr; der Objektzeiger ist ohne Stammdatenverknüpfung nur vom Schiff aus sichtbar. |
| Chancen | Eine einfache Sperrliste. |
| Risiken | Die Eindeutigkeit von Seekürzel und Laufnummer ist nur als Validierungsregel (Absicht) beschreibbar, diese wird noch nicht umgesetzt. |

### Option B: Textfeld am Schiff

Die Nummer als Text am Schiff.

| | |
|---|---|
| Stärken | Wenig Aufwand. |
| Schwächen | Sperre und Reservierung nach der Löschung sind nicht abbildbar, weil das Schiff die Nummer verliert. |
| Chancen | Keine. |
| Risiken | Falsche Wiedervergabe (UC-006 BR-002, UC-008 BR-006). |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Die Laufnummer erfasst die Zulassungsstelle von Hand. Eine Prüfung auf dem Feld, ob der Wert schon existiert, wäre eine Hilfe (Validierungsregel, noch nicht umgesetzt).

## Warum

Ein Schiff kann den See wechseln und eine neue Nummer erhalten. Die alte Nummer bleibt 5 Jahre für den Eigner reserviert und kann danach für ein anderes Schiff verwendet werden. Das geht nur, wenn die Nummer unabhängig vom Schiff besteht.

## Rückwirkungen

Runde 4: Fachdaten der Nummer und Objektzeiger vom Schiff. Die Validierung «Wert existiert schon» wird als Absicht dokumentiert. Struktur-Runde: Stammdatenverknüpfung zwischen Schiff und Nummer klären.
