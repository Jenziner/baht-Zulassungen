# ENT-007: Zusammenhang von Dossier und Register

**Status:** Entschieden
**Runde:** Struktur
**Datum:** 2026-12-07

## Frage

Wie hängen die Geschäfte (Dossiers) und die Register (Fachdatenobjekte) zusammen: Objektzeiger, Stammdatenverknüpfung oder beides?

## Ausgangslage und Quellen

ENT-001 bis ENT-005, UC-003 bis UC-010, Playbook 4f. Der Objektzeiger wählt das konkrete Objekt aus und hält den Zweck fest, ist aber vom Register aus nicht sichtbar. Die Stammdatenverknüpfung ist von beiden Seiten sichtbar. ActaNova legt sie nicht automatisch zum Objektzeiger an.

## Optionen

### Option A: Objektzeiger und generische Stammdatenverknüpfung

Am Dossier hält ein Objektzeiger den genauen Zweck fest (zum Beispiel Schiff, Eigner, Inspektor). Zusätzlich verbindet eine generische Verknüpfungsart (VA-001 Betroffenes Objekt, Gegenüber VA-002 Geschäft) das Dossier mit Schiff und Person.

| | |
|---|---|
| Stärken | Der Zweck ist genau festgehalten, und das Register zeigt seine Geschäfte. |
| Schwächen | Die Verknüpfung entsteht nicht automatisch zum Objektzeiger. |
| Chancen | Alle Geschäfte zu einem Schiff oder einer Person sind am Register sichtbar. |
| Risiken | Objektzeiger und Verknüpfung können auseinanderlaufen. |

### Option B: Nur Objektzeiger

Das Dossier verweist per Objektzeiger auf die Register, es gibt keine Verknüpfungsart.

| | |
|---|---|
| Stärken | Einfach, keine Kopplung nötig. |
| Schwächen | Das Register zeigt seine Geschäfte nicht. |
| Chancen | Keine. |
| Risiken | Die Beziehung ist nur in einer Richtung auswertbar. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Die Verknüpfungsart ist ein Paar: VA-001 Betroffenes Objekt (Dossier zu Fachdatenobjekt) und VA-002 Geschäft (Fachdatenobjekt zu Dossier). Sie gilt nur für Schiff und Person, nicht für Zulassungsnummer, Hafen und See. Die Stammdatenverknüpfung wird zunächst von Hand angelegt; das dynamische Modul zur Kopplung wird zurückgestellt (Entwicklungsbedarf, nicht umgesetzt).

## Warum

Der Objektzeiger legt fest, welches Objekt welchen Zweck hatte. Nur die Verknüpfung zeigt vom Register zum Geschäft. Für den Test genügt die manuelle Verknüpfung; das Modul lohnt sich erst, wenn der Ablauf sich bewährt.

## Rückwirkungen

Runde 4: Objektzeiger am Dossier auf Schiff und Person mit fdo_typ und verknuepfung VA-001; der Check meldet dazu eine Warnung zum Entwicklungsbedarf. Eine Validierung, dass die Verknüpfung existiert, wird als Absicht festgehalten (noch nicht umgesetzt). Runde 5: Der Prozess weist die manuelle Verknüpfung als Arbeitsschritt aus, falls gewünscht.
