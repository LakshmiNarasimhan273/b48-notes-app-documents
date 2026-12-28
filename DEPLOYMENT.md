# Deployment Guide

This project is designed to deploy the Express backend on **Render** and the React frontend on **Netlify**, connected to **MongoDB Atlas**. There are no `render.yaml` or `netlify.toml` files in the repository; configuration is applied through each platform's dashboard.

---

## 1. Database Preparation (MongoDB Atlas)

1. Create a MongoDB Atlas cluster and database user.
2. Under **Network Access**, allow connections from your Render service (or temporarily allow `0.0.0.0/0` for testing, then restrict as needed).
3. Copy the connection string for use as `MONGODB_URI`.

---

## 2. Backend Deployment (Render)

1. Create a new **Web Service** on Render connected to your GitHub repository.
2. Configure build and start settings:
   - **Root Directory:** `backend`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start` *(runs `node server.js`)*
3. Add Environment Variables in Render:
   - `CLIENT_URL`: `https://b48-notes-app.netlify.app/`
4. Deploy and verify:
   - `https://b48-notes-app-server.onrender.com/` returns `"Notes API is running"`.
   - `https://b48-notes-app-server.onrender.com/api-docs` loads Swagger UI.

---

## 3. Frontend Deployment (Netlify)

1. Create a new **Site** on Netlify from the same GitHub repository.
2. Configure build settings:
   - **Base directory:** `frontend`
   - **Build command:** `npm run build` *(runs `vite build`)*
   - **Publish directory:** `dist`
3. Add Environment Variable in Netlify:
   - `VITE_API_URL`: `https://<your-render-service>.onrender.com/api`
4. Deploy the site.

> **Important:** Vite embeds `VITE_*` environment variables at build time. Whenever you change `VITE_API_URL` in Netlify, you must trigger a new deploy for the change to take effect.

---

## 4. CORS Configuration

- Currently, [backend/server.js](../backend/server.js) uses `app.use(cors())` without passing an `origin` option.
- This allows requests from any origin (including your Netlify production URL and preview URLs), even though `CLIENT_URL` is listed in `backend/.env.example`.
- If you want to restrict CORS to your Netlify origin in the future, `server.js` would need to be updated to pass `{ origin: process.env.CLIENT_URL }` (or an allowlist) to `cors()`.

---

## 5. Production Verification

1. Open `https://<your-netlify-site>.netlify.app` in a browser.
2. Confirm there are no CORS or network errors in the browser DevTools Network tab.
3. Create, edit, search, and delete a test note to verify end-to-end persistence with MongoDB Atlas.
4. Open `https://<your-render-service>.onrender.com/api-docs` and test `GET /api/notes` via Swagger UI.
