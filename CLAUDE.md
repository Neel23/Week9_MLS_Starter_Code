# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ThreadHive** is a Reddit-like social discussion platform. The repo contains two packages:
- `threadhive-backend/` — Express.js REST API (Node 18+, ES modules)
- `threadhive-frontend/` — React 19 + Vite SPA

A key feature goal (described in `resources/prompts.md`) is integrating Google Gemini AI for thread summarization and text rephrasing.

## Commands

All commands must be run from the respective package directory.

**Backend (`threadhive-backend/`)**
```bash
npm run dev        # Start dev server with nodemon (auto-reload)
npm start          # Start with node
npm test           # Run Vitest test suite
npm run populate   # Seed the database
npm run format     # Format with Prettier
```

**Frontend (`threadhive-frontend/`)**
```bash
npm run dev           # Start Vite dev server
npm run build         # Production build
npm run lint          # Run ESLint
npm test              # Run Vitest tests
npm run test:ui       # Vitest with browser UI dashboard
npm run test:coverage # Generate coverage report
```

## Environment Variables

Backend requires a `.env` file (use `.env.example` as template):
- `MONGODB_URI` — MongoDB Atlas connection string
- `PORT` — defaults to 5000
- `JWT_SECRET`, `JWT_EXPIRATION` — auth config
- `GEMINI_API_KEY` — required for AI features

Frontend API base URL is hardcoded in `src/api/axiosInstance.js` as `http://localhost:5000/api`.

## Architecture

### Backend

Follows strict MVC layering: **Routes → Controllers → Services → Models**

- `src/app.js` — Express app with middleware stack (Helmet, rate-limiting 100/15min, CORS, JSON body)
- `src/middleware/authHandler.js` — JWT Bearer token verification; protects routes
- `src/middleware/errorHandler.js` — Centralized error handling; uses `createAppError` utility
- `main.js` starts the server; `db.js` handles MongoDB connection

**Data models** (Mongoose, `src/models/`): User, Thread, Comment, Subreddit. Threads and Comments both track vote arrays (`upvotedBy`, `downvotedBy`) directly on the document.

### Frontend

State is managed entirely through **Redux Toolkit** slices (`src/reducers/`). All API calls go through async thunks — components dispatch actions rather than calling APIs directly.

- `src/api/axiosInstance.js` — Axios client; reads JWT from `localStorage` and attaches as Bearer token
- `src/config/apiConfig.js` — Centralized API endpoint constants (use this when adding new endpoints)
- `App.jsx` — React Router v7 routes; `PrivateRoute` component gates authenticated pages
- Pages live in `src/pages/`, reusable UI in `src/components/`

### Testing

**Backend**: Vitest with MongoDB Memory Server (60s timeout configured for DB ops). Tests in `tests/integration/` and `tests/unit/controllers/`.

**Frontend**: Vitest + jsdom + React Testing Library. MSW (Mock Service Worker) handles API mocking — mock handlers are in `tests/mocks/handlers.js`, mock data in `tests/mocks/mockData.js`. Tests in `tests/integration/` and `tests/unit/components/`.

## AI Feature Requirements

`resources/prompts.md` specifies two features to implement:

1. **Thread Summary** — A button on the thread page that calls Gemini to summarize the thread and all its comments. Must show a loading state and handle errors gracefully.

2. **Rephrase Text** — Per-field AI suggestions for thread title, body, and comment content. Shows the suggestion separately so the user can accept or reject; preserves the original if AI fails.

Both features require the `GEMINI_API_KEY` environment variable on the backend.
