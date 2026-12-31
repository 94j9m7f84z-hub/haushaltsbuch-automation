# Systemdesign

## Systemarchitektur

Die Architektur trennt Erfassung, fachliche Verarbeitung und Datenzugriff. Alle drei Erfassungswege übergeben ihre Buchungsdaten an eine gemeinsame Verarbeitungsschnittstelle. Die zentrale Buchungsverarbeitung validiert die übergebenen Daten anhand der Stammdaten und veranlasst deren Speicherung oder löst eine Fehlerprotokollierung aus.  Hilfsmodule übernehmen die Datenabfrage, Speicherung und Fehlerprotokollierung.

Diese Modularisierung gewährleistet einheitliche Verarbeitungsregeln unabhängig vom Erfassungsweg, vereinfacht deren Pflege und erleichtert die gezielte Erweiterung des Systems.

```mermaid
flowchart TD
    subgraph E[Erfassungswege]
        M[Manuelle Buchungen]
        P[Wiederkehrende Buchungen]
        W[Wallet-Transaktionen]
    end

    M --> B[Zentrale Buchungsverarbeitung]
    P --> B
    W --> B

    subgraph H[Hilfsmodule]
        L[CSV lesen]
        A[CSV schreiben]
    end


    B <--> L
    B --> A
    L <--> D
    A --> D

D[("CSV-Dateien (iCloud Drive)")]
```

## Datenmodell

Buchungen und Stammdaten werden getrennt gespeichert und über stabile IDs logisch miteinander verknüpft. Kategorien und Obergruppen beschreiben den Zweck einer Buchung, während Typen, orientiert an der 50-30-20-Regel, die Funktion einer Buchung wiedergeben. Die Erfassung von häufig frequentierten Händlern in den Stammdaten ermöglicht eine automatisierte Zuordnung von Wallet-Transaktionen über Suchbegriffe (Teile des Händlernamens). Mittels des Buchungsplans können wiederkehrende Buchungen zeitgesteuert automatisiert verarbeitet werden.

Diese Struktur unterstützt mehrdimensionale Auswertungen und erlaubt die zentrale Pflege der Klassifizierungsmerkmale, ohne bestehende Buchungsdatensätze ändern zu müssen.

```mermaid
erDiagram
    direction TB

    KATEGORIEN {
        string KategorieID PK
        string Kategorie
        string Obergruppe
    }

    TYPEN {
        string TypID PK
        string Typ
    }

    BUCHUNGEN {
        string BuchungID PK
        date Datum
        decimal Betrag
        string KategorieID FK
        string TypID FK
    }

    BUCHUNGSPLAN {
        string PlanID PK
        string KategorieID FK
        string TypID FK
    }

    HAENDLER {
        string Suchbegriff
        string KategorieID FK
        string TypID FK
    }

    KATEGORIEN ||--o{ BUCHUNGEN : kategorisieren
    TYPEN ||--o{ BUCHUNGEN : typisieren

    KATEGORIEN ||--o{ BUCHUNGSPLAN : kategorisieren
    TYPEN ||--o{ BUCHUNGSPLAN : typisieren

    KATEGORIEN ||--o{ HAENDLER : zuordnen
    TYPEN ||--o{ HAENDLER : zuordnen
```

Das vereinfachte ER-Diagramm zeigt logische Beziehungen und ausgewählte Attribute. Die Einhaltung der Schlüsselbeziehungen wird nicht durch das CSV-Format erzwungen. Fehler und unbekannte Transaktionen werden separat protokolliert.

## Architekturentscheidungen

| Anforderung | Entscheidung | Begründung und Kompromiss |
|---|---|---|
| Alltagstauglichkeit | Apple Kurzbefehle | Direkte iPhone- und Wallet-Integration; dafür Bindung an das Apple-Ökosystem. |
| Datenhoheit | Verzicht auf spezialisierte Drittanbieter-Finanzsoftware | Kontrolle über Datenstruktur und Datenbestand; technische Abhängigkeiten von iCloud Drive und Actions bleiben bestehen. |
| Flexible Weiterverarbeitung | CSV statt proprietärer Datenbank | Offenes Austauschformat; keine integrierten Transaktionsgarantien. |
| Konsistente Klassifizierung | Separate Stammdaten mit stabilen IDs | Unabhängigkeit von Bezeichnungen; konsistente Stammdatenpflege erforderlich. |
| Wartbarkeit | Modulare Komponenten und zentrale Verarbeitung | Wiederverwendbare Logik; Schnittstellenänderungen erfordern eine koordinierte Anpassung abhängiger Komponenten. |

Die Entscheidungen orientieren sich am konkreten Anwendungsfall und wägen Funktionsumfang, Wartungsaufwand und technische Komplexität gegeneinander ab.

## Zusammenspiel am Beispiel einer Wallet-Zahlung

1. Die Wallet-Automation übergibt Händler und Betrag an das zuständige Verarbeitungsmodul.
2. Ist der Händler unbekannt, wird die Transaktion protokolliert und eine manuelle Zuordnung angeboten.
3. Die zentrale Buchungsverarbeitung validiert Kategorie und Typ, erzeugt eine Buchungs-ID und übergibt den den aufbereiteten Datensatz zur Speicherung.
4. Optional wird die manuell abgefragte Händlerzuordnung mit den entsprechenden Stammdatenreferenzen hinterlegt. Künftige Zahlungen mit passendem Händlersuchbegriff können automatisch klassifiziert werden.
