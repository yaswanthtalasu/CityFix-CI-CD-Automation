# CityFix CI/CD Automation

Containerized deployment for the [Complaint Management System](https://github.com/subhash-221127/Complaint-Management-System). The application source is organized under `docker/frontend/app` and `docker/backend/app`.

## Architecture

![CityFix architecture](docs/architecture.png)

Nginx serves the static frontend and proxies `/api` and `/uploads` requests to the Express backend. The backend connects to MongoDB. Docker Compose keeps MongoDB data and uploaded evidence in named volumes.

## Run locally

Prerequisites: Docker Engine or Docker Desktop with the Compose plugin.

1. Copy `.env.example` to `.env` and set a unique `JWT_SECRET`. Email and external API settings are optional.
2. From the repository root, run:

   ```sh
   docker compose up --build -d
   ```

   Or use `sh scripts/deploy.sh`.
3. Open [http://localhost:8080](http://localhost:8080).

To follow service logs, run `docker compose logs -f`. Stop the services with `docker compose down`; named database and upload volumes are retained. To delete persistent data as well, run `docker compose down -v`.

## CI/CD

The GitHub Actions workflow builds both images for pull requests to `main`. On pushes to `main`, it also publishes `latest` and commit-SHA tags for both images to GitHub Container Registry (GHCR). The repository's Actions token needs package write permission.

## Configuration

Compose starts a MongoDB 7 container and makes it available to the backend as `mongo`. Set the following values in `.env` as needed:

| Variable | Purpose |
| --- | --- |
| `JWT_SECRET` | Signing secret for authentication tokens; use a long random value |
| `GOOGLE_CLIENT_ID` | Google sign-in client ID |
| `GEMINI_API_KEY` | Optional complaint assistance integration |
| `EMAIL_SERVICE` | Nodemailer service name (defaults to `gmail`) |
| `EMAIL_USER`, `EMAIL_PASS` | Optional SMTP credentials for email features |

The Compose file does not publish MongoDB or the backend directly; the frontend's Nginx proxy provides the browser-facing API route. Uploaded files and database contents persist in Docker-managed volumes.
