# Frontend Documentation

The frontend is a React Single-Page Application (SPA) bootstrapped with Vite and styled with Tailwind CSS v4.

---

## Folder Structure

```text
frontend/
├── .env.example          # Template for VITE_API_URL
├── index.html            # HTML entry point (#root, loads /src/main.jsx)
├── package.json          # Dependencies and Vite scripts (dev, build, preview)
├── vite.config.js        # Vite plugins: @vitejs/plugin-react and @tailwindcss/vite
└── src/
    ├── index.css         # Tailwind CSS import and base typography/cursor rules
    ├── main.jsx          # ReactDOM.createRoot mount with React.StrictMode
    └── App.jsx           # Complete application UI, state, and API calls
```

---

## Components and Pages

The application does not split views into separate page files or subcomponents. All UI is rendered by the root `App` component in [src/App.jsx](../frontend/src/App.jsx):

- **Sidebar (`<aside>`):** Brand header (`notely`), active workspace navigation button showing total note count, and a static info card. Toggles visibility on mobile via `mobileMenu`.
- **Sticky Top Header (`<header>`):** Mobile menu toggle button, page heading (`My notes`), and primary `New note` action button.
- **Hero Banner:** Workspace callout with a `Create a note` button.
- **Summary Metrics Grid:** Three cards displaying:
  1. `Total notes` (`notes.length`)
  2. `Recently updated` (notes where `Date.now() - new Date(note.updatedAt).getTime() < 7 * 86400000`)
  3. `Workspace status` (static `"All set"` indicator)
- **Search & Notes Grid:**
  - Search input filtering notes in real time.
  - Dismissible error banner when `error` state is non-empty.
  - Loading spinner (`LoaderCircle`) while fetching notes.
  - Empty state when `filteredNotes.length === 0`.
  - Responsive 1–3 column card grid displaying each note's `title`, `content` (or `"No additional details."`), formatted `updatedAt` date (`en-IN` locale), and Edit/Delete action buttons.
- **Create / Edit Modal (`showForm`):** Modal dialog with `title` input (`maxLength={100}`), `content` textarea, `Cancel` button, and `Create note` / `Save changes` submit button.

---

## Routing

- **No client-side router is configured.** `react-router-dom` is not installed.
- The application renders a single view at `/` and uses modal state (`showForm`, `editingNote`) for creating and editing notes rather than separate routes.

---

## State Management

State is managed locally inside `App.jsx` using React's built-in hooks:

| Hook / State | Purpose |
|---|---|
| `notes` (`useState([])`) | Array of note objects fetched from the backend |
| `loading` (`useState(true)`) | Controls loading indicator during initial `GET` fetch |
| `search` (`useState("")`) | Search input query string |
| `showForm` (`useState(false)`) | Controls visibility of the Create/Edit modal |
| `editingNote` (`useState(null)`) | Holds the note being edited (`null` when creating) |
| `title` (`useState("")`) | Controlled input for the note title |
| `content` (`useState("")`) | Controlled textarea for the note content |
| `saving` (`useState(false)`) | Disables submit button and shows spinner during `POST`/`PUT` |
| `error` (`useState("")`) | Holds user-facing error message for API or validation failures |
| `mobileMenu` (`useState(false)`) | Toggles mobile sidebar drawer |
| `filteredNotes` (`useMemo`) | Memoized case-insensitive filter of `notes` by `title` and `content` |
| Initial fetch (`useEffect`) | Calls `loadNotes()` once on component mount |

---

## API Integration

API requests are made directly in `App.jsx` using `fetch()`:

```js
const API_URL = `${import.meta.env.VITE_API_URL || "http://localhost:5000/api"}/notes`;
```

| Function | HTTP Call | Behavior |
|---|---|---|
| `loadNotes()` | `GET ${API_URL}` | Parses JSON array into `notes`; sets `error` on failure |
| `saveNote(event)` | `POST ${API_URL}` or `PUT ${API_URL}/${editingNote._id}` | Validates `title.trim()`; sends `{ title: title.trim(), content: content.trim() }`; updates `notes` state and closes modal |
| `deleteNote(id)` | `DELETE ${API_URL}/${id}` | Prompts `window.confirm()`; removes note from `notes` state on success |
