# Registrierungsseite

Die Registrierungsseite ist über die Loginseite erreichbar und ermöglicht das anlegen eines neuen Benutzers mit Standardrechten.

# Aufbau des Formulars

Das Formular besteht aus 5 Eingabefeldern: Vorname, Nachname, E-Mail, Passwort und Passwort wiederholen. Zudem gibt es einen Button zum Absenden des Formulars (Registrieren).

Bei einer Eingabe in das Feld "E-Mail" wird geprüft, ob der Benutzer bereits in der Datenbank vorhanden ist.

Die Felder sind folgendermaßen beschriftet:

| Eingabefeld          | Typ                                     | Funktion                                   | Placeholder                   | Regel                                                                                                              |
|----------------------|-----------------------------------------|--------------------------------------------|-------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Vorname              | Texteingabefeld                         | Vorname des Benutzers                      | Max                           | Pflichtfeld                                                                                                        |
| Nachname             | Texteingabefeld                         | Nachname des Benutzers                     | Mustermann                    | Pflichtfeld                                                                                                        |
| E-Mail               | Texteingabefeld                         | E-Mail des Benutzers (Benutzername)        | max.mustermann@unternehmen.de | Pflichtfeld, E-Mail                                                                                                |
| Passwort             | Texteingabefeld mit versteckten Zeichen | Passwort festlegen                         | n.a.                          | - Pflichtfeld<br/> - Mindestens ein Großbuchstabe<br/> - mindestens ein Kleinbuchstabe<br/> - Mindestens eine Zahl |
| Passwort wiederholen | Texteingabefeld mit versteckten Zeichen | Passwort bestätigen (Tippfehler vermeiden) | n.a.                          | - Pflichtfeld<br/> - Muss mit `Passwort` übereinstimmen.                                                           |
| Registrieren         | Button (Submit)                         | Absenden des Formulars                     | n.a.                          | Alle felder müssen gültig befüllt werden, sonst ist der button deaktiviert                                         |

# Validierung

| Name der Regel (fachlich) | Name der Regel (technisch) | Beschreibung                                                                           | Regex (falls notwendig) |
|---------------------------|----------------------------|----------------------------------------------------------------------------------------|-------------------------|
| Pflichtfeld               | required                   | Ein gültiger Wert muss in dem Formular vorhanden sein                                  | n.a.                    |
| Benutzername              | email                      | Bei dem eingegebenen Wert muss es sich um eine (vom Aufbau her) gültige E-Mail handeln | /.+@.+\..+/             |
| Passwort                  | min                        | Das Passwort muss mindestens 8 Zeichen lang sein                                       | /.{8,}/                 |
| Passwort                  | requiresMixedCase          | Das Passwort muss mindestens einen Kleinbuchstaben und einen Großbuchstaben enthalten  | (?=.*[a-z])(?=.*[A-Z])  |
| Passwort                  | requiresNumber             | Das Passwort muss mindestens eine Zahl enthalten                                       | (?=.*\d)                |
| Passwort wiederholen      | requiresPasswordMatch      | Der eingegebene Wert muss mit der Eingabe in `Passwort` übereinstimmen                 | n.a.                    |

# Durchführen der Registrierung

Wenn alle Felder gültig befüllt sind wird der Eingabe button aktiviert und bei einem Klicken auf den Button oder drücken der "Enter"-Taste das Formular an den Server gesendet. Der Server prüft die Eingaben und führt die Registrierung durch. Dabei wird der Benutzer in die Datenbank eingetragen und ein neuer Benutzer mit den eingegebenen Daten angelegt.
Für das Feld "E-Mail" wird zudem die `toLower()`-Funktion aufgerufen, um die Eingabe zu normalisieren.
Sollte ein Wert nicht gültig sein wird der Benutzer auf die Registrierungsseite zurückgeleitet und die Felder werden mit den eingegebenen Werten befüllt. Die Felder die nicht gültig sind werden rot umrandet und die Fehlermeldung wird unter dem Feld angezeigt.

## Fehlermeldungen
| Fehlermeldung                                                            | Fehlerursache                                                                          | Beschreibung                          |
|--------------------------------------------------------------------------|----------------------------------------------------------------------------------------|---------------------------------------|
| Ein Netzwerkfehler ist aufgetreten. Bitte versuchen Sie es später erneut | Technischer Fehler (Backend ist nicht verfügbar oder falsch konfiguriert)              | Mögliche Ursachen: CORS, Routing, API |
| Ein Fehler ist aufgetreten. Bitte versuchen Sie es später erneut         | Sonstige Serverseitige Fehler                                                          | Mögliche Ursachen: Sonstiges          |
| Der angegebene Benutzer existiert bereits                                | Der Benutzer ist bereits in der Datenbank vorhanden und kann nicht registriert werden. | Andere E-Mail verwenden.              |

# Umsetzung

- Das Formular mit Validierung ist in der Datei `RegisterForm.vue` hinterlegt.
- Die Wrapperdatei `Login.vue` beinhaltet das Error-Handling und die API-Konfiguration
