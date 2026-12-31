# Haushaltsbuch – Automatisierte Finanzdatenerfassung mittels Apple Kurzbefehlen

Zweck des Systems ist eine teilautomatisierte Haushaltsbuchführung im Apple-Ökosystem bei gleichzeitiger Offenheit für unterschiedliche Auswertungstools. Es reduziert den Erfassungsaufwand gegenüber einem manuell geführten Haushaltsbuch, bleibt unabhängig von Drittanbieter-Finanzsoftware und liefert eine strukturierte Datengrundlage für spätere Auswertungen.

Die derzeit implementierte Lösung erlaubt die Erfassung und Verarbeitung manueller Buchungen in einem Unser Interface, zeitgesteuerter wiederkehrender Buchungen sowie die automatische Verarbeitung von Wallet-Zahlungen in einem zentralen, anwendungsunabhängigen Datenbestand.

Die Datenstruktur unterstützt mehrdimensionale Auswertungen und erlaubt die zentrale Pflege der Klassifizierungsmerkmale, ohne bestehende Buchungsdatensätze ändern zu müssen.

## Anforderungen und Designentscheidungen

- **Alltagstauglichkeit:** Apple Kurzbefehle ermöglicht die direkte Integration in das iPhone und dessen Wallet-Funktion.
- **Datenunabhängigkeit:** CSV-Dateien als Datenbasis gewährleisten ein offenes Austauschformat für unterschiedliche Auswertungstools.
- **Datenkonsistenz:** Separate Stammdaten mit stabilen IDs ermöglichen eine zentrale Pflege von Kategorien und Buchungstypen.
- **Wartbarkeit:** Eine gemeinsame Buchungsschnittstelle und wiederverwendbare Module vermeiden redundante Verarbeitungslogiken und erleichtern so die Anpassung des Systems.

## Technische Umsetzung

Das System besteht aus acht modularen Apple-Kurzbefehlen und zwei iPhone-Automationen. Die Komponenten kommunizieren über Wörterbücher und nutzen gemeinsame Module zum Lesen, Durchsuchen und Schreiben von CSV-Daten sowie zur Fehlerprotokollierung.

```mermaid
flowchart TD
    subgraph E[Erfassungswege]
        M[Manuelle Buchungen]
        P[Wiederkehrende Buchungen]
        W[Wallet-Transaktionen]
    end
   
subgraph H[Verarbeitung]
    M --> B[Zentrale Buchungsverarbeitung]
    P --> B
    W --> B
        L[CSV lesen]
        A[CSV schreiben]
    end

B <--> L
B --> A
L <--> X
L <--> Y
A --> Y
A --> Z

subgraph D[Daten]
    X[("Stammdaten")]
    Y[("Buchungsdaten")]
    Z[("Protokolldaten")]
end
```
## Datenmodell

Buchungen und Stammdaten werden getrennt gespeichert und über stabile IDs logisch miteinander verknüpft. Kategorien und ihnen zugeordnete Obergruppen beschreiben den Zweck einer Buchung. Typen geben die Funktion einer Buchung, orientiert an der 50-30-20-Regel, wieder. Die Erfassung von Händlernamen ermöglicht eine automatisierte Zuordnung von Wallet-Transaktionen; neue Händlerzuordnungen können interaktiv ergänzt werden. Mittels des Buchungsplans können wiederkehrende Buchungen zeitgesteuert automatisiert verarbeitet werden. Dabei berücksichtigt die Fälligkeitslogik Monatsintervalle und unterschiedliche Monatslängen. 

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

- Zentrale Validierung von Kategorien und Buchungstypen anhand der Stammdaten.
- Einheitliche Datums- und Betragsformate, CSV-Feldbereinigung und Beschränkung auf zulässige Zieldateien.
- Protokollierung und Benachrichtigung bei erkannten Klassifizierungsfehlern.
- Separate Protokollierung unbekannter Wallet-Transaktionen vor der Benutzerinteraktion.
- Wiederkehrende Buchungen werden erst nach erfolgreicher Speicherung als ausgeführt markiert. Auch neue Händlerzuordnungen werden erst nach Speicherung der jeweiligen Buchung angelegt.

## Entwicklungsstand und Ausblick

Version 1.0 befindet sich im produktiven Einsatz. Die Wallet-Integration ist auf Euro-Ausgaben beschränkt. Der nächste Entwicklungsschritt ist der Aufbau einer neuen Auswertungslösung zur Ablösung des bisherigen Apple-Numbers-Systems. Weitere technische Verbesserungen betreffen insbesondere die Kennzeichnung der Datenherkunft.
