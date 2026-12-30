# JobNest

JobNest is a responsive job discovery and career management frontend built with React and Vite. It provides a polished landing experience, searchable job listings, job details, saved jobs, authentication pages, and an editable user profile.

## Features

- Responsive landing page with featured jobs and product sections
- Job search by title and company filter
- Dedicated job details pages
- Save and remove jobs from a saved jobs collection
- Sign-up and login flow backed by browser `localStorage`
- Protected routes for jobs, saved jobs, profile, and job details
- Editable profile with about, skills, experience, and education sections
- Redux Toolkit state management
- Dark, responsive interface styled with Tailwind CSS
- Vercel SPA routing configuration

## Tech Stack

- React 18
- Vite 7
- React Router DOM
- Redux Toolkit and React Redux
- Tailwind CSS 4
- Axios
- Lucide React

## Project Structure

```text
JobNest/
|-- package.json
|-- package-lock.json
`-- jobnest-frontend/
    |-- public/
    |-- src/
    |   |-- components/
    |   |-- features/
    |   |-- pages/
    |   |-- sections/
    |   |-- store/
    |   |-- App.jsx
    |   |-- main.jsx
    |   `-- index.css
    |-- package.json
    |-- vite.config.js
    `-- vercel.json
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
cd jobnest-frontend
npm install
```

### Run locally

```bash
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`.

## Available Scripts

Run these commands from `jobnest-frontend/`:

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Routes

| Route | Description | Access |
|---|---|---|
| `/home` | Landing page | Public |
| `/login` | User login | Public |
| `/signup` | User registration | Public |
| `/jobs` | Search and browse jobs | Protected |
| `/jobs/:id` | Job details | Protected |
| `/saved-jobs` | Saved job collection | Protected |
| `/profile` | Editable profile | Protected |

## Demo Data and State

This project is currently a frontend prototype:

- Job listings are stored in the Redux jobs slice.
- Saved jobs are kept in Redux state.
- Accounts and authentication state are stored in browser `localStorage`.
- Profile information is local component state.
- There is no backend API or database yet.

Because of this, saved jobs and profile edits may reset after a page reload unless persistent storage is added. The demo should not be used to store real passwords or sensitive account data.

## Deployment

The included `vercel.json` rewrites all routes to `/`, allowing React Router to handle direct requests to nested routes on Vercel.

To build a deployment bundle:

```bash
cd jobnest-frontend
npm run build
```

The generated `dist/` directory can be deployed to Vercel or another static hosting provider.

## Future Improvements

- Connect job data to a backend API
- Add persistent saved jobs and profile storage
- Implement secure authentication and password hashing
- Add application submission and tracking
- Add pagination and advanced job filters
- Add automated unit and end-to-end tests

