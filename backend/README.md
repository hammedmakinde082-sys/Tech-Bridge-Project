# TechBridge Task API

## Run locally

From this directory, install dependencies once and start the server:

```sh
npm install
npm start
```

Open the site at <http://localhost:3000/> or the dashboard at <http://localhost:3000/dashboard/dashboard.html>. The Express server serves the website from `../frontend` and exposes its API on the same origin. The former `/programs/`, `/challenges/`, `/dashboard/`, and `/tasks/` page URLs redirect to their renamed HTML files.

## Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/tasks` | Return all internship tasks as a JSON array. |
| GET | `/api/tasks/:id` | Return one task as a JSON object, or `404` if it does not exist. |
| PUT | `/api/tasks/:id` | Update a task's status. Send JSON such as `{"status":"completed"}`. Accepted statuses are `completed`, `in-progress`, and `not-started`. |

Task data is stored in `data/tasks.json`. On Render, set the service root directory to `backend`, use `npm install` as the build command, and `npm start` as the start command.
