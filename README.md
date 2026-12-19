# `<PassOP/>` — Password Manager

Your own simple, lightweight password manager built with **React**, **Vite**, and **Tailwind CSS**, along with an accompanying **Express + MongoDB** backend API.

![PassOP Desktop View](./public/preview/desktopView.png)

## Features

- **Add & Save Passwords** — Store a website URL, username, and password with basic validation (each field must be longer than 3 characters).
- **Password Visibility Toggle** — Show or hide the password inside the input field using the eye icon toggle.
- **Persistent Browser Storage** — Automatically saves and loads entries using `localStorage` so data stays intact across page refreshes.
- **One-Click Copy to Clipboard** — Copy any saved **Site URL**, **Username**, or **Password** directly from the table with a single click.
- **Edit Credentials** — Load an existing entry back into the form to update and re-save it.
- **Delete with Confirmation** — Remove entries safely after a confirmation dialog prompt.
- **Clickable Site Links** — Open saved website URLs directly in a new tab.
- **Toast Notifications** — Instant dark-themed feedback notifications powered by `react-toastify` when saving, copying, deleting, or encountering validation errors.
- **Unique Entry IDs** — Generates unique IDs for saved items using `uuid`.
- **Responsive UI** — Styled with Tailwind CSS featuring a green grid background, top navbar with `<PassOP/>` branding and a GitHub button, clean credential table, and footer.
- **Included Backend API** — Comes with an Express + MongoDB server (`backend/server.js`) providing `GET`, `POST`, and `DELETE` endpoints for database-backed storage.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4 (`@tailwindcss/vite`), `react-toastify`, `uuid` |
| **Backend** | Node.js, Express 5, MongoDB (`mongodb`), `cors`, `dotenv`, `body-parser` |
| **Linting** | ESLint 10 |

## Project Structure

```text
PassOP/
├── backend/
│   ├── .env                 # Environment variables (MONGO_URI, DB_NAME)
│   ├── package.json         # Backend dependencies
│   └── server.js            # Express + MongoDB REST API server
├── public/
│   ├── icons/               # UI icons (copy, delete, edit, eye, eyecross, github, heart, save)
│   ├── preview/
│   │   └── desktopView.png  # Desktop view screenshot
│   ├── favicon.png
│   └── favicon.svg
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Footer.jsx       # Footer component
│   │   ├── Manager.jsx      # Core password manager UI and logic
│   │   └── Navbar.jsx       # Navigation bar with logo and GitHub button
│   ├── App.css
│   ├── App.jsx
│   ├── index.css            # Tailwind CSS import and .mycontainer utility
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended) and `npm`
- [MongoDB](https://www.mongodb.com/) (only required if running the backend server)

### 1. Clone the repository

```bash
git clone https://github.com/mastercoder421/PassOP.git
cd PassOP
```

### 2. Run the Frontend

```bash
npm install
npm run dev
```

Vite will start the development server (usually at `http://localhost:5173`).

#### Available Frontend Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

### 3. Run the Backend (Optional)

The backend server lives inside the `backend/` folder:

```bash
cd backend
npm install
```

Create or update `backend/.env` with your MongoDB connection details:

```env
MONGO_URI=your_mongodb_connection_string
DB_NAME=your_database_name
```

Start the server:

```bash
node server.js
```

The API server runs at `http://localhost:3000`.

## Backend API Endpoints

All endpoints operate on the `passwords` collection inside `DB_NAME`:

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Fetch all saved password documents |
| `POST` | `/` | Insert a new password document from the JSON request body |
| `DELETE` | `/` | Delete a password document matching the JSON request body |

## Important Notes

- **Frontend Storage Mode**: Currently, `src/components/Manager.jsx` stores and retrieves passwords using browser **`localStorage`** and is not yet connected to `backend/server.js`.
- **Security Disclaimer**: Passwords are stored and displayed in **plain text** without encryption, hashing, or authentication. This project is intended for **learning and demonstration purposes only** — do not store real or sensitive credentials.
- **Keep `.env` Private**: Make sure `.env` is added to `.gitignore` and never commit real database credentials to version control.
- **Minor UI Details**: The copy buttons in the table currently use `/icons/save.svg`, and the navbar GitHub button is not yet linked to the repository URL.

## Author

Created with ❤️ by **Vijay** ([mastercoder421](https://github.com/mastercoder421/PassOP))
