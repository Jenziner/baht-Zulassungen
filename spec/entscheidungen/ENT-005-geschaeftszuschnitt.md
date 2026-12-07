# ENT-005: Zuschnitt der Geschäfte

**Status:** Entschieden
**Runde:** Geschäfte
**Datum:** 2026-12-07

## Frage

Welche Geschäfte werden Dossiertypen, und welche Teile eines Geschäfts werden Geschäftsvorfälle mit eigener Geschäftsart?

## Ausgangslage und Quellen

UC-003 bis UC-010, UC-012, Entity-Modell (Antrag mit Typ Zulassung, Änderung, Löschung, Nachprüfung, Nachkontrolle; Inspektion mit Art), C-004, C-008, RF-001, RF-002. Die Zulassung und die periodische Kontrolle laufen gleich ab: eine Inspektion, bei Mängeln je nach Schweregrad eine Nachkontrolle (leichter Mangel) oder eine Nachprüfung (schwerer Mangel). Änderung und Löschung kennen keine Inspektion.

## Optionen

### Option A: Vier Dossiertypen, drei Geschäftsarten

Dossiertypen Zulassung, Periodische Kontrolle, Änderung und Löschung. Geschäftsarten (Typen der Geschäftsvorfälle) Inspektion, Nachprüfung und Nachkontrolle, bei Zulassung und Periodischer Kontrolle erlaubt. Änderung und Löschung ohne Geschäftsarten.

| | |
|---|---|
| Stärken | Die gemeinsame Ablage je Geschäft bleibt erhalten, und Zulassung und periodische Kontrolle nutzen dieselben drei Geschäftsarten. Es gibt nur vier Geschäfte, wie sie das Amt versteht. |
| Schwächen | Nachprüfung und Nachkontrolle sind in der UC-Doku eigene Anträge; die Zuordnung der Status und Regeln (zum Beispiel ein offener Antrag Nachkontrolle je Schiff) muss in den Fachdaten und Prozessen nachgebaut werden. |
| Chancen | Neue Kontrollarten sind eine weitere Geschäftsart ohne neuen Dossiertyp. |
| Risiken | Verwechslung von Geschäftsart und Geschäftsvorfall im Team; die UC-Doku und die Spezifikation verwenden dann unterschiedliche Begriffe für dasselbe. |

### Option B: Fünf Dossiertypen

Dossiertypen Zulassung, Periodische Kontrolle, Änderung, Löschung und Nachkontrolle (eigenes Dossier), ohne Geschäftsvorfälle.

| | |
|---|---|
| Stärken | Nahe an der UC-Doku (Antrag Typ Nachkontrolle). Die Regel «ein offener Antrag je Schiff» ist einfach. |
| Schwächen | Die Nachkontrolle liegt in einem eigenen Dossier mit eigener Ablage, getrennt von der Inspektion, die sie auslöst. Die Nachprüfung fehlt als eigene Art. |
| Chancen | Einfachere Prozesse je Dossier. |
| Risiken | Dokumente eines Geschäfts verteilen sich auf mehrere Dossiers; das widerspricht der gemeinsamen Ablage. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Weitere Festlegungen: Die Nachinspektion der UC-Doku ist die periodische Kontrolle. Das Intervall beträgt grundsätzlich 2 Jahre; bei gravierenden Mängeln setzt der Inspektor es auf 1 Jahr und kann es später wieder auf 2 Jahre anheben. Bei Zulassung und Periodischer Kontrolle ist die Inspektion die initiale Geschäftsart. UC-001, UC-002 und UC-011 sind Pflege des Fachdatenobjekts Person und kein Geschäft. Die Abweichung zur UC-Doku (Nachprüfung und Nachkontrolle als eigene Anträge) wird bewusst nicht als Rückfrage geführt.

## Warum

Zulassung und periodische Kontrolle laufen gleich ab; die Unterschiede liegen in den Fachdaten und im Auslöser, nicht im Ablauf. Geschäftsvorfälle teilen die Ablage des Dossiers und bilden die Teile eines Geschäfts ab. So bleibt ein Geschäft an einem Ort.

## Rückwirkungen

Runde 3: Ordnungsposition und Aktivierung der vier Dossiertypen. Runde 4: Fachdaten am Dossier und am Geschäftsvorfall, auch Status und Intervall. Runde 5: Prozesse am Dossier und an den Geschäftsvorfällen. Verfügung, Rechnung und Zustellnachweis liegen als Dokumente und Fachdaten am Dossier (Runde 4).
