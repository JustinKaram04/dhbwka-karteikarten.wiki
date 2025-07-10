# 1. Login und Registrierung

**MatrNR: 4078886**

Ein zentrales Feature unseres Karteikarten-Projekts ist die Möglichkeit für Nutzer, sich zu registrieren, einzuloggen und ihre persönlichen Daten geschützt zu verwalten. Diese Funktion wurde in Zusammenarbeit entwickelt und zeigt die Verknüpfung von Frontend- und Backend-Entwicklung.

## 1.1. Ausgangslage und erste Iteration

Im ersten Semester wurde zunächst eine Mock-Authentifizierung direkt im Frontend mit einem lokalen JSON-Server von der Matr.NR.:8742615 umgesetzt. Diese Lösung ermöglichte einen schnellen Start und einfache Tests, war aber für eine reale Nutzung weder sicher noch skalierbar. Es gab keine echte Nutzerverwaltung, keine Passworthashes und keine geschützten Sessions.

## 1.2. Ziel: Sichere, skalierbare Authentifizierung

Mit Beginn der Backend-Implementierung im zweiten Semester habe ich die Authentifizierung von Grund auf neu konzipiert – mit Fokus auf Sicherheit, Skalierbarkeit und modernen Best Practices. Die wichtigsten Ziele dabei waren:

* Echte Nutzerverwaltung mit Persistenz in einer echten MySQL-Datenbank (via TypeORM)

* Sicheres Passwort-Handling: Passwörter werden niemals im Klartext gespeichert, sondern ausschließlich mit einer modernen Hash-Funktion wie Argon2 verschlüsselt.

* Session-Management ohne klassische Cookies, sondern über stateless JWT-Token (JSON Web Token) für mehr Sicherheit und bessere Skalierbarkeit, z.B. auch für spätere mobile Clients.

* Zentrale Validierung aller Eingaben mit Libraries wie Zod, um Angriffsvektoren wie SQL-Injection oder schwache Passwörter zu verhindern.

* Trennung von Logik, Datenhaltung und Präsentation, um die Architektur wartbar und übersichtlich zu halten.

## 1.3. Technische Umsetzung und Ablauf
## 1.3.1. Frontend (Angular):

Die Matr.NR.:8742615 entwickelte die Benutzeroberfläche, UX und Komponenten für Login und Registrierung (bis Commit 94e5fa9), wobei Wert auf eine intuitive Benutzerführung und Responsive Design gelegt wurde.
Nach Abschluss des Backends habe ich die Authentifizierungslogik im Frontend integriert:
* AuthService: Ein Service, der Anmeldedaten und Registrierungsdaten an die REST-API sendet und das erhaltene JWT-Token sicher im LocalStorage speichert.

* HTTP-Interceptor: Dieser fügt das JWT-Token automatisch bei allen geschützten Requests als „Bearer Token“ in den HTTP-Header ein, sodass der User im eingeloggten Zustand bleibt und keine sensiblen Daten ungeschützt übertragen werden.

* AuthGuard: Über einen Route Guard werden nicht-eingeloggte Nutzer konsequent von geschützten Routen ferngehalten.

* Zentrale Logout-Logik, die beim Ausloggen alle Authentifizierungsdaten sicher entfernt und den User auf die Login-Seite zurückführt.

### 1.1.2. Backend (Node.js/Express, TypeORM, Argon2):

* Register-Endpoint: Nimmt neue Nutzerdaten entgegen, prüft sie serverseitig mit Zod (u.a. Mindestlänge, gültiges Email-Format), hasht das Passwort mit Argon2 und legt den neuen Nutzer sicher in der Datenbank ab.

* Login-Endpoint: Prüft die Kombination aus Username/Email und Passwort, verifiziert den Passwort-Hash und gibt im Erfolgsfall ein frisch signiertes JWT-Token aus.

* JWT-Token-Strategie:
Der JWT-Token wird bei jeder Authentifizierung neu erzeugt, enthält alle für die Session notwendigen Claims (z.B. User-ID, ggf. Gültigkeitsdauer) und ist mit einem geheimen Key signiert.
Die Verwendung von JWT-Token war mir wichtig, da dies eine stateless und dadurch sehr skalierbare Lösung ist. Im Gegensatz zu klassischen Session-Cookies muss der Server keinen Zustand speichern; alles Wichtige steckt im Token.
Das schützt vor Cross-Site Request Forgery (CSRF), ist mit modernen Frontends (z.B. Mobile Apps) einfach kompatibel und ermöglicht bei Bedarf eine einfache Erweiterung (z.B. mit Rollen).

* Middleware für den Zugriffsschutz:
Bei jedem API-Aufruf prüft eine Middleware automatisch die Gültigkeit des JWT-Tokens, bevor Daten ausgeliefert werden. So ist sichergestellt, dass wirklich nur authentifizierte Nutzer Zugriff auf ihre persönlichen Daten oder Karteikarten bekommen.

* Sichere Fehlerbehandlung:
Alle Fehler werden klar behandelt und niemals werden sensible Informationen (wie Passworthashes, interne Stacktraces o.Ä.) an den Client übermittelt.
Alle Anmelde- und Registrierungsversuche werden geloggt, um z.B. Brute-Force-Angriffe erkennen zu können.

## ### 1.2. Wichtige Überlegungen beim Backend-Aufbau

Beim Aufbau des Backends war mir wichtig, Sicherheit, Skalierbarkeit und Verständlichkeit zu kombinieren:
* Die Entscheidung für Argon2 als Passwort-Hashing-Algorithmus fiel, weil es aktuell als einer der sichersten Algorithmen gilt (im Vergleich zu älteren wie bcrypt).

* Die Token-basierte Authentifizierung mit JWT sorgt für ein einfaches, aber dennoch sicheres Management der Sessions – gerade im Kontext moderner Web-Architekturen und Microservices.

* Durch klare Trennung von Routen, Controllern, Services und Validierung bleibt die Codebasis übersichtlich und ist gut erweiterbar.

Die gesamte Infrastruktur wurde von Beginn an so geplant, dass sie per Docker einfach und konsistent auf verschiedenen Systemen (Entwicklung, Test, Produktion) ausgerollt werden kann – auch das spielt bei der Sicherheit eine Rolle, da stets eine identische Umgebung sichergestellt ist.

Für die Zukunft ist die API so ausgelegt, dass sie problemlos um weitere Sicherheitsfeatures (z.B. 2-Faktor-Authentifizierung, Passwort-Reset, Rollen) ergänzt werden kann.
