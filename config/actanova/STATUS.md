# and Status (ActaNova-Konfiguration)

**System:** BAHT Schiffszulassung
**Last updated:** 2026-12-03

## Version

| Punkt | Festlegung |
|---|---|
| and-Version | v1.0.0 (Tag, refs/tags/v1.0.0) |
| Profil | Profi, Deutsch, Du |
| Projekt-Repo | Jenziner/baht-Zulassungen, Ziel-Branch main |
| Testumgebung | vorhanden |

## Slices

| Slice | Inhalt | Erzeugt | Importiert | Log | PR |
|---|---|---|---|---|---|
| 1 | Dossiertypen (DT-001 bis DT-004), Geschäftsarten (GA-001 bis GA-003), 6 Zuordnungen | 2026-12-03 | 2026-12-03, Erfolg | IMPORT-LOG.md | and/slice-1-dossiertypen |

Datei: UVEK_BAHT_SZL_Dossiertypen-Geschaeftsarten_20261203.xlsx (nicht im Repo, Artefakt der Action).

## Offene Punkte

- Ordnungsposition 9 wird nach dem Import manuell zugewiesen (ENT-011).
- Aufbewahrung 10 Jahre nach Abschluss je Dossier ist nicht Teil der Transportdatei (ENT-011).
- Fachdaten und FDO-Typen (ENT-012) und Prozessvorlagen (ENT-013) sind nicht erzeugt, weil and v1.0.0 sie nicht kennt (Playbook Abschnitt 8: Schema nur aus echtem Beispielexport erweitern).
- Annahme Kanal-ID mehrfach verwendbar: noch nicht geprüft (erster Import).

## Next session

1. Kanal-ID bei einem zweiten Import prüfen (Playbook Abschnitt 9).
2. Für Fachdaten und FDO-Typen: Beispielexport aus ActaNova bereitstellen, danach Schema-Erweiterung per PR in and (nicht im Projekt).
3. Prozessvorlagen im Zielsystem anlegen, bevor sie in typen.yaml referenziert werden.
4. Neuere and-Version nur auf Wunsch (Changelog zeigen).
