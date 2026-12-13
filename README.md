<div align="center">
  <img src="url_shortner/frontend/img/smolurlLogo.png" alt="smolURL logo" width="240" />

  <h3>A lightweight URL shortener with custom aliases, reachability verification, and a clean web UI.</h3>

  <p>
    <a href="https://smolurl-frontend.onrender.com/"><strong>Live Demo</strong></a>
    ·
    <a href="#api-reference">API Reference</a>
    ·
    <a href="#getting-started">Getting Started</a>
  </p>
</div>

---

## Overview

**smolURL** is a full-stack URL shortener built with a **Go** (`net/http`) backend, **PostgreSQL** storage via `pgx`, and a responsive **HTML/CSS/Vanilla JavaScript** frontend.

It supports both auto-generated 6-character short links and user-defined custom aliases, verifying that every submitted destination URL is valid and reachable before storing it.

- **Live Frontend:** https://smolurl-frontend.onrender.com/
- **Backend API:** `https://smolurl-o7fg.onrender.com`

---

## Features

- **Random Short Links:** Generates cryptographically random 6-character alphanumeric (`a-z`, `A-Z`, `0-9`) aliases using `crypto/rand` with database collision checks.
- **Custom Aliases:** Create memorable links up to 100 characters using letters, numbers, hyphens (`-`), and underscores (`_`), with conflict detection (`409 Conflict`) if an alias is already taken.
- **URL Validation & Reachability Check:**
  - Enforces `http://` or `https://` URLs with a valid host on both frontend and backend.
  - Performs an HTTP `HEAD` check (with a `GET` fallback if `405 Method Not Allowed` is returned and a 5-second timeout) to ensure the target URL responds with status `< 400` before saving.
- **Fast Redirects:** `GET /{alias}` looks up the alias in PostgreSQL and redirects with `302 Found`.
- **Responsive Web UI:** Switch between **URL Shortener** and **Create Custom Alias**, jump from a shortened URL straight to picking a custom alias, and copy generated links with one click.
- **Docker Support:** Multi-stage `Dockerfile` (`golang:1.26-alpine` + `alpine:latest`) and `docker-compose.yml` with PostgreSQL 18.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend** | Go 1.26 (`net/http`), `godotenv` |
| **Database** | PostgreSQL 18, `jackc/pgx/v5` (`pgxpool`) |
| **Frontend** | HTML5, CSS3 (`Quicksand` font), Vanilla JavaScript |
| **Containerization** | Docker, Docker Compose |
| **Hosting** | Render |

---

## Project Structure

```text
urlShortner/
└── url_shortner/
    ├── cmd/
    │   └── main.go                  # Entry point, HTTP server (:8080) & CORS middleware
    ├── frontend/
    │   ├── img/
    │   │   └── smolurlLogo.png      # Application logo
    │   ├── index.html               # Web UI markup
    │   ├── script.js                # Client-side validation, API calls & clipboard copy
    │   └── style.css                # Responsive styling
    ├── internal/
    │   ├── config/
    │   │   └── database.go          # .env loading & PostgreSQL connection pool
    │   ├── handler/
    │   │   └── url_handler.go       # HTTP handlers, request validation & responses
    │   ├── model/
    │   │   └── url.go               # URL domain model
    │   ├── repository/
    │   │   └── url_repository.go    # PostgreSQL queries
    │   └── service/
    │       └── url_service.go       # Alias generation & URL reachability checks
    ├── .dockerignore
    ├── .gitignore
    ├── Dockerfile                   # Multi-stage Go build
    ├── docker-compose.yml           # PostgreSQL 18 + Go backend services
    ├── go.mod
    ├── go.sum
    └── init.sql                     # Database schema initialization
```

---

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) & Docker Compose *(recommended)*
- Or **Go 1.26+** and **PostgreSQL** for running without containers

### 1. Clone the Repository

```bash
git clone https://github.com/Nebula-03/urlShortner.git
cd urlShortner/url_shortner
```

### 2. Run with Docker Compose

```bash
docker compose up --build
```

This starts:
- **`smolurl-db`**: PostgreSQL 18 on port `5432` (automatically initialized with `init.sql`, database `url_shortner`)
- **`smolurl-app`**: Go backend API on `http://localhost:8080`

### 3. Run Locally (Without Docker)

1. Create a PostgreSQL database and initialize the `urls` table using [`url_shortner/init.sql`](url_shortner/init.sql):

   ```sql
   CREATE TABLE IF NOT EXISTS urls (
       id BIGSERIAL PRIMARY KEY,
       alias VARCHAR(100) NOT NULL UNIQUE,
       original_url TEXT NOT NULL,
       created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
   );
   ```

2. Create a `.env` file inside `url_shortner/` (or export environment variables directly):

   ```env
   DATABASE_URL=postgres://postgres:postgres@localhost:5432/url_shortner
   BASE_URL=http://localhost:8080
   ```

3. Start the backend server:

   ```bash
   cd url_shortner
   go run ./cmd
   ```

   The API will listen on `http://localhost:8080`.

### 4. Running the Frontend Locally

The frontend in `url_shortner/frontend/` consists of static files (`index.html`, `style.css`, `script.js`) and is not served by the Go binary.

- By default, `API_URL` in `url_shortner/frontend/script.js` points to the deployed backend (`https://smolurl-o7fg.onrender.com`).
- To point the frontend at your local backend, update `API_URL` in `url_shortner/frontend/script.js`:

  ```js
  const API_URL = 'http://localhost:8080';
  ```

- Then serve `url_shortner/frontend/` using any static HTTP server (or open `index.html` with a local dev server such as VS Code Live Server or `npx serve`).

---

## Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `DATABASE_URL` | Yes | — | PostgreSQL connection string used by `pgxpool` |
| `BASE_URL` | No | `http://localhost:8080` | Base URL prepended to `short_url` when generating random aliases |

---

## API Reference

### Create a Short URL or Custom Alias

`POST /shorten`

**Request Body (`application/json`)**

```json
{
  "original_url": "https://example.com",
  "alias": ""
}
```

- `original_url` *(string, required)*: Valid `http` or `https` URL that is reachable (`HEAD` or `GET` status `< 400`).
- `alias` *(string, optional)*: Leave empty (`""`) to generate a 6-character alias, or provide a custom alias (1–100 chars, matching `^[A-Za-z0-9_-]+$`).

**Responses**

- `201 Created` — Auto-generated alias:

  ```json
  {
    "message": "Your shortened URL is ready!",
    "short_url": "http://localhost:8080/aB3xY9"
  }
  ```

- `201 Created` — Custom alias:

  ```json
  {
    "message": "Your custom alias is ready!",
    "custom_alias": "my-link"
  }
  ```

- `400 Bad Request` — Invalid JSON, missing/invalid URL, invalid alias characters/length, or unreachable URL.
- `409 Conflict` — Custom alias is already taken.
- `405 Method Not Allowed` — Request method is not `POST`.

### Redirect to Original URL

`GET /{alias}`

**Responses**

- `302 Found` — Redirects to the stored `original_url`.
- `400 Bad Request` — Missing alias or alias contains `/`.
- `404 Not Found` — Alias does not exist.
- `405 Method Not Allowed` — Request method is not `GET`.
