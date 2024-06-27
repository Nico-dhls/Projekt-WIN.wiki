
# Docker Image CI Workflow

In diesem Wiki-Eintrag wird der CI-Workflow für das Docker-Image in GitHub beschrieben. Dieser Workflow automatisiert den Prozess des Buildens, Testens und Deployens von Docker-Images, um sicherzustellen, dass immer die aktuellste und stabilste Version verfügbar ist.

## Übersicht

Der CI-Workflow für das Docker-Image besteht aus folgenden Schritten:

1. **Build**: Erstellen des Docker-Images.
2. **Test**: Ausführen von Tests auf dem Docker-Image.
3. **Push**: Hochladen des Docker-Images in ein Docker-Registry.

## Workflow-Konfiguration

Der Workflow wird durch eine GitHub Actions YAML-Datei (`.github/workflows/docker-ci.yml`) konfiguriert. Hier ist ein Beispiel für eine solche Datei:

```yaml
name: Docker CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v2

    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v1

    - name: Login to Docker Hub
      uses: docker/login-action@v1
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}

    - name: Build and push Docker image
      uses: docker/build-push-action@v2
      with:
        push: true
        tags: user/repo:latest

    - name: Run tests
      run: |
        docker run user/repo:latest pytest
```

## Schritte im Detail

### 1. Checkout Repository

Dieser Schritt überprüft den Quellcode aus dem Repository.

```yaml
- name: Checkout repository
  uses: actions/checkout@v2
```

### 2. Set up Docker Buildx

Hier wird Docker Buildx eingerichtet, das für die Erstellung von Multi-Platform-Images benötigt wird.

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v1
```

### 3. Login to Docker Hub

In diesem Schritt wird die Authentifizierung bei Docker Hub durchgeführt, um das erstellte Image hochladen zu können. Die Anmeldedaten werden sicher über GitHub Secrets verwaltet.

```yaml
- name: Login to Docker Hub
  uses: docker/login-action@v1
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
```

### 4. Build and Push Docker Image

Das Docker-Image wird gebaut und anschließend in das Docker-Registry hochgeladen.

```yaml
- name: Build and push Docker image
  uses: docker/build-push-action@v2
  with:
    push: true
    tags: user/repo:latest
```

### 5. Run Tests

Zum Abschluss werden Tests auf dem Docker-Image ausgeführt, um sicherzustellen, dass das Image korrekt funktioniert.

```yaml
- name: Run tests
  run: |
    docker run user/repo:latest pytest
```

## Screenshots

<details>
<summary>Workflow Übersicht</summary>
<img src="https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/02a9ddd8-4d9e-4550-84fd-3c0c35ad24bb" alt="Workflow Übersicht">
</details>

<details>
<summary>Build Schritt</summary>
<img src="https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/b4a64cf4-1946-49d9-a816-e41f771925c4" alt="Build Schritt">
</details>

<details>
<summary>Tests Ausführen</summary>
<img src="https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/54b0f94e-0da6-433a-9a9d-aa16f288a6b4" alt="Tests Ausführen">
</details>

In unserem Fall, werden die fertig gebauten Images auch direkt auf Dockerhub gepublisht und sind damit für uns verfügbar und ermöglichen ein schnelleres und einfacheres Deployment der Container
<details>
<summary>Images auf Dockerhub</summary>
<img src="https://github.com/MultiKnacker/Projekt-WIN/assets/79873703/3497e8e2-ab0b-40ba-986d-8f16337053bf" alt="Tests Ausführen">
</details>



## Fazit

Der Docker Image CI Workflow in GitHub Actions ermöglicht eine nahtlose und automatisierte Pipeline für das Erstellen, Testen und Bereitstellen von Docker-Images. Durch die Nutzung von GitHub Secrets wird die Sicherheit bei der Verwaltung von Anmeldedaten gewährleistet.
