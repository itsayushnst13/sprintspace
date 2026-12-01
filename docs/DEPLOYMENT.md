# Deployment Guide

SprintSpace ships with separate production Dockerfiles for the API and frontend. The Compose `app` profile is intended for local full-stack smoke testing, not as a managed production deployment.

## Local full-stack container run

From the repository root:

```bash
docker compose --profile app up --build
```

Open the frontend at http://localhost:8080. The API liveness endpoint is available at http://localhost:5001/health and dependency readiness at http://localhost:5001/ready. Compose binds published ports to host loopback for local development.

To stop:

```bash
docker compose --profile app down
```

To remove local database volumes as well (destructive):

```bash
docker compose --profile app down -v
```

The Compose profile uses development-only fallback secrets for convenience. Never reuse those values outside a local machine.

## Production checklist

Before deploying to a public environment:

1. Set `NODE_ENV=production` and `COOKIE_SECURE=true`.
2. Provide unique, high-entropy `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET` values through the deployment secret manager.
3. Set `CLIENT_URL` to the exact HTTPS frontend origin.
4. Use managed MongoDB and Redis with TLS, authentication, backups, and network restrictions.
5. Configure HTTPS termination and secure proxy headers. Set `TRUST_PROXY=true` only when the API is behind a known, trusted reverse proxy; never enable it when clients can reach the API directly.
6. Restrict database/network access to the API service.
7. Configure log collection, uptime monitoring, alerting, and backup restore drills.
8. Run CI and tenant-isolation/security tests before promoting a release.
9. Set explicit resource limits and health checks in the hosting platform.
10. Review cookie, CORS, CSRF, rate-limit, and account recovery behavior for the deployment topology.

## Container images

- `backend/Dockerfile`: checks native JavaScript source files and runs the API directly with Node.js as the non-root `node` user.
- `frontend/Dockerfile`: builds the Vite application and serves the static SPA through Nginx.
- `frontend/nginx.conf`: forwards `/api` and `/socket.io` traffic to the backend.

The frontend build arguments `VITE_API_URL` and `VITE_SOCKET_URL` are public client configuration, not secrets.


## Deploy to Render

The repository root includes a `render.yaml` Blueprint for three resources in the Singapore region:

- `sprintspace-api`: Docker web service with the `/ready` health check.
- `sprintspace-web`: Vite static site.
- `sprintspace-cache`: private Render Key Value (Redis-compatible) instance.

The Blueprint generates separate JWT secrets and wires the private cache URL into the API. MongoDB is hosted separately on MongoDB Atlas.

### 1. Create a MongoDB Atlas database

1. Create an Atlas project and an M0 cluster in a region reasonably close to Singapore.
2. Create a dedicated database user with a strong password. Do not use your Atlas account password.
3. In Network Access, add an IP access entry that permits connections from your Render service. For a temporary portfolio/demo deployment on a free Render web service, Render may not provide a stable outbound IP allowlist; if you use `0.0.0.0/0`, understand that it permits connection attempts from any IP. Mitigate this with a unique strong database password, a least-privilege database user, and no exposed credentials. Prefer a restricted IP allowlist when your hosting plan provides stable outbound IPs.
4. Copy the Atlas driver connection string and replace the username, password, and database name. URL-encode special characters in the username/password.
5. The value should look like `mongodb+srv://<db-user>:<encoded-password>@<cluster-host>/sprintspace?retryWrites=true&w=majority`. Keep it private.

### 2. Create the Render Blueprint

1. Open the Render Dashboard and choose **New > Blueprint**.
2. Connect the GitHub repository `itsayushnst13/sprintspace` and select branch `main`.
3. Set the Blueprint file path to `render.yaml` and review the proposed resources before applying.
4. Provide the Atlas URI when Render prompts for `MONGODB_URI`. Render generates the JWT secrets and supplies the private Redis URL from the Key Value resource.
5. Apply the Blueprint. The API and frontend deploy independently; the API readiness check waits for MongoDB and Redis.

### 3. Connect the frontend and API origins

After the first services are created, copy their actual Render URLs. Do not assume the URL from the service name.

Set these environment variables:

**API service**
- `CLIENT_URL`: the exact frontend origin, e.g. `https://<your-frontend>.onrender.com` (no trailing slash).
- Confirm `NODE_ENV=production`, `COOKIE_SECURE=true`, and `TRUST_PROXY=true`.

**Static site**
- `VITE_API_URL`: `https://<your-api>.onrender.com/api/v1`.
- `VITE_SOCKET_URL`: `https://<your-api>.onrender.com`.

Save the frontend variables with a new build/deploy because Vite embeds `VITE_*` values at build time. Redeploy the API after setting `CLIENT_URL`. Use HTTPS URLs.

### 4. Verify the deployment

1. Open `https://<your-api>.onrender.com/health` and expect a healthy API response.
2. Open `https://<your-api>.onrender.com/ready` and confirm both MongoDB and Redis report `ok`.
3. Open the frontend and test registration, login, refresh after page reload, logout, workspace creation/switching, project/task CRUD, task assignment, comments, notifications, and live updates in a second browser session.
4. Confirm the browser Network panel shows credentialed API requests and a working Socket.IO connection. Check Render logs for CORS, cookie, database, and cache errors.
5. Run the GitHub Actions workflow and fix any failing checks before treating the deployment as complete.

### Notes

- The free Render web service may spin down when idle, so the first request can be slow. Free Key Value instances are ephemeral; SprintSpace uses Redis for cache/rate-limit support, not as the source of truth.
- The MongoDB Atlas database is the persistent source of truth. Keep backups enabled where available.
- Never commit `.env` files, Atlas URIs, JWT secrets, or Redis credentials. If a credential is exposed, rotate it immediately.
- A successful deployment is not a substitute for a security audit. Review CSRF/cookie behavior, tenant isolation, rate limits, backups, and monitoring before real users rely on it.
