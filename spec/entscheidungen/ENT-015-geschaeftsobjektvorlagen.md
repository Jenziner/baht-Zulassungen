# ENT-015: Geschäftsobjektvorlagen

**Status:** Entschieden
**Runde:** Konfiguration und Vorlagen
**Datum:** 2026-12-07

## Frage

Welche Geschäftsobjektvorlagen (GV-) braucht die GeKonf, und was belegen sie vor?

## Ausgangslage und Quellen

UC-003, UC-008, UC-009 und UC-010 (Anlegen der vier Geschäfte), ENT-005 (Zuschnitt der Geschäfte), ENT-011 (Initialwerte der Fachdaten), ENT-013 (Prozesse PR-001 bis PR-004), Playbook 4g (Vorlage belegt Typ, Name, Prozess und über Skripte Fachdaten vor; Skript vor dem Erstellen ist der Normalfall, Mustercode des Benutzers hat Vorrang, keine erfundenen Funktionen).

## Optionen

### Option A: Vier Vorlagen mit Prozess, ohne Skript

Eine Vorlage je Dossiertyp, die den Prozess des Dossiertyps vorbelegt. Fachdaten belegen die Initialwerte der Fachdaten vor (Antragsstatus Offen, Eingereicht am heute).

| | |
|---|---|
| Stärken | Einfach, keine erfundenen Funktionen, deckt den Test ab. |
| Schwächen | Der Prozess ist schon am Dossiertyp zugeordnet; die Vorlage bringt wenig Neues. |
| Chancen | Skripte lassen sich später ergänzen, sobald der Benutzer Mustercode liefert. |
| Risiken | Der Benutzer könnte Vorbelegungen erwarten, die nur ein Skript leisten kann. |

### Option B: Vier Vorlagen mit Skript vor dem Erstellen

Wie A, zusätzlich ein Skript, das Fachdaten vorbelegt, zum Beispiel Versandart oder Eigner.

| | |
|---|---|
| Stärken | Mehr Vorbelegung beim Anlegen. |
| Schwächen | Das Skript braucht Mustercode und Syntax des Benutzers. |
| Chancen | Passt später zur Kopplung von Objektzeiger und Stammdatenverknüpfung. |
| Risiken | Ohne Muster entstände ein erfundenes Skript und ein Fehler beim Import. |

## Empfehlung

Option A.

## Entscheid

Option A, vom Benutzer entschieden am 2026-12-07 («Lass uns die Vorlage erstellen»). Vier Vorlagen: GV-001 Neue Zulassung (Dossiertyp Zulassung, Prozess PR-001), GV-002 Neue periodische Kontrolle (Dossiertyp Periodische Kontrolle, PR-002), GV-003 Neue Änderung (Dossiertyp Änderung, PR-003), GV-004 Neue Löschung (Dossiertyp Löschung, PR-004). Keine Skripte.

## Warum

Der Benutzer will die Vorlage im Test mitnehmen, auch wenn sie noch nicht sinnvoll genutzt wird. Ein Skript ohne Mustercode wäre erfunden.

## Rückwirkungen

Die Vorlagen wirken beim Anlegen über den Prozess. Später könnte ein Skript vor dem Erstellen Eigner, Schiff und Versandart vorbelegen (Platzhalter `{{fd:FD-xxx}}`). Der Benutzer liefert dazu Mustercode.
