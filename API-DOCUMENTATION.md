# API Documentation

The backend exposes a RESTful JSON API for managing notes and includes interactive OpenAPI 3.0 documentation powered by `swagger-jsdoc` and `swagger-ui-express`.

---

## Existing Swagger Documentation URL

- **Local:** `http://localhost:5000/api-docs`
- **Production (Render):** `https://<your-render-service>.onrender.com/api-docs`

Swagger configuration is defined in [backend/swagger.js](../backend/swagger.js):
- **OpenAPI Version:** `3.0.0`
- **Title:** `Notely - Notes Application API` (`1.0.0`)
- **Server URL:** `/` (`Current backend server`)
- **Source Files Scanned:** `backend/routes/*.js` (with `failOnErrors: true`)

---

## Authentication Requirements

- **None.** All endpoints are public and unauthenticated. There are no API keys, bearer tokens, cookies, or session checks.

---

## API Endpoint Overview

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/` | Health/status check returning `"Notes API is running"` *(not in Swagger)* | None |
| `GET` | `/api/notes` | Retrieve all notes sorted by `updatedAt` descending | None |
| `POST` | `/api/notes` | Create a new note | None |
| `PUT` | `/api/notes/{id}` | Update an existing note by MongoDB ID | None |
| `DELETE` | `/api/notes/{id}` | Delete an existing note by MongoDB ID | None |

---

## Endpoint Details

### 1. `GET /api/notes`
Retrieves all notes from MongoDB, sorted by `updatedAt` descending.

- **Responses:**
  - `200 OK`: JSON array of note objects:
    ```json
    [
      {
        "_id": "65f1a2b3c4d5e6f7a8b9c0d1",
        "title": "My First Note",
        "content": "Learning Swagger",
        "createdAt": "2026-01-01T10:00:00.000Z",
        "updatedAt": "2026-01-01T10:00:00.000Z",
        "__v": 0
      }
    ]
    ```
  - `500 Internal Server Error`: `{ "message": "Unable to fetch notes" }`

---

### 2. `POST /api/notes`
Creates a new note.

- **Request Body (`application/json`):**
  - `title` (`string`, required): Non-empty note title.
  - `content` (`string`, optional): Note body (defaults to `""` in Mongoose).
  ```json
  {
    "title": "My First Note",
    "content": "Learning Swagger"
  }
  ```
- **Responses:**
  - `201 Created`: Returns the newly created note JSON object.
  - `400 Bad Request`: `{ "message": "Title is required" }` (when `title` is missing or whitespace-only).
  - `500 Internal Server Error`: `{ "message": "Unable to create note" }`

---

### 3. `PUT /api/notes/{id}`
Updates an existing note by its MongoDB `_id`.

- **Path Parameters:**
  - `id` (`string`, required): MongoDB ObjectId of the note.
- **Request Body (`application/json`):**
  - `title` (`string`, required): Non-empty note title.
  - `content` (`string`, optional): Updated note content.
  ```json
  {
    "title": "Updated Note",
    "content": "Updated description"
  }
  ```
- **Responses:**
  - `200 OK`: Returns the updated note JSON object.
  - `400 Bad Request`: `{ "message": "Title is required" }`
  - `404 Not Found`: `{ "message": "Note not found" }`
  - `500 Internal Server Error`: `{ "message": "Unable to update note" }` (also triggered on invalid MongoDB ObjectId format).

---

### 4. `DELETE /api/notes/{id}`
Deletes an existing note by its MongoDB `_id`.

- **Path Parameters:**
  - `id` (`string`, required): MongoDB ObjectId of the note.
- **Responses:**
  - `200 OK`: `{ "message": "Note deleted successfully" }`
  - `404 Not Found`: `{ "message": "Note not found" }`
  - `500 Internal Server Error`: `{ "message": "Unable to delete note" }` (also triggered on invalid MongoDB ObjectId format).
