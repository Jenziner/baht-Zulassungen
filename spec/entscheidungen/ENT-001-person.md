# ENT-001: Eigner und Inspektor als eine Person

**Status:** Entschieden
**Runde:** Register
**Datum:** 2026-12-07

## Frage

Werden Eigner und Inspektor als zwei Fachdatenobjekttypen oder als ein gemeinsamer Typ Person abgebildet?

## Ausgangslage und Quellen

UC-001, UC-002, UC-011, Entity-Modell (Hauptdossier, Eigner, Inspektor), C-009 (Mailadresse identifiziert), RF-001. Eine Person kann zugleich Eigner und Inspektor sein.

## Optionen

### Option A: Ein Typ Person mit Rollen

Eine Person (Mail, UID, Name, Adresse, Telefon, Seen). Die Rolle ergibt sich aus den Verweisen: Eigner am Schiff, Inspektor am Schiff, Seen an der Person.

| | |
|---|---|
| Stärken | Eine Mailadresse ergibt genau eine Person; die Doppelrolle ist abgedeckt, ohne zwei Mailadressen zu verlangen. |
| Schwächen | Die Rolle steckt nicht im Typ; rollenspezifische Pflichtangaben sind nicht erzwingbar. |
| Chancen | Weitere Rollen ohne neuen Typ. |
| Risiken | Der Name Person ist ohne GeKonf-Präfix im gemeinsamen Katalog allgemein gehalten und kann mit anderen GeKonf kollidieren. |

### Option B: Zwei Typen Eigner und Inspektor

Je ein Typ mit eigenen Fachdaten.

| | |
|---|---|
| Stärken | Pflichtangaben je Rolle klar. |
| Schwächen | Eine Person mit beiden Rollen existiert doppelt; sie müsste zwei verschiedene Mailadressen verwenden. |
| Chancen | Einfachere Listen je Rolle. |
| Risiken | Inkonsistente Adressen bei Änderungen (UC-011). |

## Empfehlung

Option A. Die Mailadresse identifiziert die Person, und die Doppelrolle kommt vor.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Der Typ ist als Empfänger verwendbar (empfaenger: true), weil Eigner und Inspektor externe Empfänger von Mails sind. Der sichtbare Name trägt keinen GeKonf-Präfix (Wunsch des Benutzers); der Präfix SZUL steckt in Bezeichner und TransportID.

## Warum

Eine Person ist über ihre Mailadresse eindeutig. Zwei Typen würden einen Eigner, der zugleich Inspektor ist, zwingen, zwei Mailadressen zu führen.

## Rückwirkungen

Runde 4: Fachdaten der Person (Mail, UID, Name, Adresse, Telefon, Seen als Objektzeiger-Liste auf See). Das Hauptdossier pro Person entfällt (RF-001).
