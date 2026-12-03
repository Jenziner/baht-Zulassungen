# ActaNova-Spezifikation Status

**System:** BAHT Schiffszulassung
**Last updated:** 2026-12-03

## Profil und Sprache

| Punkt | Festlegung |
|---|---|
| Gesprächspartner (Rolle) | Business Analyst |
| Niveau | Profi |
| Gesprächssprache / Dokumentsprache | Deutsch / Deutsch |
| Anrede | Du |
| Freigabe | Benutzer (gibt selbst frei) |
| ans-Version | v1.0.0 |
| ucg-Version der UC-Doku | Commit 6e74eb3 (freigegeben 2026-12-02) |

## Ausschnitt (Durchstich)

Gesamte UC-Doku (UC-001 bis UC-012), ein Durchstich. Erster Testlauf, Beschränkung auf Dossiertypen und Geschäftsarten in typen.yaml.

## Entscheidungen

| ID | Thema | Status | Entschieden am |
|---|---|---|---|
| ENT-001 | Person: zwei FDO-Typen (Eigner, Inspektor) | Entschieden | 2026-12-03 |
| ENT-002 | See und Hafen als Konfiguration, Anlegestelle als Textfeld am Schiff | Entschieden | 2026-12-03 |
| ENT-003 | Zulassung und Nummer als Fachdaten am Schiff, Nummer manuell | Entschieden | 2026-12-03 |
| ENT-004 | Konfiguration als FDO «Konfiguration-Schiffszulassung» | Entschieden | 2026-12-03 |

## Rückfragen

Siehe `rueckfragen.md`. Offene: 0 (RF-001 bis RF-005 beantwortet; UC-Doku bleibt bewusst unverändert)

## Typen

| ID | Art | Typ-Kürzel | Entscheid | Bereit für and |
|---|---|---|---|---|

FDO-Typen (Eigner, Inspektor, Schiff, Konfiguration-Schiffszulassung) sind in den ENT festgehalten, nicht in typen.yaml (v1.0.0 kennt nur Dossiertypen und Geschäftsarten).

## Lücken im Playbook v1.0.0 (aus dem Testlauf)

- KomponentenKonfiguration ist nicht beschrieben (ENT-004, Behelf über FDO).
- typen.yaml führt keine FDO-Typen und Fachdaten.
- Nummernlogik (Sperrfrist, Reservierung) ist nicht abgedeckt (RF-004).
- ans_check.py meldet eine fehlende typen.yaml als Fehler, obwohl in Runde 0 noch keine Typen existieren.

## Next session

Runde 2 Geschäfte: Dossiertypen Zulassung, Änderung, Löschung und Inspektion mit Geschäftsarten (ENT-005 ff.). Klären: Gehören Nachprüfung und Nachkontrolle zu Inspektion? Wie werden die UC-Gruppen zugeordnet (UC-003 bis UC-010, UC-012)?
