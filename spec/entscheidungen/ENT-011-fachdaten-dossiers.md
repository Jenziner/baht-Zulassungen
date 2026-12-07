# ENT-011: Fachdaten der Dossiers und Geschäftsvorfälle

**Status:** Entschieden
**Runde:** Fachdaten
**Datum:** 2026-12-07

## Frage

Welche Fachdaten führen die vier Dossiertypen und die drei Geschäftsarten, und wie werden Verfügung und Rechnung abgebildet?

## Ausgangslage und Quellen

UC-003 bis UC-010 und UC-012, Entity-Modell (Hauptdossier, Verfügung, Rechnung, Mangelmeldung), ENT-005 (Zuschnitt der Geschäfte), ENT-007 (Objektzeiger und Stammdatenverknüpfung), ENT-008 (Dokumente im Hauptdossier), ENT-009 (Registerkarten), Playbook 4e.

## Optionen

### Option A: Fachdaten am Dossier, Verfügung und Rechnung als Dokumente

Verfügung und Rechnung sind Dokumente im Dossier. Am Dossier stehen nur die Fachdaten, die der Prozess oder die Auswertung braucht (Verfügungsart, Versandart, Rechtskraft am, Zugestellt am, Betrag, Fällig am, An SAP gemeldet am). Den Betrag überträgt die Zulassungsstelle von Hand ins Dokument, ohne Dokumentvorlage. Die Geschäftsvorfälle teilen sich ihre Fachdaten, weil alle drei Geschäftsarten gleich ablaufen. Die Art der Mangelmeldung ergibt sich aus der Geschäftsart und ist kein Feld.

| | |
|---|---|
| Stärken | Einfach, wenige Fachdaten, passt zum Testlauf. |
| Schwächen | Betrag und Dokument können auseinanderlaufen, weil der Übertrag von Hand erfolgt. |
| Chancen | Später lassen sich Dokumentvorlagen und Dokumentfelder ergänzen. |
| Risiken | Die Rechnung wird nicht automatisch berechnet. |

### Option B: Verfügung und Rechnung als Aggregatsklassen

Verfügungen und Rechnungen sind Listen mit eigenen Fachdaten (Aggregatsklassen) am Dossier.

| | |
|---|---|
| Stärken | Mehrere Rechnungen je Geschäft möglich, klare Struktur. |
| Schwächen | Mehr Konfiguration, Aggregate im GUI schwerer zu bedienen. |
| Chancen | Auswertung über alle Rechnungen. |
| Risiken | Zu aufwendig für den Testlauf; das Modell kennt je Geschäft eine Verfügung und eine Rechnung. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07. Verfügung und Rechnung sind Dokumente, der Betrag ist ein Fachdatum, der Übertrag ins Dokument erfolgt von Hand. Die Art der Mangelmeldung entfällt (ergibt sich aus der Geschäftsart). Eingereicht am wird beim Anlegen mit dem aktuellen Datum vorbelegt. Eigner am Dossier bleibt neben dem Eigner am Schiff bestehen. Weitere Fachdaten werden im Moment nicht gebraucht.

## Warum

Die Fachdaten am Dossier sind das, was Prozess und Auswertung brauchen. Der Rest steht in den Dokumenten. Die Dossier-Felder für Schiff, Eigner, Inspektor und Neuer Eigner sind eigene Fachdaten, weil sie die Stammdatenverknüpfung VA-001 tragen und die Felder am Schiff sie nicht erben dürfen.

## Rückwirkungen

Runde 5: Der Prozess setzt den Antragsstatus, entscheidet anhand des Befunds zwischen Nachkontrolle und Nachprüfung und verwendet die Versandart (Einschreiben löst UC-012 aus). Entwicklungsbedarf: Kopplung von Objektzeiger und Stammdatenverknüpfung (ENT-007) und das Setzen von «An SAP gemeldet am» durch den Abendlauf. Runde 6: Gebührentarif und Stundensatz als Komponentenkonfiguration.
