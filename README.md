# UMiSF Client

[![CI](https://github.com/geemalfernando/Mora-badminton-frontend/actions/workflows/ci.yml/badge.svg)](https://github.com/geemalfernando/Mora-badminton-frontend/actions/workflows/ci.yml)

The React web app for the **University of Moratuwa International Shuttlers' Fest (UMiSF)**, a badminton tournament. Players and teams register here, visitors follow draws, schedules, results and photos, and organisers run the event from the admin pages.

It talks to the [UMiSF server](https://github.com/geemalfernando/Mora-badminton) API.

## What's in it

**Public pages:** home, about, timeline, registration (singles, doubles, university and company teams), draws, match schedule, match results, photo gallery, contact and developers.

**Admin pages:** tournaments and yearly configuration, players, universities and companies (with their players), draws, payments, gallery, messages and user accounts.

**Role home pages** for organisers and umpires, plus login and an unauthorised page.

## Tech stack

- React 18 with Create React App and React Router 6
- UI: MUI, Ant Design, React Bootstrap / Reactstrap and MDB
- Axios for API calls, SweetAlert2 for dialogs, dnd-kit for drag and drop in draws
- Firebase Hosting

## Getting started

You need Node.js 18 or newer and npm.

```bash
git clone https://github.com/geemalfernando/Mora-badminton-frontend.git
cd Mora-badminton-frontend
npm ci
cp .env.example .env
npm start
```

The app opens at http://localhost:3000.

### Environment variables

| Name | Example |
| --- | --- |
| `REACT_APP_API_URL` | `http://localhost:3001/api` for a local server, or your deployed API URL ending in `/api` |

## Scripts

| Script | What it does |
| --- | --- |
| `npm start` | Dev server with hot reload |
| `npm run build` | Production build in `build/` |
| `npm test` | Jest tests in watch mode |

## Project structure

```text
src/
├── Router/router.jsx   All routes
├── Views/              One folder per page (public and admin)
├── common/             Shared components
└── assests/            Images and other static assets
```

## Deployment

The build deploys to Firebase Hosting (project set in `.firebaserc`):

```bash
npm run build
firebase deploy --only hosting
```

## Contributing

See [TEAM_DIVISION.md](TEAM_DIVISION.md) for how the page work is split between contributors and the branch naming used.
