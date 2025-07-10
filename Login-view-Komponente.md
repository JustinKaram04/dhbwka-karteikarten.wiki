# Dokumentation der Eigenleistung – Louis

## Inhaltsverzeichnis

1. [Einleitung](#einleitung)
2. [Überblick über das Projekt](#überblick-über-das-projekt)
3. [Mein Beitrag im Entwicklungsprozess](#mein-beitrag-im-entwicklungsprozess)
    1. [GetDataService: Datenzugriff und Backend-Anbindung](#getdataservice-datenzugriff-und-backend-anbindung)
    2. [Login-Komponente: Benutzeroberfläche und Routing](#login-komponente-benutzeroberfläche-und-routing)
    3. [Lernmodus: Business-Logik und Auswahlmechanismus](#lernmodus-business-logik-und-auswahlmechanismus)
4. [Technische Herausforderungen und Lösungen](#technische-herausforderungen-und-lösungen)
5. [Fazit](#fazit)

---

## Einleitung

Im Rahmen unseres web-engineering Projekts habe ich maßgeblich an der Konzeption und Implementierung zentraler Funktionalitäten mitgewirkt. Mein Fokus lag insbesondere auf der Entwicklung der frühen Datenzugriffslogik, der Gestaltung der Login-Komponente sowie der Ausarbeitung der Business-Logik für den Lernmodus. Im Folgenden erläutere ich detailliert meinen Beitrag und die zugrundeliegenden technischen Überlegungen.

## Überblick über das Projekt

Die Anwendung dient der Verwaltung und dem Lernen von digitalen Karteikarten. Sie ist als moderne Angular-Applikation mit einem REST-basierten Backend konzipiert. Die Nutzer können Themengebiete, Unterthemen und zugehörige Karteikarten anlegen, bearbeiten und im Lernmodus abfragen.


## Mein Beitrag im Entwicklungsprozess

### GetDataService: Datenzugriff und Backend-Anbindung

Zu Beginn der Entwicklung habe ich den **GetDataService** konzipiert und implementiert. Ursprünglich basierte dieser Service auf einer lokalen JSON-Datei, wodurch sehr früh ein prinzipiell funktionierendes Backend mit REST-API zur Verfügung stand. Dies ermöglichte es, die grundlegenden Datenflüsse zwischen Frontend und Backend zu etablieren und die spätere Umstellung auf eine echte Datenbank nahtlos zu gestalten.

**Wesentliche Aspekte:**
- **Kapselungsprinzip:** Die Schnittstelle des GetDataService blieb über den gesamten Projektverlauf weitgehend unverändert. Dadurch konnten spätere Backend-Änderungen ohne Anpassungen im Frontend erfolgen.
- **REST-API:** Bereits in der frühen Phase wurde die Kommunikation über HTTP-Endpunkte abstrahiert, was die spätere Integration des echten Backends erheblich erleichterte.

### Login-Komponente: Benutzeroberfläche und Routing

Ich habe die **Login-Komponente** als Angular-Komponente entwickelt, wobei mein Schwerpunkt auf der Gestaltung der Benutzeroberfläche und der Implementierung des Routings lag. Die Entwicklung der Authentifizierungslogik erfolgte erst bedeutend später durch ein Teammitglied und ist daher als eigene (insbesondere sicherheitsrelevante) Funktionalität anzusehen. Die Komponente ermöglicht die Eingabe von Benutzerdaten, die Erstregistrierung und die Navigation zwischen Login, Dashboard und Unterthema-Komponenten.

**Details zur Umsetzung:**
- **View-Logik:** Die Komponente (`login.component.ts` und `login.component.html`) ist für die Darstellung und das Handling der Formulareingaben zuständig.
- **Routing:** Ich habe die ersten Routen zwischen den Kernkomponenten eingerichtet, sodass eine intuitive Navigation innerhalb der Anwendung möglich wurde.
- **Abstraktion:** Die Authentifizierungs- und Business-Logik wurde bewusst ausgelagert, um eine klare Trennung zwischen Präsentations- und Geschäftslogik zu gewährleisten.

### Lernmodus: Business-Logik und Auswahlmechanismus

Ein zentrales Element meines Beitrags ist die Entwicklung der **Business-Logik für den Lernmodus**. Während die UI-Komponente des Lernmodus von einem anderen Teammitglied umgesetzt wurde, habe ich die zugrundeliegende Logik für das Auswählen und Abfragen der Karteikarten entwickelt.

**Kernpunkte:**
- **Karten-Auswahl:** Die Auswahl der Karteikarten erfolgt über den GetDataService, zunächst aus einer vorläufigen JSON-Datenbank, später aus dem echten Backend.
- **Weighted Random Selection:** Ich habe einen Selection-Service entwickelt, der eine randomisierte Abfolge der Karten mit ungleicher Wahrscheinlichkeit ermöglicht. Dadurch werden Karten, die noch nicht gut beherrscht werden, häufiger angezeigt.
- **History-Mechanismus:** Um das Zurückgehen im Lernmodus zu ermöglichen, wurde eine History der Zufallsauswahl implementiert. Die aktuelle Positionierung erfolgt über ein History-Array, sodass Nutzer gezielt zu vorherigen Karten zurückkehren können.

**Beispielhafte Komponenten und Services:**
- [`flashcard-preview.component.ts`](Frontend/src/app/features/flashcard-preview/flashcard-preview.component.ts): Bindet die Auswahl- und Fortschrittslogik ein (nicht von mir entwickelt).
- [`WeightedRandomSelectionService`](Frontend/src/app/core/services/weighted-random-selection.service.ts): Realisiert die gewichtete Zufallsauswahl und History-Verwaltung.

## Technische Herausforderungen und Lösungen

- **Abstraktion der Datenzugriffslogik:** Durch die frühe Einführung des GetDataService konnte die Backend-Implementierung mehrfach ausgetauscht werden, ohne das Frontend anpassen zu müssen.
- **Randomisierte Auswahl mit History:** Die Kombination aus zufälliger Auswahl und der Möglichkeit, zurückzugehen, erforderte eine durchdachte Speicherung der Auswahlhistorie.
- **Trennung von UI und Business-Logik:** Die klare Aufteilung ermöglichte parallele Entwicklung und erleichterte die Wartbarkeit des Codes.

## Fazit

Mein Beitrag zum Projekt bestand in der Entwicklung tragender Strukturen für Datenzugriff, Routing und Lernlogik. Durch die konsequente Anwendung von Kapselungs- und Abstraktionsprinzipien konnte eine robuste und flexible Architektur geschaffen werden, die sowohl die Weiterentwicklung als auch die Wartung der Anwendung nachhaltig.

<img width="2500" height="500" alt="NVVM leicht anders" src="https://github.com/user-attachments/assets/cd4bee02-d6ca-41bb-bdb5-78c1a9d59a6c" />
