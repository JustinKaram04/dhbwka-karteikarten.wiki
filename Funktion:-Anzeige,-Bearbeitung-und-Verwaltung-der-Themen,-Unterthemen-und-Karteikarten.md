**MatrNR: 4078886**

# 1. Funktion: Anzeige, Bearbeitung und Verwaltung der Themen, Unterthemen und Karteikarten

Im Rahmen des Projekts habe ich die Kernfunktion entwickelt, die es ermöglicht, Themen, Unterthemen (Subtopics) und Karteikarten (Flashcards) in der Anwendung anzuzeigen, zu erstellen, zu bearbeiten und zu löschen. Diese Funktion ist das Herzstück der gesamten Anwendung und bildet die Grundlage für die strukturierte Organisation und effiziente Nutzung der digitalen Karteikarten.

## 1.1 Idee und Zielsetzung

Meine Grundidee dabei war, die Daten nicht einfach nur als „flache Liste“ zu speichern, sondern klar gestaffelt und hierarchisch zu strukturieren:

*Themengebiete (z.B. „Mathematik“, „Informatik“) bilden die oberste Ebene.
*Jedes Thema enthält beliebig viele Unterthemen (z.B. „Algebra“, „Geometrie“).

*Jeder Unterpunkt kann wiederum eine eigene Sammlung von Karteikarten mit Frage und Antwort enthalten.
Dadurch lässt sich die Lernumgebung individuell und übersichtlich gestalten. Besonders wichtig war mir, dass die Nutzer ihre Inhalte einfach verwalten, flexibel anpassen und bei Bedarf löschen können.

## 1.2 Architektur und technische Umsetzung
### 1.2.1 Frontend:

Die Umsetzung im Frontend erfolgte modular nach Angular-Best-Practices, um Wiederverwendbarkeit, Übersichtlichkeit und Wartbarkeit sicherzustellen. Die Anzeige und Bearbeitung der Daten erfolgt in eigenen Komponenten:

* TopicsComponent für Themen
* SubtopicsComponent für Unterthemen
* FlashcardsListComponent für Karteikarten

Alle Komponenten kommunizieren über einen zentralen Service (GetDataService), der sämtliche HTTP-Requests für das Abrufen, Anlegen, Bearbeiten und Löschen von Daten kapselt.

Die Anzeige und Bearbeitung ist dabei stets reaktiv: Änderungen am Datenbestand (wie Hinzufügen, Bearbeiten, Löschen) werden direkt und ohne Neuladen der Seite in der Benutzeroberfläche sichtbar.

Ergänzende, gemeinsam genutzte Komponenten und Pipes:

Um den Funktionsumfang zu erweitern und das User Interface zu vereinfachen, habe ich verschiedene wiederverwendbare Komponenten und Pipes entwickelt, die direkt in die oben genannten Funktionen integriert sind:

* AddItemComponent:
Ein universell einsetzbares Formular zum Hinzufügen neuer Themen, Unterthemen oder Karteikarten. Durch die Übergabe von Parametern lässt es sich flexibel für jede Ebene verwenden und sorgt für eine einheitliche UX beim Anlegen von Inhalten.

* EditableCardComponent:
Diese Komponente stellt eine „Karte“ dar, die sowohl angezeigt als auch direkt bearbeitet werden kann. Sie ist die Grundlage für das intuitive Inline-Editing aller Objekte (egal ob Thema, Subtopic oder Flashcard).

* SearchSortPipe:
Eine eigens entwickelte Angular-Pipe, die es ermöglicht, alle Listen (Themen, Unterthemen, Karten) komfortabel zu durchsuchen und zu sortieren. Sie unterstützt verschiedene Suchfelder und Sortierkriterien (z.B. nach Name, Datum, Lernfortschritt).

* HeaderComponent:
Der Header sorgt für die einheitliche Navigation, zeigt den aktuellen Status (z.B. Login), bietet Zugriff auf die Logout-Funktion, Navigation und den (optionalen) Dark Mode. Er ist in jeder Komponente eingebunden und somit ebenfalls Teil der Funktionsumsetzung.
All diese Komponenten liegen im shared-Verzeichnis und werden in den Feature-Komponenten (features) gezielt eingebunden. Dadurch konnte ich den Code deutlich modularer, übersichtlicher und wartbarer gestalten.

### 1.2.2. Backend:

Das Backend ist in Node.js (TypeScript) mit Express und TypeORM realisiert. Die Datenbankstruktur bildet die Hierarchie der Themen, Unterthemen und Karteikarten 1:1 ab (Relationen).
Es gibt für jede Ebene eigene Endpunkte (REST-API), z.B.:

* /api/topics – Themen verwalten
* /api/topics/:topicId/subtopics – Unterthemen zu einem Thema verwalten
* /api/topics/:topicId/subtopics/:subtopicId/flashcards – Karteikarten eines Unterthemas verwalten

Die API ist so konzipiert, dass alle CRUD-Operationen (Create, Read, Update, Delete) sowohl für Themen, Unterthemen als auch für Karteikarten sauber abgebildet und abgesichert sind.

## 1.3. Wichtige Design-Entscheidungen

* Hierarchische Struktur:
Die Unterteilung in Themen, Unterthemen und Karteikarten war von Anfang an gesetzt, um das Lernen und Verwalten großer Mengen an Karteikarten übersichtlich zu gestalten.

* Modularität:
Ich habe Wert darauf gelegt, dass jede Funktion (z.B. Hinzufügen, Bearbeiten, Löschen) in einer eigenen kleinen Datei bzw. Komponente gekapselt ist, statt große, schwer wartbare Dateien zu haben. Die shared-Komponenten sind überall wiederverwendbar.

* Direkte, reaktive Anzeige:
Über Observables werden Änderungen (z.B. neue Karte angelegt oder gelöscht) direkt in der UI sichtbar, ohne dass man die Seite neu laden muss.

* Klare API-Struktur:
Die Endpunkte spiegeln die Datenstruktur und die Besitzverhältnisse exakt wider – z.B. kann man keine Karteikarte ohne Bezug zu einem Subtopic anlegen.

* Gute Nutzerführung:
Durch Komponenten wie HeaderComponent, AddItemComponent und direkte Such-/Sortierfunktionen ist die Bedienung intuitiv und effizient.

## 1.4. Zusammenspiel von Frontend und Backend

Sobald ein Nutzer eine Aktion im Frontend ausführt (z.B. ein Thema anlegt, eine Karte bearbeitet oder eine Unterthema löscht), wird ein passender API-Call abgesetzt.
Das Backend verarbeitet die Anfrage, nimmt die Änderungen in der Datenbank vor und gibt das aktualisierte Objekt oder einen Status zurück.
Die Daten werden anschließend direkt im Frontend angezeigt bzw. aktualisiert. Dank Angulars reaktiver Programmierung werden auch parallele Änderungen nahtlos sichtbar.

## 1.5. Herausforderungen und Lösungen

Der Wechsel vom frontend-basierten Ansatz (im ersten Semester) auf die echte Backend-Anbindung (im zweiten Semester) war herausfordernd:

* Anpassung der Datenmodelle:
Die Datenmodelle und Typen mussten grundlegend angepasst werden, weil das Backend andere Datenstrukturen zurückliefert als das vorherige JSON-Server-Mockup.

* Überarbeitung der Services und Komponenten:
Die Services und Komponenten mussten überarbeitet werden, um die neuen Datentypen korrekt zu verarbeiten und darzustellen.

* Robustes Error-Handling und Nachladen von Daten:
Das Error-Handling wurde verbessert, um die UI robust zu halten, und die Nachlade-Logik wurde optimiert, sodass die Nutzer immer die aktuellen Daten sehen.

* Einbindung von wiederverwendbaren Komponenten:
Die Entwicklung von AddItemComponent, EditableCardComponent und SearchSortPipe hat den Code deutlich modularer gemacht und die Wiederverwendbarkeit sowie Konsistenz im gesamten Projekt erhöht.
