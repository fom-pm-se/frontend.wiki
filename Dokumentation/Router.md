Routenstruktur der Anwendung

> Diese Dokumentation bietet einen Überblick über die Routenstruktur der Vue.js-Anwendung und erklärt die Zwecke und Funktionen der verschiedenen Routen und ihrer zugehörigen Komponenten.

## Hauptstruktur

Die Anwendung besteht aus zwei Hauptlayouts: dem Standardlayout und dem Login-Layout. Das Standardlayout wird für die meisten Seiten verwendet und beinhaltet untergeordnete Routen für verschiedene Ansichten:

### Home
- Settings
- Profile
- Administrator
- Darüber hinaus gibt es zwei separate Routen, die nicht im Standardlayout enthalten sind: Login und NotFound.

## Routenbeschreibung

### Home
- Pfad: /
- Name: Home
- Komponente: Home.vue
Die Home-Route ist die Startseite der Anwendung und zeigt dem Benutzer allgemeine Informationen und Funktionen an.

### Settings
- Pfad: /settings
- Name: Settings
- Komponente: Settings.vue
- Die Settings-Route ermöglicht dem Benutzer, die persönlichen Einstellungen der Anwendung zu verwalten und anzupassen.

### Profile
- Pfad: /profiles
- Name: Profile
- Komponente: Profile.vue
- Die Profile-Route zeigt dem Benutzer das eigene Profil und bietet Optionen zur Bearbeitung von Profildaten.

## Administrator
- Pfad: /administrator
- Name: Administrator
- Komponente: Administrator.vue
- Meta: { adminAccess: true }
Die Administrator-Route ist nur für Benutzer mit Administratorrechten zugänglich und enthält zwei untergeordnete Routen:

- Users
- Settings

### Users
- Pfad: /administrator/users
- Name: Users
- Komponente: Users.vue
Die Users-Route ermöglicht dem Administrator, alle Benutzer der Anwendung zu verwalten, z. B. Hinzufügen, Bearbeiten oder Löschen von Benutzern.

### Settings

- Pfad: /administrator/settings
- Name: Settings
- Komponente: ApplicationSettings.vue
- Die Settings-Route innerhalb des Administratorbereichs erlaubt dem Administrator, die Anwendungseinstellungen zu verwalten und zu konfigurieren.

## Login
- Pfad: /login
- Name: Login
- Komponente: Login.vue
- Meta: { anonymousAccess: true }
Die Login-Route bietet eine Anmeldeseite für Benutzer, um sich in der Anwendung anzumelden. Diese Route ist für anonyme Benutzer zugänglich.

## NotFound
- Pfad: /:pathMatch(.*)*
- Name: NotFound
- Komponente: NotFound.vue
- Meta: { anonymousAccess: true }
- Die NotFound-Route ist eine Fallback-Route, die angezeigt wird, wenn der Benutzer eine nicht vorhandene URL besucht. Diese Route ist ebenfalls für anonyme Benutzer zugänglich.