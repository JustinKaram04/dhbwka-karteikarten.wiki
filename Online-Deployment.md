# 1. Online-Deployment

## 1.1 Frontend auf GitHub Pages

Warum?

GitHub Pages bietet einen kostenlosen, stabilen Hosting-Service für statische Seiten. Durch Continuous Deployment über das Main-Branch-Commit ist unser Frontend sofort nach jedem Push verfügbar, ohne manuelle Schritte.

Wie läuft’s ab?

*  Jeder Push auf den Main-Branch triggert automatisch eine GitHub Action, die:

> das Repository auscheckt,

> im Frontend-Ordner npm ci und npm run build -- --prod ausführt,

> das erzeugte dist/-Verzeichnis auf dieselbe Branch deployed.

* GitHub Pages serviert den Inhalt von dist/ unter https://justinkaram04.github.io/dhbwka-karteikarten/.

So haben wir stets ein aktuelles Frontend, sobald Code­Änderungen in Main gemerged sind.

## 1.2 Backend als Docker-Service auf Render

Warum Render?

Render kombiniert native Docker-Unterstützung mit Zero-Downtime-Deploys und einem integrierten Managed-Database-Service. Wir profitieren von:

* Vollständigem Build‐Kontext via Dockerfile,

* automatischem Neuaufbau bei jedem Push auf Main,

* SSL-Verschlüsselung,

* und Verwaltung einer hochverfügbaren PostgreSQL-Instanz.

### 1.2.1. Schritte zur Einrichtung:

* Repository-Verknüpfung

> Im Render-Dashboard neuen Web Service anlegen.

> GitHub-Repo und Main-Branch auswählen.

> Environment: Docker.

> Root Directory: backend (Kontext für Docker-Build).

> Dockerfile Path: backend/Dockerfile.

### 1.2.2. Umgebungsvariablen

Render stellt nach Erstellen einer Managed-PostgreSQL-Instanz automatisch Host, Port, Datenbankname, Benutzer und Passwort als From Database-Variablen zur Verfügung.

Zusätzlich setzen wir manuell:


JWT_ACCESS_SECRET=<starkes-secret>
JWT_REFRESH_SECRET=<starkes-secret>
ACCESS_TOKEN_EXP=3600
REFRESH_TOKEN_EXP=10000
CLIENT_ORIGIN=https://justinkaram04.github.io
NODE_ENV=production

Diese Werte liest unser Backend via envalid aus und validiert sie beim Start.

### 1.2.3. Automatisches Deploy

Bei jedem Push auf Main erkennt Render die Änderung, führt docker build (Multi-Stage) und docker run mit den gesetzten Env-Vars aus.

### BuildKit cached Layer, beschleunigt Folgebuilds.

### Zero-Downtime: Alte Container werden nur beendet, sobald neue bereit sind.

## 1.3. Wechsel zu PostgreSQL

Ursprünglich lokal mit MySQL betrieben, haben wir für Render auf PostgreSQL umgestellt:

* In ormconfig.ts den Datenbank-Typ von mysql → postgres geändert.

* Im package.json mysql2 durch den pg-Treiber ersetzt.

* Alle SQL-Operationen und Migrationen funktionieren identisch weiter.