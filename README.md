# TechBridge

The project is split into a static frontend and an Express API:

```text
frontend/          Static site, organized into feature directories
  home/            Homepage
  programs/        Programs page (programs.html)
  challenges/      Challenges page (challenges.html) and its JavaScript
  dashboard/       Dashboard page (dashboard.html) and its JavaScript
  tasks/           Internship roadmap page (tasks.html) and its JavaScript
backend/           Express API and task data
netlify.toml       Netlify publish directory and API proxy
```

## Deploy

- **Netlify:** publish settings are in `netlify.toml`; the site is served from `frontend/`, and `/api/*` requests are proxied to the Render service.
- **Render:** set the service root directory to `backend`, the build command to `npm install`, and the start command to `npm start`.

## Run locally

From `backend/`, run `npm install` once and then `npm start`. Open <http://localhost:3000/dashboard/dashboard.html>.
