# Campus-Alumni-Hub

A web front end for connecting a college's alumni, current students, and
faculty: an alumni directory, events, a job board, profiles, and a
newsletter — the screens a campus community needs to stay in touch after
graduation.

> **Current state, honestly:** this repository contains the **front end
> only** (React + TypeScript). Pages render with sample/static content;
> there is no backend, database, or real authentication in this repo yet.
> Sign-in screens are UI only. A Node/Express + MongoDB API with JWT auth
> is the planned next step, not something already built here.

## What's in the app

- **Home** — landing page for the community
- **Directory** — browse/search alumni profiles
- **Alumni** — alumni showcase page
- **Events** — campus events and reunions
- **Job Board** — openings shared for students and graduates
- **Profile** — user profile page
- **Sign In / Login** — authentication screens (UI only for now)
- **Newsletter** — community updates page

## Tech stack

- **Framework:** React 18 + TypeScript, built with Vite
- **Routing:** React Router 6
- **Styling:** Tailwind CSS 3 + PostCSS
- **Icons:** lucide-react
- **Linting:** ESLint 9 (flat config)

## Running it

The app lives in the `Alumniconnect-master/` folder.

```bash
cd Alumniconnect-master
npm install
npm run dev      # start the Vite dev server
npm run build    # production build
npm run lint     # ESLint
```

Requires Node.js 18+.

## Project structure

```text
Alumniconnect-master/
├── src/
│   ├── App.tsx            # Routes
│   ├── components/        # Header, Footer
│   └── pages/             # Home, Directory, Alumni, Events,
│                          # JobBoard, Profile, SignIn, Login, Newsletter
├── index.html
├── tailwind.config.js
└── vite.config.ts
```

## Roadmap

- Backend API (Node.js/Express) with MongoDB for users, jobs, and events
- Real authentication with JWT and role-based views
  (student / alumni / faculty)
- Mentorship requests between students and alumni

## Author

K L Nithin — [github.com/Vinsmoke473](https://github.com/Vinsmoke473)
