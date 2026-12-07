# Train Routes Management: REST API

**A REST API for managing a railway network: stations, stops, routes, trains, voyages and schedules. It also includes a transfer finder that works out where passengers can change between routes.**

Built with **Node.js, Express 5, TypeScript, Prisma ORM and PostgreSQL + PostGIS**. This is the back end of a 3rd-year university course project. The front end is in [fe__course-work-y3__train-routes-management](https://github.com/FenrisuIven/fe__course-work-y3__train-routes-management).

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000?logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_PostGIS-4169E1?logo=postgresql&logoColor=white)

---

## Highlights

- **Layered architecture:** routers, then handlers, then repositories, then Prisma. An abstract `Repository` base class sets one CRUD contract for all six domain repositories.
- **Relational data model with geospatial data:**
  - 7 related entities (one-to-one, one-to-many and many-to-many)
  - train-stop coordinates stored as a PostGIS `geography` column with a **GiST spatial index**
- **Transfer-finding algorithm:** `GET /routes/transfers` finds every route through the start stop and every route through the end stop, and returns the stops they share where a passenger can change trains.
- **Generic, reusable request handling:**
  - one wrapper that reads pagination (`skip` / `take`), relation includes (`include=station`) and search parameters for every endpoint
  - shared utilities for checking required fields and building standard response messages
- **Search on any table:** a single `/find` endpoint supports exact, "starts with" and "ends with" matches on any column.
- **Auto-generated ER diagram:** `prisma-erd-generator` with Mermaid CLI draws the database schema from the Prisma schema.

## Data Model

```mermaid
erDiagram
    Station ||--o| TrainStop : "has"
    TrainStop }o--o{ Route : "belongs to"
    Route ||--o{ Voyage : "runs as"
    Voyage ||--o{ Train : "assigned"
    Train ||--|| Tracker : "has GPS tracker"
    Schedule }o--|| Voyage : ""
    Schedule }o--|| Train : ""
    Schedule }o--|| TrainStop : ""
```

## API Overview

| Resource | Endpoints |
|---|---|
| `/train` | list (with includes and pagination), search, create |
| `/station` | list, search, create |
| `/trainStop` | list (e.g. `?include=station`), search |
| `/routes` | list, search, create, `GET /routes/free`, **`GET /routes/transfers`** |
| `/voyage` | list, create |
| `/schedule` | list, search, create |

All responses use one shape: `{ error, status, data: { rows, count } }`.

## Tech Stack

| Category | Technologies |
|---|---|
| Runtime / Framework | Node.js, Express 5, TypeScript (run with tsx) |
| Database | PostgreSQL, PostGIS, Prisma ORM (with relation joins) |
| Tooling | prisma-erd-generator, Mermaid CLI, CORS |

## Getting Started

```bash
npm install
# set DATABASE_URL in .env (PostgreSQL with the PostGIS extension enabled)
npx prisma db push       # create the tables from the Prisma schema
npm run generate     # generate the Prisma client
npm run dev          # http://localhost:3000
```

## Author

**[Alona Mostova](https://github.com/FenrisuIven)**, Full-Stack Web Developer

[linkedin.com/in/alona-mostova](https://www.linkedin.com/in/alona-mostova)
