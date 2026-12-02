# Test Case: Erstzulassung mit Mängeln und Nachkontrolle

**Test Case ID:** TC-002
**Goal:** Ein Schiff wird trotz Mängeln erstzugelassen, der Eigner meldet die Behebung, und der Inspektor schliesst die Mängel in einer Nachkontrolle ab.
**Source:** Kein BPMN; abgeleitet aus den Use Cases
**Status:** Approved

Ausgangslage: Die Konten von Anna Muster (Eigner) und Peter Keller (Inspektor, See Zürichsee) bestehen (TC-001 Schritte 1 und 2).

| # | Step | Description | Test data | Use case |
|---|---|---|---|---|
| 1 | Antrag erfassen und Inspektor zuweisen | Wie TC-001 Schritte 3 und 4. | Schiff «Seestern», Peter Keller | [UC-003](../use_cases/UC-003-zulassung-beantragen.md) |
| 2 | Abnahme mit Mängeln erfassen | Der Inspektor meldet zwei Mängel und beantragt die Annahme. | Erstabnahme am 15.03.2027; Rumpf: leichter Mangel «Kratzer, Lack ausbessern»; Elektronik/Navigation/Funk: schwerer Mangel «Funkgerät defekt»; Aufwand 2 Stunden; Antrag Annahme | [UC-004](../use_cases/UC-004-schiff-abnehmen.md) |
| 3 | Verfügung erlassen | Die Zulassungsstelle verfügt positiv trotz Mängeln. | Zulassung ZUR-00001 | [UC-006](../use_cases/UC-006-verfuegung-erlassen.md) |
| 4 | Behebung ohne Werftbericht melden | Der Eigner meldet beide Mängel als behoben, ohne Werftbericht. Das System bittet um den Bericht; es entsteht keine Mangelmeldung und kein Antrag. | Mail von Anna Muster ohne Anhang | [UC-005](../use_cases/UC-005-mangelbehebung-melden.md) |
| 5 | Behebung vollständig melden | Der Eigner meldet beide Mängel erneut mit Avis und Werftbericht. Das System legt zwei Mangelmeldungen und einen Antrag «Nachkontrolle» an. | Avis für Rumpf; Werftbericht «Werft Meier» für das Funkgerät | [UC-005](../use_cases/UC-005-mangelbehebung-melden.md) |
| 6 | Nachkontrolle erfassen | Der Inspektor meldet das Ergebnis der Nachkontrolle der betroffenen Bereiche. | Nachkontrolle am 20.04.2027; Rumpf und Elektronik/Navigation/Funk ok; Aufwand 1 Stunde; kein neues Datum | [UC-004](../use_cases/UC-004-schiff-abnehmen.md) |

## Expected end state
- Beide Mängel haben je eine Mangelmeldung; die Fristen «Behebung bis» liegen 30 Tage nach dem 15.03.2027.
- Der Antrag «Nachkontrolle» ist «entschieden»; Verfügung und Rechnung (Pauschale plus 1 Stunde Aufwand) sind an Anna Muster zugestellt.
- «Nächste Inspektion fällig am» bleibt unverändert.
- Die Zulassung ZUR-00001 ist aktiv.
