# System Architecture

Notely follows a decoupled client–server MERN architecture with a static React Single-Page Application (SPA) hosted on Netlify, a RESTful Node.js/Express API hosted on Render, and a MongoDB database hosted on MongoDB Atlas.

---

## High-Level Architecture Diagram

```mermaid
flowchart LR
    User["User Browser"] -->|"HTTPS (Static Assets)"| Netlify["Netlify\nReact + Vite SPA"]
    Netlify -->|"REST / JSON over HTTPS\n(fetch to VITE_API_URL/notes)"| Render["Render\nNode.js + Express API"]
    User -->|"GET /api-docs"| Swagger["Swagger UI\n(/api-docs)"]
    Swagger --- Render
    Render -->|"Mongoose ODM\n(MONGODB_URI)"| Atlas["MongoDB Atlas\n(notes collection)"]
```

---

## System Components

### 1. Presentation Layer (`frontend/`)
- Built with **React 18**, **Vite 6**, and **Tailwind CSS v4**.
- Compiled into static assets (`frontend/dist/`) during deployment and served via Netlify.
- Contains a single root component (`src/App.jsx`) that manages UI state, client-side search, modal forms, and HTTP requests.

### 2. Application & API Layer (`backend/`)
- Built with **Node.js** and **Express 4**.
- Exposes a health check at `GET /`, REST endpoints under `/api/notes`, and interactive Swagger UI at `/api-docs`.
- Uses a thin Route → Controller → Model structure (`routes/noteRoutes.js` → `controllers/noteController.js` → `models/Note.js`) with no separate service layer.

### 3. Data Layer (MongoDB)
- Managed via **Mongoose 8** (`backend/config/db.js`).
- Stores documents in a single `notes` collection derived from the `Note` model.

---

## Frontend–Backend Communication

All client–server communication uses standard HTTP/JSON via the browser's native `fetch()` API:

1. **Base URL Resolution:**
   `frontend/src/App.jsx` resolves the API endpoint as:
   ```js
   const API_URL = `${import.meta.env.VITE_API_URL || "http://localhost:5000/api"}/notes`;
   ```
2. **CORS Handling:**
   `backend/server.js` enables `app.use(cors())` with default permissive settings, allowing cross-origin requests from the Netlify frontend (and local dev server).
3. **Request/Response Flow:**
   - **Initial Load:** `useEffect` triggers `GET /api/notes` on mount.
   - **Create:** `POST /api/notes` sends `{ title, content }` with `Content-Type: application/json`; the newly created note document is prepended to local React state.
   - **Update:** `PUT /api/notes/:id` sends `{ title, content }`; the returned updated document replaces the matching item in local state.
   - **Delete:** `DELETE /api/notes/:id` removes the document from MongoDB and filters it out of local state.

### Request Lifecycle Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant R as React App (App.jsx)
    participant E as Express API (noteController)
    participant M as MongoDB (Note Model)

    U->>R: Submit "Create Note" form
    R->>R: Validate title.trim() is non-empty
    R->>E: POST /api/notes { title, content }
    E->>E: Validate title.trim() is non-empty
    E->>M: Note.create({ title, content })
    M-->>E: Saved Note document (_id, timestamps)
    E-->>R: HTTP 201 + Note JSON
    R-->>U: Prepend note to list & close modal
```

---

## Database Architecture

The database consists of a single collection (`notes`) with no relationships or references to other collections.

```mermaid
erDiagram
    NOTE {
        ObjectId _id PK
        String title "required, trimmed"
        String content "default '', trimmed"
        Date createdAt "auto-generated"
        Date updatedAt "auto-generated"
    }
```

- **Sorting:** `GET /api/notes` queries `Note.find().sort({ updatedAt: -1 })` so recently modified notes appear first.
- **Validation:** Both `title` and `content` are trimmed at the Mongoose schema level; `title` is required.
