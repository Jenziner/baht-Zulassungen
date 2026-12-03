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

Gesamte UC-Doku (UC-001 bis UC-012), ein Durchstich. Erster Testlauf, Beschränkung auf Dossiertypen und Geschäftsarten in typen.yaml. Fachdaten und Prozesse sind bewusst ausgeklammert (ENT-012, ENT-013).

## Entscheidungen

| ID | Thema | Status | Entschieden am |
|---|---|---|---|
| ENT-001 | Person: zwei FDO-Typen (Eigner, Inspektor) | Entschieden | 2026-12-03 |
| ENT-002 | See und Hafen als Konfiguration, Anlegestelle als Textfeld am Schiff | Entschieden | 2026-12-03 |
| ENT-003 | Zulassung und Nummer als Fachdaten am Schiff, Nummer manuell | Entschieden | 2026-12-03 |
| ENT-004 | Konfiguration als FDO «Konfiguration-Schiffszulassung» | Entschieden | 2026-12-03 |
| ENT-005 | Vier Dossiertypen: Zulassung, Jahreskontrolle, Änderung, Löschung | Entschieden | 2026-12-03 |
| ENT-006 | Geschäftsarten Inspektion, Nachprüfung, Nachkontrolle als Geschäftsvorfälle | Entschieden | 2026-12-03 |
| ENT-007 | Konto und Kontodaten ohne Typ (Registerpflege) | Entschieden | 2026-12-03 |
| ENT-008 | Ausgabe und Zustellnachweis in den bestehenden Dossiers | Entschieden | 2026-12-03 |
| ENT-009 | Mails im Dossier, keine Subdossiers, Mails ohne Dossier in der Mailbox | Entschieden | 2026-12-03 |
| ENT-010 | Schiff als Stammdatenverknüpfung im Dossier | Entschieden | 2026-12-03 |
| ENT-011 | Ordnungsposition 9, Aufbewahrung 10 Jahre nach Abschluss je Dossier | Entschieden | 2026-12-03 |
| ENT-012 | Keine Fachdaten in diesem Testlauf | Entschieden | 2026-12-03 |
| ENT-013 | Keine Prozesse in diesem Testlauf | Entschieden | 2026-12-03 |

## Rückfragen

Siehe `rueckfragen.md`. Offene: 0 (RF-001 bis RF-007 beantwortet; UC-Doku bleibt bewusst unverändert)

## Typen

| ID | Art | Typ-Kürzel | Entscheid | Bereit für and |
|---|---|---|---|---|
| DT-001 | Dossiertyp | Zulassung | ENT-005 | ja |
| DT-002 | Dossiertyp | Jahreskontrolle | ENT-005 | ja |
| DT-003 | Dossiertyp | Aenderung | ENT-005 | ja |
| DT-004 | Dossiertyp | Loeschung | ENT-005 | ja |
| GA-001 | Geschäftsart | Inspektion | ENT-006 | ja |
| GA-002 | Geschäftsart | Nachpruefung | ENT-006 | ja |
| GA-003 | Geschäftsart | Nachkontrolle | ENT-006 | ja |

FDO-Typen (Eigner, Inspektor, Schiff, Konfiguration-Schiffszulassung) sind in den ENT festgehalten, nicht in typen.yaml (v1.0.0 kennt nur Dossiertypen und Geschäftsarten). Sie sind ohne Fachdaten nicht transportierbar.

## Lücken im Playbook v1.0.0 (aus dem Testlauf)

- KomponentenKonfiguration ist nicht beschrieben (ENT-004, Behelf über FDO).
- typen.yaml führt keine FDO-Typen und Fachdaten.
- Nummernlogik (Sperrfrist, Reservierung) ist nicht abgedeckt (RF-004).
- ans_check.py meldet eine fehlende typen.yaml als Fehler, obwohl in Runde 0 noch keine Typen existieren.
- Ordnungsposition ist im Denkmodell genannt, aber nicht in kontext.yaml oder typen.yaml vorgesehen. Sie wird beim Deployment manuell zugewiesen (ENT-011).
- Aufbewahrungsfrist (10 Jahre nach Abschluss) ist eine Eigenschaft des Dossiers und hat in typen.yaml keinen Platz (ENT-011).
- Stammdatenverknüpfung im Dossier ist nicht beschrieben (ENT-010).
- Das Playbook sieht einen PR je Runde vor. Die Runden 3 bis 5 wurden hier zusammengefasst.

## Next session

Vorschlag für eine Folgeversion: (1) Erster Import der Transportdateien aus and (Dossiertypen und Geschäftsarten) und Prüfung der Konvention für app_version, export_user und Verknüpfungen Typ-Typ. (2) Fachdaten für Schiff, Eigner, Inspektor, Konfiguration und die Stammdatenverknüpfung (ENT-012). (3) Prozessvorlagen für die vier Dossiertypen (ENT-013). (4) Im ucg-Chat die Anpassungen aus RF-001 bis RF-007 nachführen (Hauptdossier, Sub-Dossier, Nummernlogik, Anlegestellenprüfung, Begriffe, Aufbewahrung). (5) Playbook um die genannten Lücken ergänzen.
