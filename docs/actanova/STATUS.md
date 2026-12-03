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
| ENT-005 | Vier Dossiertypen: Zulassung, Jahreskontrolle, Änderung, Löschung | Entschieden | 2026-12-03 |
| ENT-006 | Geschäftsarten Inspektion, Nachprüfung, Nachkontrolle als Geschäftsvorfälle | Entschieden | 2026-12-03 |
| ENT-007 | Konto und Kontodaten ohne Typ (Registerpflege) | Entschieden | 2026-12-03 |
| ENT-008 | Ausgabe und Zustellnachweis in den bestehenden Dossiers | Entschieden | 2026-12-03 |

## Rückfragen

Siehe `rueckfragen.md`. Offene: 0 (RF-001 bis RF-007 beantwortet; UC-Doku bleibt bewusst unverändert)

## Typen

| ID | Art | Typ-Kürzel | Entscheid | Bereit für and |
|---|---|---|---|---|
| DT-001 | Dossiertyp | Zulassung | ENT-005 | nein |
| DT-002 | Dossiertyp | Jahreskontrolle | ENT-005 | nein |
| DT-003 | Dossiertyp | Aenderung | ENT-005 | nein |
| DT-004 | Dossiertyp | Loeschung | ENT-005 | nein |
| GA-001 | Geschäftsart | Inspektion | ENT-006 | nein |
| GA-002 | Geschäftsart | Nachpruefung | ENT-006 | nein |
| GA-003 | Geschäftsart | Nachkontrolle | ENT-006 | nein |

FDO-Typen (Eigner, Inspektor, Schiff, Konfiguration-Schiffszulassung) sind in den ENT festgehalten, nicht in typen.yaml (v1.0.0 kennt nur Dossiertypen und Geschäftsarten).

## Lücken im Playbook v1.0.0 (aus dem Testlauf)

- KomponentenKonfiguration ist nicht beschrieben (ENT-004, Behelf über FDO).
- typen.yaml führt keine FDO-Typen und Fachdaten.
- Nummernlogik (Sperrfrist, Reservierung) ist nicht abgedeckt (RF-004).
- ans_check.py meldet eine fehlende typen.yaml als Fehler, obwohl in Runde 0 noch keine Typen existieren.
- Ordnungsposition ist im Denkmodell genannt, aber nicht in kontext.yaml oder typen.yaml vorgesehen. Sie wird beim Deployment manuell zugewiesen.
- Aufbewahrungsfrist (10 Jahre nach Abschluss) ist eine Eigenschaft des Dossiers und hat in typen.yaml keinen Platz.

## Next session

Runde 3 Struktur: Festhalten, was der Benutzer schon gesagt hat: Mails liegen im Dossier, in dem sie anfallen. Mails ohne Dossier (Konto, nicht zuordenbar) bleiben in der Mailbox. Das Schiff ist eine Stammdatenverknüpfung im Dossier und zeigt auf das FDO. Alle Dossiertypen liegen in der Ordnungsposition 9 (manuelle Zuweisung beim Deployment). Aufbewahrung: 10 Jahre nach Abschluss des Dossiers (RF-007). Dann ENT-009 bis ENT-011 entwerfen. Danach Runde 4 Fachdaten.
