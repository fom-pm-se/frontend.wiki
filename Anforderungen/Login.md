# Login-Seite

Die Loginseite ist die erste Seite, die ein Benutzer sieht, wenn er die Seite aufruft. Sie enthält ein Formular, in das der Benutzer seinen Benutzernamen und sein Passwort eingeben kann. Wenn der Benutzer auf den Login-Button klickt, wird das Formular an den Server gesendet und der Benutzer wird angemeldet.

Die Loginseite enthält auch einen Link zum Registrierungsformular.

# Aufbau des Formulars

Das Formular besteht aus zwei Eingabefeldern und einem Button. Die Eingabefelder sind für den Benutzernamen und das Passwort. Der Button ist für das Absenden des Formulars.
Zudem enthält das Formular einen Link zum Registrierungsformular und eine "Passwort-vergessen"-Funktion.

Die Felder sind folgendermaßen beschriftet:

| Eingabefeld        | Typ                                     | Funktion                                                    | Placeholder            | Regel                                            |
|--------------------|-----------------------------------------|-------------------------------------------------------------|------------------------|--------------------------------------------------|
| Benutzername       | Texteingabefeld                         | Eingabefeld des Benutzers (E-Mail)                          | max.mustermann@test.de | Pflichtfeld, Muss gültige E-Mail sein            |
| Passwort           | Texteingabefeld mit versteckten Zeichen | Eingabefeld des Passworts                                   | n.a.                   | Pflichtfeld, Muss mindestens 8 Zeichen lang sein |
| Einloggen          | Button (Submit)                         | Absenden des Formulars                                      | n.a.                   | Eingabefelder müssen gültig befüllt sein         |
| Passwort vergessen | Button (button)                         | Öffnen eines modalen Dialogs zum zurücksetzen des Kennworts | n.a.                   | n.a.                                             |



# Validierung

Bei Änderungen der Werte in den Feldern wird die Validierung ausgeführt. Die Validierung prüft, ob die Werte gültig sind. Wenn die Werte gültig sind, wird der Button aktiviert. Wenn die Werte ungültig sind, wird der Button deaktiviert.

| Name der Regel (fachlich) | Name der Regel (technisch) | Beschreibung                                                                           | Regex (falls notwendig) |
|---------------------------|----------------------------|----------------------------------------------------------------------------------------|-------------------------|
| Pflichtfeld               | required                   | Ein gültiger Wert muss in dem Formular vorhanden sein                                  | n.a.                    |
| Benutzername              | email                      | Bei dem eingegebenen Wert muss es sich um eine (vom Aufbau her) gültige E-Mail handeln | /.+@.+\..+/             |
| Passwort                  | min                        | Das Passwort muss mindestens 8 Zeichen lang sein                                       | /.{8,}/                 |

# Durchführen des Logins

Wenn der Benutzer auf den Login-Button klickt, wird das Formular an den Server gesendet. Der Server prüft, ob die eingegebenen Werte gültig sind. Wenn die Werte gültig sind, wird der Benutzer angemeldet. Wenn die Werte ungültig sind, wird eine Fehlermeldung ausgegeben.

## Fehlermeldungen

| Fehlermeldung                                                            | Fehlerursache                                                                   | Beschreibung                          |
|--------------------------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------|
| Ein Netzwerkfehler ist aufgetreten. Bitte versuchen Sie es später erneut | Technischer Fehler (Backend ist nicht verfügbar oder falsch konfiguriert)       | Mögliche Ursachen: CORS, Routing, API |
| Benutzername oder Passwort sind falsch                                   | Das Passwort ist Falsch oder der Benutzer ist nicht in der Datenbank hinterlegt | Mögliche Ursachen: Sonstiges          |

## Umsetzung

- Das Formular mit Validierung ist in der Datei `LoginForm.vue` hinterlegt.
- Die Wrapperdatei `Login.vue` beinhaltet das Error-Handling und die API-Konfiguration

