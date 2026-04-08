#  Workshop Management System

 Workshop Management System is a admin dashboard built with Next.js, React, TypeScript, MUI, TanStack React Query, React Hook Form, and a backend API layer. It provides authenticated access to dashboard analytics, user management, and profile-aware application flows.

## Overview

- Frontend: Next.js app router-style pages with protected routes and shared layouts.
- Backend: REST API integration for authentication, current-user lookup, and user management.
- State management: React Query for server state and cookies for session persistence.
- Forms: React Hook Form with Zod validation.

## Core Features

- Protected dashboard with KPI cards and charts.
- Users management screen with data grid, dialog-based creation flow, and server-backed mutations.
- Authenticated login and logout flow.
- Current-user resolution from the backend session.
- API client configured with a backend base URL and bearer token forwarding.

## Technology Stack

- Next.js 14
- React 18
- TypeScript
- Material UI
- TanStack React Query
- React Hook Form
- Zod
- Axios
- cookies-next

## Prerequisites

- Node.js 18 or newer.
- A backend API available at the URL configured in `NEXT_PUBLIC_BACKEND_URL`.

## Environment Variables

Create a `.env.local` file in the project root and set:

- `NEXT_PUBLIC_BACKEND_URL` - base URL for the backend API, for example `https://api.example.com`.

## Getting Started

Install dependencies and start the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` - start the Next.js development server.
- `npm run build` - create a production build.
- `npm run start` - run the production server after building.
- `npm run lint` - run Next.js linting.
- `npm run lint:fix` - run linting and auto-fix what it can.
- `npm run lint:strict` - lint all JavaScript and TypeScript files.
- `npm run prettier` - format source files with Prettier.

## Application Routes

- `/` - dashboard home, protected by the route guard.
- `/auth/login` - login page.
- `/users` - users management page, protected by the route guard.

## Backend API Contract

The application expects the backend to expose these endpoints relative to `NEXT_PUBLIC_BACKEND_URL`:

- `POST /auth/login` - accepts login credentials and returns an access token.
- `POST /auth/logout` - ends the current session.
- `GET /users/me` - returns the authenticated user.
- `GET /users` - returns the users list.
- `POST /users` - creates a new user.

The Axios client automatically attaches the `accessToken` cookie as a bearer token when it is present.

## Local Demo Endpoints

The repository also includes lightweight Next.js API routes under `src/pages/api/v1` for local development and demo scenarios:

- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `GET /api/v1/users/me`
- `GET /api/v1/users`

## Project Structure

- `src/pages` - route entry points and API routes.
- `src/view` - page-level UI compositions.
- `src/components` - reusable UI components and layout pieces.
- `src/hooks` - data fetching and auth hooks.
- `src/lib` - shared HTTP client configuration.
- `src/providers` - theme, query client, and localization providers.
- `src/theme` - MUI theme customization.
- `src/types` - shared TypeScript types.

## Notes

- Dashboard charts are currently populated with UI-ready data sets.
- User creation and auth flows are designed to work against a real backend, while local API routes remain available for isolated development.
