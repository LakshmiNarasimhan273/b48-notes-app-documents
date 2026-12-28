# Testing & Verification Guide

There is currently no automated test runner (such as Jest, Vitest, or Supertest) configured in either `frontend/package.json` or `backend/package.json`. Verification relies on manual functional, API, and integration testing.

---

## 1. Functional Testing (Frontend UI)

Verify the following behaviors in the browser:

- **Initial Load:** Loading spinner appears briefly, then existing notes render sorted by `updatedAt` descending.
- **Create Note:**
  - Clicking `New note` or `Create a note` opens the modal.
  - Submitting an empty or whitespace-only title displays `"Please enter a title for your note."` without calling the API.
  - Submitting a valid title (and optional description) sends `POST /api/notes`, prepends the new note, and closes the modal.
- **Edit Note:**
  - Clicking the edit (pencil) icon on a note card pre-fills the modal with that note's `title` and `content`.
  - Saving sends `PUT /api/notes/:id` and updates the card in place.
- **Delete Note:**
  - Clicking the delete (trash) icon prompts `window.confirm`.
  - Confirming sends `DELETE /api/notes/:id` and removes the card.
- **Search:** Typing in `"Search your notes..."` filters cards in real time by `title` and `content`; unmatched queries show `"No matching notes"`.
- **Dashboard Stats:** `Total notes` and `Recently updated` counts update as notes are created, edited, or deleted.

---

## 2. API Testing (Swagger UI or HTTP Client)

Test endpoints directly via Swagger UI (`/api-docs`) or `curl`/Postman:

| Test Case | Request | Expected Result |
|---|---|---|
| Health check | `GET /` | `200 OK` — `"Notes API is running"` |
| List notes | `GET /api/notes` | `200 OK` — JSON array of notes |
| Create valid note | `POST /api/notes` `{ "title": "Test", "content": "Body" }` | `201 Created` — Note JSON with `_id`, `createdAt`, `updatedAt` |
| Create missing title | `POST /api/notes` `{ "title": "   " }` | `400 Bad Request` — `{ "message": "Title is required" }` |
| Update existing note | `PUT /api/notes/<valid-id>` `{ "title": "Updated" }` | `200 OK` — Updated note JSON |
| Update non-existent note | `PUT /api/notes/<valid-unused-objectid>` `{ "title": "Updated" }` | `404 Not Found` — `{ "message": "Note not found" }` |
| Delete existing note | `DELETE /api/notes/<valid-id>` | `200 OK` — `{ "message": "Note deleted successfully" }` |
| Delete non-existent note | `DELETE /api/notes/<valid-unused-objectid>` | `404 Not Found` — `{ "message": "Note not found" }` |

---

## 3. Integration & Deployment Verification

1. **Local Integration:** Start both `backend` (`npm run dev`) and `frontend` (`npm run dev`). Create a note in the UI, refresh the page, and confirm the note persists from MongoDB.
2. **Production Integration:** Repeat the create/refresh/delete cycle on the deployed Netlify URL and verify requests target `https://<your-render-service>.onrender.com/api/notes` in browser DevTools.

---

## 4. Common Troubleshooting

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Frontend shows `"Couldn't connect to the Notes API..."` | Backend is down, sleeping (Render free tier cold start), or `VITE_API_URL` is wrong | Check Render service logs/status; verify `VITE_API_URL` ends with `/api` and redeploy Netlify |
| `MongoDB connection failed` in backend logs | Invalid `MONGODB_URI` or MongoDB Atlas IP allowlist blocks Render | Verify `MONGODB_URI` credentials and Atlas Network Access rules |
| `VITE_API_URL` changes have no effect on Netlify | Vite inlines `VITE_*` variables only at build time | Trigger a new Netlify deploy after updating environment variables |
| `PUT` or `DELETE` returns `500` | Malformed MongoDB ObjectId in `:id` parameter | Ensure `:id` is a valid 24-character hex MongoDB ObjectId |
