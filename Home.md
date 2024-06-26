# Projektname: Autovermietung Verwaltungssystem

## Projektbeschreibung

Willkommen zum Projekt **Autovermietung Verwaltungssystem**! Dieses Projekt zielt darauf ab, eine Webanwendung zu entwickeln, die es Nutzern ermöglicht, eine Autovermietung effizient zu verwalten. Unsere Anwendung bietet folgende Hauptfunktionen:

- **Mitarbeiterverwaltung**: Verwaltung von Mitarbeitern, einschließlich der Erfassung von persönlichen Daten, Arbeitszeiten und Rollen innerhalb des Unternehmens.
- **Fahrzeugverwaltung**: Verwaltung des Fuhrparks, einschließlich der Registrierung von Fahrzeugen, Wartungsinformationen und Verfügbarkeitsstatus.
- **Mietstationsverwaltung**: Verwaltung der verschiedenen Mietstationen, einschließlich Adressinformationen, Öffnungszeiten und Kontaktinformationen.
- **Performance-Übersicht**: Bereitstellung einer Übersicht mit Performance-Daten, wie z.B. Auslastung der Fahrzeuge, Umsatzstatistiken und Kundenzufriedenheit.

## Funktionen

### Mitarbeiterverwaltung
- Hinzufügen, Bearbeiten und Löschen von Mitarbeiterinformationen
- Zuweisung von Rollen und Verantwortlichkeiten
- Verfolgung von Arbeitszeiten und Anwesenheit

### Fahrzeugverwaltung
- Registrierung neuer Fahrzeuge
- Verfolgung von Wartungs- und Reparaturhistorie
- Verwaltung des Verfügbarkeitsstatus der Fahrzeuge

### Mietstationsverwaltung
- Hinzufügen, Bearbeiten und Löschen von Mietstationen
- Verwaltung der Kontaktdaten und Öffnungszeiten
- Zuweisung von Fahrzeugen zu bestimmten Mietstationen

### Performance-Übersicht
- Analyse der Fahrzeugauslastung
- Umsatzstatistiken nach Zeitraum und Station
- Berichte zur Kundenzufriedenheit und Feedback

## Installation

Um das Projekt lokal zu installieren, führen Sie bitte die folgenden Schritte aus:

1. Klonen Sie das Repository:
   ```bash
   git clone https://github.com/MultiKnacker/Projekt-WIN
2. Installieren Sie docker desktop oder docker
3. Navigieren Sie in das Projekt root Verzeichnis und führen sie folgendes aus:
   ```bash
   docker compose up -d
4. Nun können Sie im browser unter http://localhost:8080/ die Webseite erreichen. Der Port kann in der docker-compose.yaml Datei auch beliebig eingestellt werden. Er muss aber frei sein.
5. Die vordefinierten User sind "test@test.de" mit dem Passwort "test"
6. Die Datenbank ist bereits mit einigen dummy Daten gefüllt, mit welchen die Webseite erkundet werden kann

## Technologie-Stack
- **Frontend:** <img src="https://upload.wikimedia.org/wikipedia/commons/3/3c/Flask_logo.svg" width="30" />
- **Backend:** <img src="https://upload.wikimedia.org/wikipedia/commons/3/3c/Flask_logo.svg" width="30" />
- **Datenbank:** <img src="https://webimages.mongodb.com/_com_assets/cms/kuyjf3vea2hg34taa-horizontal_default_slate_blue.svg?auto=format%252Ccompress" width="30" />
- **Stile:** <img src="https://upload.wikimedia.org/wikipedia/commons/b/b2/Bootstrap_logo.svg" width="30" />

## Mitwirkende
Nico Dahlhaus [KnusperKing](https://github.com/MultiKnacker)

Fabian 

Yakup Kaya