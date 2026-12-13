# PulseWorks AI

PulseWorks AI is a React interface for managing tasks and users through the Express API.
The task board is the default protected page, with the original summary dashboard
available under Overview. Task creation, editing, deletion, search, and status
filters use the existing task API.

Login and signup currently use browser-local accounts and sessions; they are not
connected to the Users CRUD API and are not server-enforced authentication.
Do not use this prototype authentication as a security boundary or for production
accounts.

Task attachments, AI summaries, document search, and document Q&A are not
available because the current backend has no supporting endpoints. The task
detail screen labels these capabilities as unavailable rather than simulating
responses.

## Run locally

Start the backend in one terminal:

```sh
cd Backend
npm install
npm start
```

Start the frontend in another terminal:

```sh
cd frontend
npm install
npm run dev
```

The Vite development server proxies `/api` requests to `http://localhost:3000`.
The backend exposes task and user CRUD at both `/tasks` and `/api/tasks`, and
`/users` and `/api/users`. Task and user records are held in memory and reset
when the backend restarts.

## Verify

Run the API integration checks from `Backend`:

```sh
npm test
```

Build and lint the frontend from `frontend`:

```sh
npm run build
npm run lint
```
