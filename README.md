# DietiEstates25 — Backend

REST backend of the **DietiEstates25** real estate platform, written in Kotlin with Spring Boot 3. It manages users, agencies, properties, offers and negotiations, and serves the project's Android app.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot%203-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20Cloud%20Messaging-FFCA28?logo=firebase&logoColor=black)

> University project developed by a team at the University of Naples Federico II.
> Android app: [UninaEstatesApplication](https://github.com/LucaPagan/UninaEstatesApplication)

---

## Overview

The platform connects people who sell or rent a property, the agencies and people looking for a home. The backend has three kinds of users, each with its own role in Spring Security:

| Role | What they can do |
|---|---|
| **Administrator** | Creates agencies, agents and other administrators |
| **Agent / Manager** | Accepts or rejects assignments on properties, handles offers and negotiations, creates sub-agents, checks a dashboard with statistics |
| **User** | Publishes properties, searches with filters or on a map, saves favourites, makes offers and counter-offers, receives push notifications |

## Architecture

```mermaid
flowchart LR
    App["Android app<br/>Kotlin · Jetpack Compose"] -->|REST / JSON| API["Backend<br/>Kotlin · Spring Boot 3"]
    API --> DB[("PostgreSQL")]
    API --> R[("Redis<br/>geospatial index")]
    API -->|geocoding and nearby places| G["Geoapify API"]
    API -->|push notifications| F["Firebase Cloud Messaging"]
    F -.-> App
```

The code is organised in layers: **controller** (REST endpoints) → **service** (business logic) → **repository** (Spring Data JPA) → **entity** (JPA mapping of the tables).

## Main technical choices

- **Advanced search with JPA Specification.** The filters (sale or rent, price, square metres, condition of the property, number of rooms and bathrooms, free text) are combined dynamically into a single query. Rooms and bathrooms are counted with subqueries on the property's rooms.
- **Map search with Redis GEO.** The coordinates of the properties are stored in a Redis geospatial index, so a "within N km of here" search does not weigh on the database. Redis also handles the autocompletion of city names.
- **Geocoding with Geoapify.** Addresses are converted into coordinates when a property is published, and for each property the backend checks whether there are parks, schools and public transport nearby.
- **Push notifications with Firebase Cloud Messaging.** Each user chooses which notifications to receive (updates on negotiations, publication of their own properties, new properties in the areas they follow).
- **Security.** Spring Security with role-based authorisation, and passwords stored with BCrypt hashing.
- **Centralised error handling** with `@ControllerAdvice`, for consistent error responses.
- **Code quality** analysed with SonarQube.

## Data model

```mermaid
erDiagram
    ADMINISTRATOR ||--o{ AGENCY : manages
    AGENCY ||--o{ AGENT : employs
    AGENCY |o--o{ PROPERTY : publishes
    AGENT |o--o{ PROPERTY : follows
    REGISTERED_USER ||--o{ PROPERTY : owns
    REGISTERED_USER }o--o{ PROPERTY : favourites
    PROPERTY ||--o{ ROOM : contains
    PROPERTY ||--o{ IMAGE : has
    REGISTERED_USER ||--o{ OFFER : makes
    PROPERTY ||--o{ OFFER : receives
    OFFER ||--o{ REPLY : negotiation
    REGISTERED_USER ||--o{ NOTIFICATION : receives
    REGISTERED_USER ||--o{ LAST_SEARCH : saves
```

In the code the entities keep their Italian names (for example `ImmobileEntity` for a property, `AmbienteEntity` for a room).

## Main API

| Area | Endpoints |
|---|---|
| Authentication | `POST /auth/register` · `POST /auth/login` · `POST /api/admin/login` |
| Properties | `GET /api/immobili` (search with filters) · `GET /api/immobili/{id}` · `POST /api/immobili` (multipart, with images) · `PUT /api/immobili/{id}` · `DELETE /api/immobili/{id}` · `GET /api/immobili/cities` |
| Images | `GET /api/immagini/{id}/raw` · `POST /api/immobili/{id}/immagini` · `DELETE /api/immobili/immagini/{imageId}` |
| Offers and negotiations | `POST /api/offerte` · `GET /api/trattative/utente/{userId}` · `GET /api/trattative/{offertaId}/storia` · `POST /api/trattative/utente/rispondi` · `POST /api/risposte` |
| Agents | `GET /api/agenti/richieste` · `POST /api/agenti/richieste/{id}/accetta` · `POST /api/agenti/richieste/{id}/rifiuta` · `POST /api/agenti/create-sub-agent` · `GET /api/manager/dashboard/{agenteId}` |
| Administration | `POST /api/admin/create-agency` · `POST /api/admin/create-agent` · `POST /api/admin/create-admin` · `POST /api/admin/change-my-password` |
| Notifications and searches | `POST /api/notifications/token` · `PUT /api/notifications/preferences` · `GET /api/notifiche/utente/{userId}` · `GET /api/ricerche` · `DELETE /api/ricerche` |

Every endpoint except login, sign-up and images needs the header `Authorization: Bearer <token>`.

## Running it locally

**Requirements:** JDK 17, Docker (for PostgreSQL and Redis), a free [Geoapify](https://www.geoapify.com/) API key. Optional: a Firebase service account for push notifications.

1. Start the database and Redis:

   ```bash
   docker run -d --name dieti-postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:16
   docker run -d --name dieti-redis -p 6379:6379 redis:7
   ```

2. Set the environment variables (no credentials are stored in the repository):

   ```bash
   export DB_URL=jdbc:postgresql://localhost:5432/postgres
   export DB_USERNAME=postgres
   export DB_PASSWORD=postgres
   export GEOAPIFY_API_KEY=your-key
   export ADMIN_DEFAULT_PASSWORD=choose-a-password
   export DDL_AUTO=update   # creates the tables on the first local run
   ```

3. Start the backend:

   ```bash
   cd backend
   ./gradlew bootRun
   ```

The server starts on `http://localhost:8080`. On the first run it creates an administrator with email `admin` and the password chosen in `ADMIN_DEFAULT_PASSWORD`.

For push notifications, download the service account file from the Firebase console and save it as `backend/src/main/resources/firebase-service-account.json` (it is already excluded from Git). Without this file the backend works normally, but push notifications are turned off.

## Project structure

```
backend/src/main/kotlin/com/dieti/backend/
├── controller/    REST endpoints
├── service/       business logic, Redis GEO, Geoapify, Firebase
├── repository/    Spring Data JPA interfaces
├── entity/        JPA entities
├── SecurityConfig.kt, SimpleAuthFilter.kt
├── RedisConfig.kt, FirebaseConfig.kt
├── ImmobileSpecification.kt   dynamic search filters
└── GlobalExceptionHandler.kt
```

## Known limits and next steps

- **Simplified authentication.** The token the client sends is the user's id. The next step is to replace it with signed JWTs that expire, plugged into the Spring Security filter that is already in place.
- **Automated tests.** The test dependencies (JUnit and MockK) are already configured, but the tests are not yet enabled in the build.
- **Cache.** The Redis cache manager is configured but not yet applied to the endpoints. The next step is to use it with `@Cacheable` on the most frequent reads.
- **Images.** They are stored in the database as binary data. In production they should move to dedicated storage.
- **Containers.** A `docker-compose.yml` would start the backend, the database and Redis with a single command.

## Team

Developed by **Danilo Scala** ([@Danilo-Scala](https://github.com/Danilo-Scala)) and **Luca Pagano** ([@LucaPagan](https://github.com/LucaPagan)).
