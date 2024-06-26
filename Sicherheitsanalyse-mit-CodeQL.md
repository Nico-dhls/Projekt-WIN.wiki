# Sicherheitsanalyse mit CodeQL in GitHub

## Einführung
CodeQL ist ein leistungsfähiges Werkzeug zur Analyse von Code, das in GitHub integriert ist. Es ermöglicht Entwicklern, Sicherheitslücken und Fehler im Code zu erkennen. Diese Anleitung zeigt, wie man eine Sicherheitsanalyse mit CodeQL einrichtet und durchführt.

## Voraussetzungen
- Ein GitHub-Konto
- Ein Repository, in dem die Analyse durchgeführt werden soll
- Administratorrechte für das Repository

## Einrichtung von CodeQL

### Schritt 1: GitHub Actions aktivieren
Um CodeQL nutzen zu können, müssen GitHub Actions in Ihrem Repository aktiviert sein.

1. Navigieren Sie zu Ihrem Repository auf GitHub.
2. Klicken Sie auf die Registerkarte **Actions**.
3. Klicken Sie auf **New workflow** oder wählen Sie eine bestehende Workflow-Vorlage aus.

![GitHub Actions aktivieren](https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/cb57a87c-1f78-4086-91a0-bd3a7b7bfad9)

### Schritt 2: CodeQL-Workflow hinzufügen
Fügen Sie den CodeQL-Workflow zu Ihrem Repository hinzu.

1. Wählen Sie **Set up this workflow** unter der CodeQL-Analyse aus.
2. Überprüfen Sie die Datei `.github/workflows/codeql-analysis.yml` und passen Sie sie bei Bedarf an.

```yaml
name: "CodeQL"

on:
  push:
    branches: [ "main" ]
  pull_request:
    # Optional, falls Sie Pull Requests analysieren möchten
    branches: [ "main" ]
  schedule:
    - cron: '0 0 * * 0'

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    strategy:
      matrix:
        language: [ 'java', 'javascript', 'python' ] # Passen Sie die Sprachen an, die in Ihrem Projekt verwendet werden

    steps:
    - name: Checkout repository
      uses: actions/checkout@v2

    - name: Initialize CodeQL
      uses: github/codeql-action/init@v1
      with:
        languages: ${{ matrix.language }}

    - name: Autobuild
      uses: github/codeql-action/autobuild@v1

    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v1
```

3. Committen Sie die Datei in Ihr Repository.

### Schritt 3: Workflow ausführen
Nachdem der Workflow hinzugefügt wurde, wird er automatisch bei jedem Push oder Pull Request auf den definierten Branches ausgeführt.

![Workflow ausführung](https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/8faa81c2-1e7a-4935-bc6c-d1859612b291)


## Ergebnisse der Analyse anzeigen
Nach der Ausführung des Workflows können die Ergebnisse der CodeQL-Analyse direkt auf GitHub angezeigt werden.

1. Navigieren Sie zu Ihrem Repository.
2. Klicken Sie auf die Registerkarte **Security**.
3. Wählen Sie **Code scanning alerts** aus, um die gefundenen Sicherheitslücken und Schwachstellen anzuzeigen.

![Analyse Ergebnisse](https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/7aabe443-ffe4-41a6-ab08-e5643c5defb9)

## Behandlung der Ergebnisse
Überprüfen Sie die aufgeführten Sicherheitswarnungen und beheben Sie diese im Code. Jede Warnung enthält detaillierte Informationen und Vorschläge zur Behebung.

![Behandlung der Ergebnisse](https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/528b2908-d71b-4da6-b10d-7751a38bb2e7)

Nachdem die aufgelisteten Fehler manuell im Quellcode behandelt wurden, sieht das Ergebnis deutlich anders aus:

![Nach der Fehlerbehandlung](https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/00b7bab9-34dc-459d-9afa-7b4fc6aa8938)

Es ist noch ein Alarm zu sehen, dieser ist allerdings nur darauf zurückzuführen, dass Flask im Debug modus läuft, was aktuell allerdings nicht schlimm ist, da das Projekt noch WIP ist. Die aktuellen Sicherheitslücken können Sie [hier](https://github.com/MultiKnacker/Projekt-WIN/security/code-scanning) sehen.

## Fazit
Durch die Integration von CodeQL in GitHub können Sie regelmäßig Sicherheitsanalysen Ihres Codes durchführen und Sicherheitslücken frühzeitig erkennen und beheben. Dies trägt erheblich zur Sicherheit und Qualität Ihres Projekts bei.

---

Bitte fügen Sie die entsprechenden Screenshots an den markierten Stellen hinzu, um die Anleitung visuell zu unterstützen.