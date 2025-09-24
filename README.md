# Product Data Explorer

A full-stack platform for exploring product data, built with Next.js (frontend) and NestJS (backend).

## Tech Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** NestJS, TypeScript, TypeORM, PostgreSQL
- **Scraping:** Crawlee + Playwright
- **Database:** PostgreSQL
- **Monorepo:** npm workspaces
- **DevOps:** Docker, Docker Compose

## Getting Started

### Prerequisites

- Node.js 20+
- npm 9+
- PostgreSQL (local or Docker)
- Docker & Docker Compose (optional, for containerized setup)

### Local Development

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Configure environment variables:**

   - Create a `.env` file in `backend/`:
     ```
     DATABASE_URL=postgres://lawtech:lawtech@localhost:5432/lawtech
     ```
   - Adjust as needed for your local DB setup.

3. **Start PostgreSQL:**

   - Locally, or with Docker:
     ```bash
     docker-compose up db
     ```

4. **Run both apps:**
   ```bash
   npm run dev
   ```
   - Frontend: [http://localhost:3000](http://localhost:3000)
   - Backend: [http://localhost:4000](http://localhost:4000)

### Docker Compose

To run everything in containers:

```bash
docker-compose up --build
```

### Project Structure

- `frontend/` — Next.js app
- `backend/` — NestJS app
- `db/` — Database schema and seed scripts
- `docs/` — API and architecture docs

### Useful Scripts

- `npm run dev` — Start frontend and backend together
- `npm run build` — Build all workspaces

### Deployment

- See Dockerfiles in `frontend/` and `backend/`
- Configure environment variables for production

### API & Docs

- See `docs/API.md` and `docs/ARCHITECTURE.md`
