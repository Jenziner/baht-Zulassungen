# ENT-013: Aufbau der Prozesse

**Status:** Entschieden
**Runde:** Prozesse
**Datum:** 2026-12-07

## Frage

Wie detailliert werden die Prozesse im ersten Test aufgebaut, und wie werden Mails an Externe abgebildet?

## Ausgangslage und Quellen

UC-003 bis UC-010 und UC-012, ENT-005 (Zuschnitt der Geschäfte), ENT-011 (Fachdaten der Dossiers), Playbook 4d (Knoten, Empfänger). Der Check kennt als Empfänger nur Gruppen, Stellen und dynamische Empfänger; Eigner, Inspektor und Hafen sind externe Personen.

## Optionen

### Option A: Lineare Prozesse mit Mailversand von Hand

Jeder Prozess ist eine Kette freier Aktivitäten ohne Zweig, Auswahl und Parallelität. Mails an Externe sind eigene Aktivitäten «Mail versenden» beim Prozesseigentümer, der sie von Hand versendet. Die Aufteilung auf Eingang, Verarbeitung und Ausgang wählt die Spezifikation frei.

| | |
|---|---|
| Stärken | Wenig Fehlerquellen, schnell zu testen. |
| Schwächen | Der Prozess entscheidet nichts und führt keine Fachdaten nach. |
| Chancen | Später lassen sich Auswahlen und Zweige ergänzen. |
| Risiken | Aktivitäten ohne Anwendung (zum Beispiel Mängelmail ohne Mängel) bleiben im Ablauf. |

### Option B: Prozesse mit Auswahl, Parallelität und automatischem Versand

Auswahlen für Antrag des Inspektors, Befund und Versandart; automatischer Mailversand durch ein Modul.

| | |
|---|---|
| Stärken | Nah an der UC-Doku, weniger manuelle Schritte. |
| Schwächen | Mehr Konfiguration, Ausdrücke und Entwicklungsbedarf. |
| Chancen | Verwendet Antragsstatus, Befund und Versandart aus den Fachdaten. |
| Risiken | Fehlersuche bei einem ersten Test. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Alle Aktivitäten sind frei (keine Standardaktivitäten). Mails an Externe sind Aktivitäten beim Prozesseigentümer. Entwicklungsbedarf: automatischer Mailversand, Verzweigung nach Befund, Nachführen der Fachdaten.

## Warum

Der erste Test soll eine «Perlenschnur» liefern, ohne Aufwand für die Fehlersuche. Die Prozessstruktur lässt sich später erweitern.

## Rückwirkungen

Die Fachdaten Antragsstatus, Befund, Versandart und Verfügungsart werden vorerst von Hand geführt und von keinem Prozess ausgewertet. Die Kataloge bleiben bestehen. Nachprüfung und Nachkontrolle legt die Zulassungsstelle von Hand als Geschäftsvorfall an.
