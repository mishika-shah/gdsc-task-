# Express + SQLite REST API (GDSC Task)

A minimal Node.js backend built with Express and SQLite demonstrating `GET` and `POST` REST endpoints over an in-memory database.

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/get` | Retrieve all key-value records from the `data` table |
| `POST` | `/post` | Insert a `{ key, value }` JSON payload into the `data` table |

## Running Locally

```bash
npm install
node app.js
```

The server listens on `http://localhost:3000`.
