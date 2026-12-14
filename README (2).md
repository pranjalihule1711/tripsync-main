# TripSync

A REST API for planning group trips: itineraries, shared expenses, settlements, documents, invitations and notifications. This is a backend only; there is no web or mobile front end in this repository.

## Tech stack

- Java 25, Spring Boot 4.1.1, Maven
- MySQL 8.4 with Flyway migrations
- Redis 7 for caching
- Spring Security with JWT
- Swagger UI (springdoc)
- Docker Compose

## Getting started

### Prerequisites

[Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine with Compose).

### 1. Create a `.env` file

Place it next to `docker-compose.yml`:

```env
DB_PASSWORD=choose_a_password
JWT_SECRET=base64_key_of_at_least_32_bytes
RESEND_API_KEY=your_resend_key_or_dummy_value

# Optional: create an admin account on startup
ADMIN_BOOTSTRAP_ENABLED=true
ADMIN_BOOTSTRAP_EMAIL=admin@example.com
ADMIN_BOOTSTRAP_PASSWORD=choose_a_strong_password
```

Generate a JWT secret with `openssl rand -base64 48`, or in Windows PowerShell:

```powershell
$b = New-Object byte[] 48; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
```

Never commit `.env`.

### 2. Start the app

```bash
docker compose up --build
```

- Swagger UI: http://localhost:8080/swagger-ui.html
- Health check: http://localhost:8080/actuator/health

Stop with `docker compose down`. Adding `-v` also deletes the database and Redis data.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `DB_PASSWORD` | required | MySQL root password |
| `JWT_SECRET` | required | Base64 signing key |
| `RESEND_API_KEY` | required | Sends invitation emails |
| `RESEND_FROM_EMAIL` | `onboarding@resend.dev` | Sender address |
| `APP_BASE_URL` | `http://localhost:3000` | Base URL for invitation links |
| `DOCUMENT_STORAGE_DIR` | `uploads/documents` | Where uploaded files are saved |
| `DOCUMENT_MAX_SIZE_BYTES` | `10485760` | Upload size limit (requests are also capped at 10 MB) |
| `ADMIN_BOOTSTRAP_ENABLED` | `false` | Create an admin on startup |
| `ADMIN_BOOTSTRAP_EMAIL` | empty | Admin email |
| `ADMIN_BOOTSTRAP_PASSWORD` | empty | Admin password |
| `ADMIN_BOOTSTRAP_FULL_NAME` | `TripSync Admin` | Admin name |

## Authentication

1. `POST /auth/register` with `fullName`, `email` and `password` (8 to 72 characters).
2. `POST /auth/login` to get a token, valid for 1 hour.
3. Send `Authorization: Bearer <token>` with other requests, or click **Authorize** in Swagger UI.

## API overview

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `PATCH /auth/change-password` |
| Trips | `/api/trips`, `/api/trips/{tripId}` |
| Members | `/api/trips/{tripId}/members` |
| Invitations | `/api/trips/{tripId}/invitations`, plus `/accept` and `/reject` |
| Itineraries | `/api/trips/{tripId}/itineraries`, plus `/{itineraryId}/activities` |
| Expenses | `POST /api/trips/{tripId}/expenses`, `GET /api/trips/{tripId}/balances` |
| Settlements | `POST /api/trips/{tripId}/settlements/settlements` |
| Documents | `/api/trips/{tripId}/documents` |
| Notifications | `/api/notifications` |
| Admin | `/api/admin/users` |

See Swagger UI for request and response details.

## Known limitations

- The default Compose setup does not mount a volume for uploaded documents, so they are lost if the app container is recreated.
- Invitation links point to a front end that is not included. To accept one, copy the token from the link and call the accept endpoint.
