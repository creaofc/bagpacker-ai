# bagpacker-ai-studio

Automation and AI studio workspace for Bagpacker, combining a Next.js admin dashboard, n8n workflow orchestration, and Supabase database migrations.

## Repository Layout

- `/dashboard` — Next.js admin UI (App Router, TypeScript, Tailwind CSS, ESLint)
- `/n8n-workflows` — Exported n8n workflow JSON files
- `/docker` — Local n8n orchestration (`docker-compose.yml`, `.env.example`, and persistent volume `n8n_data/`)
- `/supabase` — Supabase database migrations and SQL schemas

## Local Startup Instructions

### 1. Start Local n8n Instance

1. Navigate to the `docker` directory:
   ```bash
   cd docker
   ```
2. If you haven't created a `.env` file yet, copy `.env.example` to `.env` and set a 32-character `N8N_ENCRYPTION_KEY`:
   ```bash
   cp .env.example .env
   ```
   Generate a random 32-character encryption key (for example, using OpenSSL or Node.js):
   ```bash
   openssl rand -hex 16
   # or
   node -e "console.log(require('crypto').randomBytes(16).toString('hex'))"
   ```
3. Start n8n via Docker Compose:
   ```bash
   docker compose up -d
   ```
4. Open n8n in your browser at [http://localhost:5678](http://localhost:5678).

### 2. Start the Next.js Dashboard

1. Navigate to the `dashboard` directory:
   ```bash
   cd dashboard
   ```
2. Install dependencies (if not already installed):
   ```bash
   npm install
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
4. Open the dashboard in your browser at [http://localhost:3000](http://localhost:3000).
