# Aufsetzen der Anwendung im Integrationsmodus

Im Folgenden wird beschrieben wie die Anwendung in einem lokalen Setup ausgeführt werden kann.

## Voraussetzungen

- [Node.js](https://nodejs.org/en/) (Version > 12.16.1)
- [NPM](https://www.npmjs.com/) (Version > 6.13.4)
- [Docker](https://www.docker.com/) (Version > 19.03.8)
- [Docker Compose](https://docs.docker.com/compose/) (Version > 1.25.4)
- [Git](https://git-scm.com/) (Version > 2.24.1)

## Installation

### Backend

1. Repository klonen
2. In das Verzeichnis `backend` wechseln
3. `mvn clean install` ausführen
4. Postgres-Container starten: `docker run --name postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres`
5. Spring Anwendung im Profil `integration` starten: `java -jar -Dspring.profiles.active=integration target/backend-0.0.1-SNAPSHOT.jar`

### Frontend

1. Repository klonen
2. In das Verzeichnis `frontend` wechseln
3. `npm install` ausführen
4. `npm run dev` ausführen
5. Frontend ist unter `http://localhost:3000` erreichbar