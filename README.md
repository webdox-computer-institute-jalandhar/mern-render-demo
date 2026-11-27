# Orbit — MERN Render deployment demo

A polished task dashboard built with React + Vite, Express, Node.js and MongoDB. It includes sample tasks for an attractive opening shot; once the API is connected, tasks load from MongoDB and create/complete/delete actions persist.

## Run locally

1. Install Node.js 20+.
2. Create a MongoDB Atlas database (or use local MongoDB).
3. In `server`, copy `.env.example` to `.env` and set `MONGODB_URI`.
4. In `client`, copy `.env.example` to `.env` and set `VITE_API_URL=http://localhost:5000/api`.
5. In two terminals:

```bash
cd server
npm install
npm run dev
```

```bash
cd client
npm install
npm run dev
```

Open the Vite URL shown (usually http://localhost:5173).

## Deploy to Render

### 1. Push this project to a Git repository

Keep the `client` and `server` folders in the same repository.

### 2. Deploy the API as a Web Service

- Render dashboard → New → Web Service → select repository.
- Root Directory: `server`
- Build Command: `npm install`
- Start Command: `npm start`
- Add environment variable `MONGODB_URI` with your Atlas connection string.
- Add `CLIENT_URL` with the eventual frontend URL (or temporarily `*` while testing).
- Render provides `PORT`; the app uses it automatically.
- Deploy and note the service URL, e.g. `https://orbit-api.onrender.com`.

### 3. Configure MongoDB Atlas

- Create a database user and database (e.g. `orbit_tasks`).
- In Atlas Network Access, allow the Render service to connect. For a tutorial/demo, `0.0.0.0/0` allows connections from anywhere; use a restricted IP/network policy when possible and use a strong database password.
- Put the full Atlas URI in Render's `MONGODB_URI` environment variable. URL-encode special characters in the password.

### 4. Deploy the React frontend as a Static Site

- Render dashboard → New → Static Site → select the same repository.
- Root Directory: `client`
- Build Command: `npm install && npm run build`
- Publish Directory: `dist`
- Add environment variable `VITE_API_URL=https://YOUR-API-SERVICE.onrender.com/api`.
- Deploy. Vite variables are baked in at build time, so redeploy after changing this value.

### 5. Connect CORS

Update the backend `CLIENT_URL` environment variable to the exact deployed frontend URL, then redeploy the API. If you use a custom domain, update it accordingly.

## API

- `GET /api/health` — service/database status
- `GET /api/tasks` — list tasks
- `POST /api/tasks` — create task (`title`, optional `project`, `priority`, `due`, `done`, `color`)
- `PATCH /api/tasks/:id` — update task fields
- `DELETE /api/tasks/:id` — delete task

The frontend displays local demo data if the API is not reachable, so the opening screen still looks good during recording. Demo-only tasks are not written to MongoDB.
