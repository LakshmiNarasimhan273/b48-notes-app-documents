# Notely — Technical Documentation

**Notely** is a full-stack MERN (MongoDB, Express, React, Node.js) notes management application. It provides a clean workspace for creating, viewing, searching, updating, and deleting notes, backed by an Express REST API, MongoDB Atlas persistence, and interactive OpenAPI 3.0 (Swagger) documentation.

---

## Documentation Index

| Document | Description |
|---|---|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | System architecture, frontend–backend communication, database design, and Mermaid diagrams |
| [FRONTEND.md](./FRONTEND.md) | React + Vite + Tailwind CSS v4 structure, state management, UI behavior, and API integration |
| [BACKEND.md](./BACKEND.md) | Express server setup, routes, controllers, middleware, and Mongoose data model |
| [API-DOCUMENTATION.md](./API-DOCUMENTATION.md) | Swagger UI details, REST endpoints, request/response formats, and authentication status |
| [SETUP-GUIDE.md](./SETUP-GUIDE.md) | Prerequisites, installation, environment variables, and local development workflow |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Render (backend) and Netlify (frontend) deployment instructions, CORS notes, and verification |
| [TESTING.md](./TESTING.md) | Manual functional, API, integration, and deployment verification checklists and troubleshooting |

---

## Features

Based on the current implementation:

- **Create Notes:** Add a note with a required `title` (max 100 characters in the UI) and optional `content` via a modal form.
- **View Notes:** Displays all notes fetched from MongoDB, sorted by `updatedAt` descending (most recently updated first).
- **Update Notes:** Edit an existing note's `title` and `content` through the same modal form.
- **Delete Notes:** Remove a note after a browser confirmation prompt (`window.confirm`).
- **Real-Time Client-Side Search:** Filter displayed notes in-memory by case-insensitive substring match across `title` and `content`.
- **Workspace Summary Cards:** Displays total note count, count of notes updated within the last 7 days, and workspace status.
- **Interactive API Docs:** OpenAPI 3.0 documentation served via Swagger UI at `/api-docs`.

---

## Technology Stack

### Frontend
- **React** (`^18.3.1`) & **React DOM** (`^18.3.1`)
- **Vite** (`^6.0.7`) with `@vitejs/plugin-react` (`^4.3.4`)
- **Tailwind CSS** (`^4.0.0`) with `@tailwindcss/vite` (`^4.0.0`)
- **Lucide React** (`^0.468.0`) for iconography

### Backend
- **Node.js** & **Express** (`^4.21.2`)
- **Mongoose** (`^8.9.5`) for MongoDB ODM
- **CORS** (`^2.8.5`) for cross-origin requests
- **dotenv** (`^16.4.7`) for environment variable loading
- **swagger-jsdoc** (`^6.3.0`) & **swagger-ui-express** (`^5.0.1`) for OpenAPI documentation
- **nodemon** (`^3.1.9`) for local development auto-reloading

### Database & Hosting
- **Database:** MongoDB (configured for MongoDB Atlas via `MONGODB_URI`)
- **Frontend Hosting:** Netlify
- **Backend Hosting:** Render

---

## Live Application Links

> **Note:** Exact deployed URLs are not stored in the repository. Replace the placeholders below with your active deployment URLs.

- **Frontend (Netlify):** `https://<your-netlify-site>.netlify.app`
- **Backend API (Render):** `https://<your-render-service>.onrender.com`
- **Swagger API Documentation (Render):** `https://<your-render-service>.onrender.com/api-docs`
