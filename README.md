# Haushaltsbuch – Automatisierte Finanzdatenerfassung

Das Projekt ersetzt eine bisher manuelle Haushaltsbuchführung durch ein teilautomatisiertes System im Apple-Ökosystem. Ziel ist es, den Erfassungsaufwand zu reduzieren, Finanzdaten unabhängig von spezialisierter Drittanbieter-Finanzsoftware zu verwalten und eine strukturierte Datengrundlage für spätere Auswertungen zu schaffen.

Die Lösung kombiniert manuelle Buchungen, zeitgesteuerte wiederkehrende Buchungen und die automatische Verarbeitung von Wallet-Zahlungen in einem zentralen, anwendungsunabhängigen Datenbestand.

## Anforderungen und Designentscheidungen

- **Alltagstauglichkeit:** Apple Kurzbefehle ermöglicht die direkte Integration in das iPhone und dessen Wallet-Funktion.
- **Anwendungsunabhängigkeit:** CSV-Dateien in iCloud Drive gewährleisten ein offenes Austauschformat für unterschiedliche Auswertungstools.
- **Datenkonsistenz:** Separate Stammdaten mit stabilen IDs ermöglichen eine zentrale Pflege von Kategorien und Buchungstypen.
- **Wartbarkeit:** Eine gemeinsame Buchungsschnittstelle und wiederverwendbare Module vermeiden redundante Verarbeitungslogik.

## Technische Umsetzung

Das System besteht aus acht modularen Apple-Kurzbefehlen und zwei iPhone-Automationen. Die Komponenten kommunizieren über Wörterbücher und nutzen wiederverwendbare Module zum Lesen, Suchen und Schreiben von CSV-Daten sowie zur Fehlerprotokollierung.

Die Fälligkeitslogik berücksichtigt Monatsintervalle und unterschiedliche Monatslängen. Wallet-Zahlungen werden regelbasiert anhand von Händlersuchbegriffen klassifiziert; neue Händlerzuordnungen können interaktiv ergänzt werden. Die App Actions erzeugt UUIDs zur eindeutigen Identifikation der Buchungen.

```mermaid
flowchart TD
    M[Manuelle Erfassung] --> B[Zentrale Buchungsverarbeitung]
    T[Tägliche Automation] --> P[Fälligkeitsprüfung]
    W[Wallet-Automation] --> H[Händlerklassifizierung]
    P --> B
    H --> B
    S[(CSV-Stammdaten)] --> P
    S --> H
    S --> B
    B -->|Gültig| A[CSV-Schreibmodul]
    B -->|Validierungsfehler| E[Fehlerprotokollierung]
    E --> A
    H -->|Unbekannte Transaktionen| A
    A --> D[(Buchungsdaten)]
    A --> L[(Protokolle)]
```

## Datenqualität und Robustheit

- Zentrale Validierung von Kategorien und Buchungstypen anhand der Stammdaten.
- Einheitliche Datums- und Betragsformate, CSV-Feldbereinigung und Beschränkung auf zulässige Zieldateien.
- Protokollierung und Benachrichtigung bei erkannten Klassifizierungsfehlern.
- Separate Protokollierung unbekannter Wallet-Transaktionen vor der Benutzerinteraktion.
- Wiederkehrende Buchungen werden erst nach erfolgreicher Speicherung als ausgeführt markiert. Auch neue Händlerzuordnungen werden erst nach Speicherung der jeweiligen Buchung angelegt.

## Entwicklungsstand und Ausblick

Version 1.0 befindet sich im produktiven Einsatz. Die Wallet-Integration ist auf Euro-Ausgaben beschränkt. Eine allgemeine Duplikatprüfung, transaktionssichere Schreibzugriffe und eine umfassende Behandlung technischer Laufzeitfehler sind nicht implementiert.

Der nächste Entwicklungsschritt ist der Aufbau einer neuen Auswertungslösung zur Ablösung des bisherigen Apple-Numbers-Systems. Weitere technische Verbesserungen betreffen insbesondere die Kennzeichnung der Datenherkunft und eindeutige Vorgangsreferenzen.

## Weiterführende Dokumentation

[Systemdesign](docs/Systemdesign.md) – Vertiefender Einblick in die Systemarchitektur, das logische Datenmodell und die zugrunde liegenden Architekturentscheidungen.
