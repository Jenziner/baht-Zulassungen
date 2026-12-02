# Entity Model

```mermaid
erDiagram
    HAUPTDOSSIER ||--o| EIGNER : "Rolle"
    HAUPTDOSSIER ||--o| INSPEKTOR : "Rolle"
    HAUPTDOSSIER ||--o{ SUBDOSSIER : "gliedert sich in"
    SUBDOSSIER ||--o{ DOKUMENT : "enthält"
    SCHIFF ||--|| SUBDOSSIER : "geführt in"
    EIGNER ||--o{ SCHIFF : "hält"
    SEE ||--o{ HAFEN : "hat"
    HAFEN ||--o{ ANLEGESTELLE : "hat"
    ANLEGESTELLE ||--o{ SCHIFF : "Liegeplatz von"
    SEE }o--o{ INSPEKTOR : "zugeteilt"
    SCHIFF ||--o| ZULASSUNG : "hat"
    ZULASSUNGSNUMMER ||--o{ ZULASSUNG : "vergeben als"
    EIGNER ||--o{ ANTRAG : "stellt"
    SCHIFF ||--o{ ANTRAG : "betrifft"
    ANTRAG ||--o{ INSPEKTION : "löst aus"
    INSPEKTOR ||--o{ INSPEKTION : "führt durch"
    INSPEKTION ||--o{ PRUEFPUNKT : "umfasst"
    PRUEFPUNKT ||--o{ MANGELMELDUNG : "wird behoben durch"
    INSPEKTION ||--|| ABNAHMEPROTOKOLL : "ergibt"
    ANTRAG ||--|| VERFUEGUNG : "entschieden durch"
    VERFUEGUNG ||--|| RECHNUNG : "begleitet von"
    VERFUEGUNG ||--o{ ZUSTELLNACHWEIS : "belegt durch"
    GEBUEHRENTARIF ||--o{ RECHNUNG : "bemisst"
    STUNDENSATZ ||--o{ RECHNUNG : "bemisst"
```

## Schiff
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Name | Text | Ja | |
| Klasse | Aufzählung (Motorboot, Segelboot) | Ja | Nur diese Werte |
| Gewicht | Zahl (kg) | Ja | Grösser als 0 [ASSUMPTION: Einheit kg] |
| Hat Motor | Ja/Nein | Ja | Bestimmt, ob der Prüfbereich Motor gilt |
| Hat Schraube | Ja/Nein | Ja | Bestimmt, ob der Prüfbereich Schraube gilt |
| Eigner | Beziehung | Ja | Genau ein Eigner (Haupteigentümer, gegenüber der Behörde verantwortlich) |
| Anlegestelle | Beziehung | Ja | Gehört zu einem Hafen am See des Antrags |
| Betriebsart | Aufzählung | Ja | Nur «privat» zulässig |

## Zulassung
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Status | Aufzählung (aktiv, gelöscht) | Ja | |
| Zulassungsnummer | Beziehung | Ja | Genau eine Nummer |
| Zugelassen am | Datum | Ja | |
| Nächste Inspektion fällig am | Datum | Ja | Frist nach C-004; bei der Verfügung aus dem Abnahmeprotokoll übernommen |
| Ausgegeben am | Datum | Nein | Datum der Übergabe von Zulassungsausweis und Schild (UC-007) |
| Gelöscht am | Datum | Nein | Nur bei Status gelöscht |
| Löschgrund | Aufzählung (Eigner, Amt, Inspektor) | Nein | Nur bei Status gelöscht (FR-010 bis FR-012) |

## Zulassungsnummer
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Seekürzel | Text | Ja | Genau 3 Buchstaben, das Kürzel eines Sees |
| Laufnummer | Zahl | Ja | Genau 5 Ziffern; Kürzel plus Laufnummer sind eindeutig |
| Gesperrt bis | Datum | Nein | Löschdatum plus 5 Jahre (FR-018) |
| Reserviert für Eigner | Beziehung | Nein | Nur dieser Eigner erhält die Nummer in der Sperrzeit wieder |

## Antrag
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Typ | Aufzählung (Zulassung, Änderung, Löschung) | Ja | |
| Eingereicht am | Datum | Ja | |
| See | Beziehung | Ja | Bestimmt die zuständigen Inspektoren |
| Inspektor | Beziehung | Nein | Manuell durch die Zulassungsstelle zugewiesen; dem See des Antrags zugeteilt |
| Status | Aufzählung (offen, in Inspektion, entschieden) | Ja | |
| Änderungsgegenstand | Aufzählung (Eigentümerwechsel, Seewechsel, Hafenwechsel, übrige Daten) | Nein | Nur bei Typ Änderung; alle gelten als Änderung mit der Pauschale von C-002 |
| Art des Wechsels | Aufzählung (Übertrag, Abmeldung) | Nein | Nur bei Eigentümerwechsel; bei Übertrag bleibt die Nummer, bei Abmeldung folgt eine Neuanmeldung mit neuer Nummer |
| Neuer Eigner | Beziehung | Nein | Nur bei Eigentümerwechsel |

## Inspektion
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Inspektor | Beziehung | Ja | Dem See des Antrags zugeteilt |
| Art | Aufzählung (Erstabnahme, periodische Nachprüfung, Nachinspektion, Nachkontrolle) | Ja | Nachkontrolle: Wiederholung der Abnahme nach Mängeln, nur für die betroffenen Bereiche |
| Durchgeführt am | Datum | Ja | |
| Aufwand | Zahl (Stunden) | Ja | Grundlage der Verrechnung (C-002) |

## Prüfpunkt
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Bereich | Aufzählung (Rumpf, Motor, Schraube, Elektronik/Navigation/Funk, Dokumente) | Ja | Motor und Schraube nur, wenn das Schiff sie hat; Dokumente umfasst Versicherungsdokumente und Wartungsbuch; jeder Bereich ist für sich gültig |
| Ergebnis | Aufzählung (ok, leichter Mangel, schwerer Mangel) | Ja | |
| Behebung bis | Datum | Nein | Nur bei Mangel; Datum der Inspektion plus 30 Tage (C-008) |
| Bemerkung | Text | Nein | Pflicht bei Mangel (UC-004 BR-002) |

## Mangelmeldung
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Gemeldet am | Datum | Ja | |
| Art | Aufzählung (Avis Eigner, Werftbericht) | Ja | Avis bei leichtem Mangel; Werftbericht bei schwerem Mangel |
| Bericht | Dokument | Nein | Pflicht bei Werftbericht |

## Abnahmeprotokoll
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Antrag des Inspektors | Aufzählung (Annahme, Ablehnung) | Ja | |
| Begründung | Text | Nein | Pflicht bei Ablehnung [ASSUMPTION] |
| Nächste Inspektion am | Datum | Nein | Bei Annahme vom Inspektor festgelegt; in der Regel 2 Jahre, bei gravierenden Beanstandungen 1 Jahr (C-004) |

## Verfügung
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Art | Aufzählung (positiv, negativ) | Ja | |
| Datum | Datum | Ja | |
| Begründung | Text | Ja | |
| Rechtsmittelbelehrung | Text | Ja | Standardtext der Vorlage |
| Versandart | Aufzählung (Mail mit Signatur, Einschreiben) | Ja | Positive Verfügung per Mail mit Signatur, negative per Einschreiben (C-003) |

## Rechnung
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Betrag | Betrag in CHF | Ja | Aus Gebührentarif, Stundensatz beziehungsweise C-002 |
| Fällig am | Datum | Ja | Von der Zulassungsstelle erfasst: Rechtskraft der Verfügung plus 30 Tage (C-001) |
| Grundlage | Aufzählung (Zulassung, Änderung, Inspektion) | Ja | |
| An SAP gemeldet am | Datum | Nein | Gesetzt durch den Abendlauf (NFR-001) |

## Zustellnachweis
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Versandart | Aufzählung (Mail, Einschreiben) | Ja | |
| Zeitpunkt | Zeitstempel | Ja | |
| Nachweis | Dokument | Ja | Bei Mail der Versandbeleg (UC-006), bei Einschreiben der eingegangene Nachweis (UC-012) |

## Gebührentarif
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Klasse | Aufzählung (Motorboot, Segelboot) | Ja | |
| Gewichtsstufe | Aufzählung (bis 500 kg, 501 bis 1000 kg, über 1000 kg) | Ja | |
| Betrag | Betrag in CHF | Ja | Konfigurativer Wert gemäss Verordnung (C-012) |
| Gültig ab | Datum | Ja | |

## Stundensatz
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Betrag je Stunde | Betrag in CHF | Ja | Konfigurativer Wert gemäss Verordnung (C-012), für alle gleich |
| Gültig ab | Datum | Ja | |

## Hauptdossier
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| UID | UUID | Ja | Vom System vergeben, unveränderlich, eindeutig |
| Mail | Text | Ja | Eindeutig; einzige technisch verpflichtende Angabe (C-009); eine Person mit mehreren Rollen hat ein Hauptdossier mit derselben Mail |
| Name | Text | Nein | Fachlich Pflicht für Eigner (UC-001 BR-002) |
| Adresse | Text | Nein | Fachlich Pflicht für Eigner (UC-001 BR-002) |

## Sub-Dossier
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Typ | Aufzählung (Eigner-Administration, Inspektor-Administration, Schiff) | Ja | Je Hauptdossier höchstens eines je Rolle; Schiff: genau eines je Schiff |
| Gelöscht am | Datum | Nein | Nur Typ Schiff; Start der 10 Jahre bis zur Archivierung (C-006) |

## Eigner
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Rolle | Beziehung zum Hauptdossier | Ja | Besteht mit dem Sub-Dossier Eigner-Administration; keine eigenen Attribute |

## Inspektor
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Rolle | Beziehung zum Hauptdossier | Ja | Besteht mit dem Sub-Dossier Inspektor-Administration |
| Seen | Beziehung | Nein | Null bis mehrere zugeteilte Seen, zugeordnet durch die Zulassungsstelle; ohne See keine Zuweisung von Schiffen (UC-003 BR-003) |

## See
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Name | Text | Ja | |
| Kürzel | Text | Ja | Genau 3 Buchstaben, eindeutig |

## Hafen
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Name | Text | Ja | |
| Mail | Text | Ja | Für Meldungen (FR-013) |
| See | Beziehung | Ja | |

## Anlegestelle
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Bezeichnung | Text | Ja | Genauer Liegeplatz im Hafen |
| Hafen | Beziehung | Ja | |

## Dokument
| Attribute | Type | Required | Validation rule |
|---|---|---|---|
| Typ | Aufzählung (Zulassungsausweis, Schild, Verfügung, Rechnung, Zustellnachweis, Abnahmeprotokoll, Werftbericht, Mail) | Ja | Mail: eingegangene und gesendete Mails werden im passenden Sub-Dossier abgelegt |
| Erstellt am | Datum | Ja | |
