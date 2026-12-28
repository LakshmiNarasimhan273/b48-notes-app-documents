# Setup Guide

Follow these instructions to run the Notely MERN application locally.

---

## Prerequisites

- **Node.js** (v18+ recommended for Vite 6 and Mongoose 8)
- **npm** (bundled with Node.js)
- **MongoDB Atlas** account (or a reachable MongoDB instance)

---

## Installation

### 1. Backend Setup
Navigate to the `backend` directory and install dependencies:

```bash
cd backend
npm install
```

### 2. Frontend Setup
In a separate terminal, navigate to the `frontend` directory and install dependencies:

```bash
cd frontend
npm install
```

---

## Environment Variables

Create `.env` files in both `backend/` and `frontend/` using the provided `.env.example` templates. **Never commit `.env` files to version control.**

### Backend (`backend/.env`)
Based on [backend/.env.example](../backend/.env.example):

```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/notes_app
CLIENT_URL=http://localhost:5173
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `PORT` | No | `5000` | Port for the Express server |
| `MONGODB_URI` | Yes | — | MongoDB connection string |
| `CLIENT_URL` | No | — | Intended frontend origin (note: not currently referenced in `backend/server.js`) |

### Frontend (`frontend/.env`)
Based on [frontend/.env.example](../frontend/.env.example):

```env
VITE_API_URL=http://localhost:5000/api
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `VITE_API_URL` | No | `http://localhost:5000/api` | Base URL for backend API requests (appended with `/notes` in `App.jsx`) |

---

## Local Development Instructions

1. **Start the Backend:**
   ```bash
   cd backend
   npm run dev
   ```
   - Runs `nodemon server.js`.
   - API available at `http://localhost:5000` and `http://localhost:5000/api/notes`.
   - Swagger UI available at `http://localhost:5000/api-docs`.

2. **Start the Frontend:**
   ```bash
   cd frontend
   npm run dev
   ```
   - Runs `vite`.
   - Open the local URL printed by Vite (typically `http://localhost:5173`).

3. **Production Build Preview (Optional):**
   ```bash
   cd frontend
   npm run build
   npm run preview
   ```
