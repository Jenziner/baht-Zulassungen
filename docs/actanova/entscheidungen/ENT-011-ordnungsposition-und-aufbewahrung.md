# ENT-011: Ordnungsposition und Aufbewahrung

**Status:** Entschieden
**Runde:** Struktur
**Datum:** 2026-12-03

## Frage

Wo liegen die Dossiertypen in der Struktur, und wie wird die Aufbewahrung geregelt?

## Ausgangslage und Quellen

C-006 (10 Jahre bis zum Archiv); Entity Sub-Dossier (Gelöscht am); ENT-005; RF-007.

## Optionen

### Option A: Eine Ordnungsposition «9» für alle vier Dossiertypen

Die Zuweisung erfolgt manuell beim Deployment und ist nicht Teil der Konfiguration. Die Aufbewahrung beträgt 10 Jahre nach Abschluss des jeweiligen Dossiers und ist eine Eigenschaft des Dossiers.

| | |
|---|---|
| Stärken | Einfach, eine Position. Die Frist gilt je Dossier und folgt dem Abschluss. |
| Schwächen | Weder Ordnungsposition noch Aufbewahrung stehen in der Konfiguration oder in typen.yaml. Sie leben nur in diesem ENT. |
| Chancen | Eine gemeinsame Ablagestruktur für das Amt. |
| Risiken | Die manuelle Zuweisung kann beim Deployment vergessen werden. |

### Option B: Je Dossiertyp eine eigene Ordnungsposition mit eigener Frist

Vier Positionen, je mit eigener Aufbewahrung.

| | |
|---|---|
| Stärken | Feiner steuerbar. |
| Schwächen | Mehr Pflege ohne Bedarf. |
| Chancen | Unterschiedliche Fristen je Geschäft. |
| Risiken | Uneinheitliche Regeln, mehr Fehlerquellen. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer am 2026-12-03 entschieden: Ordnungsposition «9» für alle vier Dossiertypen, manuelle Zuweisung beim Deployment. Aufbewahrung 10 Jahre nach Abschluss je Dossier.

## Warum

Alle Geschäfte gehören zur selben Aufgabe, und die Frist hängt am Abschluss des Geschäfts. In ActaNova ist das eine Eigenschaft des Dossiers und läuft anders als in einer Fachanwendung.

## Rückwirkungen

RF-007 ist beantwortet. Playbook-Lücke: Ordnungsposition und Aufbewahrung haben in kontext.yaml und typen.yaml keinen Platz.
