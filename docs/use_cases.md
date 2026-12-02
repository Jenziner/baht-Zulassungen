# Use-Case-Übersicht: BAHT Schiffszulassung

Quelle des Diagramms ist [use_cases.puml](use_cases.puml). Diese Seite zeigt dieselben Inhalte in einer Darstellung, die GitHub direkt anzeigt. Bei Änderungen beide Dateien gleichzeitig anpassen.

Legende: durchgezogene Linie = Akteur löst den Use Case aus. Gestrichelte Linie = Akteur ist Empfänger oder beteiligt.

```mermaid
flowchart LR
    ZS(["Zulassungsstelle"])
    EI(["Eigner"])
    IN(["Inspektor"])
    ZG(["Zeitgeber"])
    HA(["Hafen"])
    subgraph SYS["BAHT Schiffszulassung"]
        direction TB
        UC001["UC-001<br/>Eigner-Konto eröffnen"]
        UC002["UC-002<br/>Inspektor-Konto eröffnen"]
        UC003["UC-003<br/>Zulassung beantragen"]
        UC004["UC-004<br/>Schiff abnehmen"]
        UC005["UC-005<br/>Mangelbehebung melden"]
        UC006["UC-006<br/>Verfügung erlassen"]
        UC007["UC-007<br/>Ausweis und Schild ausgeben"]
        UC008["UC-008<br/>Änderung beantragen"]
        UC009["UC-009<br/>Zulassung löschen"]
        UC010["UC-010<br/>Nachprüfung auslösen"]
        UC011["UC-011<br/>Kontodaten ergänzen"]
        UC012["UC-012<br/>Zustellnachweis ablegen"]
    end
    ZS --> UC001
    ZS --> UC002
    ZS --> UC003
    ZS --> UC004
    ZS --> UC005
    ZS --> UC006
    ZS --> UC007
    ZS --> UC008
    ZS --> UC009
    ZS --> UC011
    ZS --> UC012
    ZG --> UC010
    UC001 -.-> EI
    UC002 -.-> IN
    UC003 -.-> EI
    UC004 -.-> IN
    UC004 -.-> EI
    UC005 -.-> EI
    UC006 -.-> EI
    UC006 -.-> HA
    UC007 -.-> EI
    UC008 -.-> EI
    UC008 -.-> HA
    UC009 -.-> EI
    UC009 -.-> IN
    UC009 -.-> HA
    UC010 -.-> EI
    UC010 -.-> IN
    UC011 -.-> EI
    UC011 -.-> IN
```

## Use Cases

| ID | Name | Auslöser | Empfänger/Beteiligte |
|---|---|---|---|
| UC-001 | Eigner-Konto eröffnen | Zulassungsstelle | Eigner |
| UC-002 | Inspektor-Konto eröffnen | Zulassungsstelle | Inspektor |
| UC-003 | Zulassung beantragen | Zulassungsstelle | Eigner |
| UC-004 | Schiff abnehmen | Zulassungsstelle | Inspektor, Eigner |
| UC-005 | Mangelbehebung melden | Zulassungsstelle | Eigner |
| UC-006 | Verfügung erlassen | Zulassungsstelle | Eigner, Hafen |
| UC-007 | Ausweis und Schild ausgeben | Zulassungsstelle | Eigner |
| UC-008 | Änderung beantragen | Zulassungsstelle | Eigner, Hafen |
| UC-009 | Zulassung löschen | Zulassungsstelle | Eigner, Inspektor, Hafen |
| UC-010 | Nachprüfung auslösen | Zeitgeber | Eigner, Inspektor |
| UC-011 | Kontodaten ergänzen | Zulassungsstelle | Eigner, Inspektor |
| UC-012 | Zustellnachweis ablegen | Zulassungsstelle | – |
