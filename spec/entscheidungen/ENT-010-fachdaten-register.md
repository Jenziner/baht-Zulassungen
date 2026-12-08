# ENT-010: Fachdaten der Register

**Status:** Entschieden
**Runde:** Fachdaten
**Datum:** 2026-12-07

## Frage

Wie werden die Fachdaten der fünf Register zugeschnitten: gemeinsame Fachdaten mit mehrfacher Verwendung oder je Objekt eigene Fachdaten, und welche Felder sind Pflicht?

## Ausgangslage und Quellen

Entity-Modell (Schiff, Zulassung, Zulassungsnummer, Hauptdossier, Inspektor, See, Hafen), UC-001 bis UC-003, UC-006 bis UC-009, UC-011, ENT-001 bis ENT-004, ENT-009, Playbook 4e. Das Typ-Kürzel eines Fachdatums muss eindeutig sein; ein Fachdatum kann mehreren Typen zugewiesen werden.

## Optionen

### Option A: Gemeinsame Fachdaten mit mehrfacher Verwendung

Name und Mail werden einmal angelegt und mehreren Objekten zugewiesen (Name an Person, Schiff, See, Hafen; Mail an Person und Hafen). Die übrigen Fachdaten hängen an je einem Objekt. Pflicht sind die Mail (technisch nötig für Identifikation und Mailversand) und die Ja/Nein-Felder (mit Initialwert Falsch).

| | |
|---|---|
| Stärken | Weniger Fachdaten, einheitliche Bezeichner und Bezeichnungen. |
| Schwächen | Eine Änderung an Name oder Mail wirkt auf alle Objekte. |
| Chancen | Neue Register mit Name oder Mail nutzen dasselbe Fachdatum. |
| Risiken | Die Pflicht der Mail gilt für alle Objekte, an denen sie hängt, auch beim Hafen. |

### Option B: Je Objekt eigene Fachdaten

PersonName, SchiffName, SeeName, HafenName, PersonMail, HafenMail und so weiter.

| | |
|---|---|
| Stärken | Jedes Objekt kann seine Eigenschaften unabhängig ändern. |
| Schwächen | Mehr Fachdaten und mehr Pflege. |
| Chancen | Unterschiedliche Pflichten je Objekt. |
| Risiken | Inkonsistente Bezeichnungen. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Die Mail ist ein Pflichtfeld: Ein Fachdatenobjekt ohne Mailadresse wird nicht gespeichert. Alle Ja/Nein-Felder sind Pflicht mit Initialwert Falsch. Es gibt kein UID-Feld, ActaNova vergibt automatisch eine GUID. Das Gewicht wird in kg geführt. Aktivierungsbedingungen, Validierungsregeln und Dokumentfelder sind noch nicht Teil der Spezifikation; Validierungen werden nur als Absicht festgehalten (Mail, Eindeutigkeit der Zulassungsnummer).

## Warum

Name und Mail sind bei allen Objekten gleich zu verstehen. Eine gemeinsame Definition vermeidet Doppelpflege. Die Mail identifiziert die Person und wird für den Mailversand gebraucht, daher ist sie zwingend.

## Rückwirkungen

Runde 4b: Die Fachdaten der Dossiers und Geschäftsvorfälle. Runde 5: Der Prozess greift auf Zulassungsstatus und Nächste Inspektion zu. Der Check meldet akzeptierte Warnungen zu den Objektzeigern ohne Verknüpfung und zu den Validierungsabsichten (siehe an-mensor-check-ignore.txt).
