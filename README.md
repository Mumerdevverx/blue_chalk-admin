# BlueChalk Admin Panel

A React and Vite administration dashboard for managing the BlueChalk website. The app
provides authenticated content management for news, work, About page sections,
contacts, email settings, and footer settings.

## Tech Stack

- React 19
- Vite 8
- React Router 7
- Tailwind CSS 4
- Axios
- TipTap rich-text editor
- Oxlint

## Prerequisites

- Node.js 20.19+ or 22.12+
- npm
- A running instance of the BlueChalk backend API

## Local Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```env
   VITE_API_URL=http://localhost:5000
   ```

   For the hosted backend:

   ```env
   VITE_API_URL=https://bluechalk-backend.vercel.app
   ```

   The API URL must point to the backend origin without a trailing slash. If
   `VITE_API_URL` is omitted, the app uses `https://bluechalk-backend.vercel.app`
   as the fallback.

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the URL printed by Vite, usually `http://localhost:5173`.

Use the login or signup page to obtain an authentication token. The token is stored
in local storage and sent as a bearer token on API requests.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_URL` | No | Base URL for the backend REST API |

Vite exposes variables prefixed with `VITE_` to browser code. Restart the
development server after changing `.env`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

Example production build:

```bash
npm run build
npm run preview
```

## Admin Features

- **Home**: Manage homepage images and videos, URLs, and display order.
- **News**: Create and edit news articles with images, dates, excerpts, and rich content.
- **Work**: Manage portfolio entries, categories, media, overlays, ordering, and HTML content.
- **About Content**: Edit the main About page content.
- **Gallery**: Upload, reorder, edit, and delete gallery images.
- **Clients**: Manage client and partner logos.
- **Awards**: Manage award names, years, categories, descriptions, and images.
- **Team**: Manage team profiles, images, contact links, and descriptions.
- **Contacts**: Review contact form submissions.
- **Email Settings**: Configure email-related settings.
- **Footer**: Manage footer content and settings.

## Routes

| Route | Purpose |
| --- | --- |
| `/login` | Sign in |
| `/signup` | Create an account |
| `/` | Homepage content manager |
| `/about-content` | About page content |
| `/gallery` | Gallery management |
| `/clients` | Client management |
| `/awards` | Award management |
| `/team` | Team management |
| `/contacts` | Contact submissions |
| `/news` | News management |
| `/work` | Work portfolio management |
| `/footer` | Footer settings |
| `/email-settings` | Email settings |

The `/dashboard` route redirects to `/`. Protected routes require a valid stored
authentication token.

## Project Structure

```text
src/
  api/                 Axios client and authentication interceptor
  auth/                Authentication context and route guards
  components/
    auth/              Login and signup pages
    pages/             Feature pages and content managers
  services/            API service wrappers
  utils/               Image URLs and content helpers
  allRoutes.jsx        Application route definitions
  App.jsx              Application shell
  main.jsx             React entry point
public/                Static public assets
```

## Backend Integration

The shared Axios client is located in `src/api/axios.js`. It:

- Reads `VITE_API_URL`.
- Adds the stored bearer token to authenticated requests.
- Clears the token and redirects to `/login` after a `401` response.

The backend should expose the authentication, content, contact, upload, and media
endpoints consumed by `src/services/`.

For local development, keep the backend running and configure its CORS settings to
allow `http://localhost:5173` or the URL printed by Vite.

## Deployment

Build and deploy the static `dist/` directory to a static hosting provider such as
Vercel.

Set this environment variable in the hosting provider:

```env
VITE_API_URL=https://bluechalk-backend.vercel.app
```

Environment variables must be configured before the production build is created.

## Troubleshooting

- **API requests fail in development:** Verify `VITE_API_URL`, confirm the backend is
  running, and check the backend CORS configuration.
- **User is redirected to `/login`:** The bearer token may be missing or expired.
  Sign in again and verify `/api/auth/me`.
- **Environment variable changes do not load:** Restart `npm run dev`.
- **Media or uploaded images do not display:** Verify the backend's upload/media
  configuration and allowed image URL settings.
