Für die lokale Entwicklungsumgebung haben wir einen eigenen Git-Branch namens lokales-deployment angelegt, der nur den Code und die Scripts für die lokale Ausführung enthält. So richtet ihr alles in wenigen Schritten ein:

# 1. Repository klonen und Branch auschecken


```
# Repository klonen
git clone https://github.com/JustinKaram04/dhbwka-karteikarten.git
cd dhbwka-karteikarten
```

```
# Auf lokalen Deployment-Branch wechseln
git fetch origin
git checkout lokales-deployment
```
# 2. Setup-Skript ausführen

Im Root des Projekts liegt das Skript setup.sh, das folgende Aufgaben automatisiert:

1. Prüfung der Voraussetzungen: docker, docker-compose, node und npm

2. Installation der Root-Dependencies (npm install)

3. Backend konfigurieren

* cd Backend && npm install

* docker-compose up -d (MySQL-Container starten)

* Automatisch auf die Datenbank warten

* npm run build (TypeScript → JavaScript in dist/)

4. Frontend konfigurieren

* cd Frontend && npm install

* npm run build (Production-Build in Frontend/dist)

## 2.1. So wird das Skript ausführbar und startet es:

mit bash
```
chmod +x setup.sh
./setup.sh
```
# 3. Anwendung lokal starten

Nach erfolgreichem Setup stehen folgende Artefakte zur Verfügung:

* Backend: kompiliert in Backend/dist, lauscht auf http://localhost:3100

* Datenbank: MySQL-Container unter docker-compose.yml mit Service-Name db

* Frontend: statische Dateien in Frontend/dist

Nun ist es möglich das Projekt im Root zu starten mit:
```
npm start`
```
