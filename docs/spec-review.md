# Spec-Review

**System:** BAHT Schiffszulassung
**Stand:** 2026-12-02
**Art:** Bericht (keine Änderung der Spezifikation durch den Review selbst)
**Methode:** Prüfung von Hand durch den Coach, nicht maschinell. Grundlage sind `main` nach PR #5 und PR #6.

## 1. Deterministische Prüfung

| Prüfung | Ergebnis |
|---|---|
| Jeder UC im Diagramm hat eine Datei und umgekehrt | 12 von 12 |
| Namen stimmen wörtlich überein | Ja |
| Alle ID-Verweise (FR, C, NFR, BR, UC) lösen auf | Ja |
| Jede FR ist von mindestens einem UC realisiert | Nein: FR-021 (FR-002, FR-019 und FR-020 sind Obsolete) |
| Kein kopierter Regeltext | Ausnahme: CHF 50.00 steht ausgeschrieben in UC-004, UC-008 und UC-009 (siehe Advisory 2) |

## 2. In diesem Review behoben

1. UC-003: Der Inspektor wird im Antrag und am Schiff festgehalten. Damit ist die Precondition von UC-010 erfüllbar.
2. `use_cases.puml`: Empfänger ergänzt (UC-008 Hafen, UC-009 Eigner und Inspektor, UC-010 Eigner und Inspektor).
3. Nachkontrolle ohne Auslöser: UC-005 legt mit der ersten Mangelmeldung einen Antrag «Nachkontrolle» an (neu BR-004). Entity-Modell, Antrag, und UC-004 Precondition angepasst. Die Nachinspektion läuft als Nachprüfung mit Frist 1 Jahr. ASSUMPTION (vom Benutzer bestätigt am 2026-12-02): UC-005 setzt eine aktive Zulassung voraus.
4. UC-012: Goal und Precondition gelten für jede Verfügung per Einschreiben (UC-006 A1 und UC-009 A1).
5. UC-008: Die Hafenmeldung beim Seewechsel erfolgt nur noch in Schritt 8 (vorher doppelt in A4 Schritt 6 und Schritt 8).

## 3. Advisory (nicht behoben)

1. FR-021 (Sicht der Zulassungsstelle auf alle Schiffe, Dossiers und Konten) hat keinen UC. Entweder als Anforderung an die Oberfläche belassen oder neu klassifizieren.
2. Die Pauschale CHF 50.00 steht ausgeschrieben in UC-004, UC-008 und UC-009, obwohl der Wert konfigurativ ist (C-012). Besser nur auf C-002 verweisen.
3. UC-009 hat 10 Hauptschritte (Vorgabe 3 bis 9) und läuft über zwei Sitzungen (Verfügung, später Rechtskraft). Bewusste Entscheidung, aber ein Risiko beim Zielniveau.
4. UC-006 BR-002: Offen ist, ob die für den Eigner reservierte Nummer bei einem Neuantrag automatisch wieder vergeben wird oder nur zulässig ist. TC-008 prüft nur, dass ein anderer Eigner sie nicht erhält.
5. UC-010 und Seen-Entzug (UC-011 BR-003): Der Nachprüfungsantrag nimmt den Inspektor des Schiffs, auch wenn ihm der See inzwischen entzogen wurde. Bewusst offen gelassen, organisatorisch noch nie vorgekommen (entschieden am 2026-12-02).
6. NFR-002 (Montag bis Freitag, 07:00 bis 19:00 Uhr) und der nächtliche Zeitgeberlauf von UC-010: Der Lauf liegt ausserhalb der garantierten Verfügbarkeit. Die Spezifikation sagt nicht ausdrücklich, dass der Lauf davon unberührt ist.
7. Sprache: UC-004 BR-001 «vom dem Antrag» sollte «von dem Antrag» heissen.

## 4. Testbarkeit

- TC-001 bis TC-009 decken 11 von 12 UCs ab.
- UC-011 (Kontodaten ergänzen) ist in keiner Journey enthalten. Die Details prüft der UC-eigene Test (Playbook, Abschnitt 9).
- Jeder Ablauf der UCs ist durch mindestens einen Test impliziert; die Journeys prüfen die Nahtstellen.
