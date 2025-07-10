# 1. Entwicklung der Flashcard-Preview (Frontend)

**Martikel-Nr: 6418650**

Ich war verantwortlich für die vollständige Implementierung des Frontend-Bereichs, der die Karteikarten-Vorschau ermöglicht. Dabei habe ich eine komponentenbasierte Architektur in Angular genutzt, um folgende Funktionalitäten umzusetzen:

* Dynamisches Laden der Karteikarten: Die Flashcards werden über REST-API vom Backend geladen und im Interface angezeigt.

* Modus-Auswahl: Nutzer können zwischen einem Endlos-Modus („infinite“) und einem begrenzten Modus („limited“) wählen. Im begrenzten Modus werden nur Karten angezeigt, die noch nicht vollständig gelernt wurden.

* Interaktive Karteikarten: Karten können durch Klick umgedreht werden, um Vorder- und Rückseite anzuzeigen. Die Animation basiert auf CSS 3DTransformationen.

* Navigation: Die Nutzer können zwischen den Karten vor- und zurückspringen, unterstützt durch visuelle Pfeile.

* Lernfortschritt: Die Fortschrittsanzeige zeigt, wie oft eine Karte schon richtig beantwortet wurde, und wird sowohl in der UI als auch im Backend synchron gehalten.

* Endscreen mit Auswertung: Nach Abschluss des Lernens im begrenzten Modus erscheint ein Endscreen mit einer Diagramm-Auswertung, die den Anteil richtiger und falscher Antworten visualisiert. Die Darstellung erfolgt mit Chart.js.
