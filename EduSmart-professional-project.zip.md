# EduSmart – Student Study Planner

EduSmart is a responsive student workspace for learners at NACOE and other institutions. This project includes a functional browser-based starter application with course registration, study tasks, timetable slots, notes, a starter quiz, a searchable personal notes library, profile settings and a secure server-side EduAI endpoint.

## Requirements
- Node.js 20.19+ (or a compatible current LTS)
- npm
- A Cloudflare account for deployment

## Run locally
```bash
npm install
npm run dev
```

## Validate and build
```bash
npm run lint
npm run build
```

## Deploy to Cloudflare Workers
```bash
npm run build
npx wrangler deploy
```

The site can be deployed as a static React app with the Worker API. Configure the Workers AI binding in the Cloudflare dashboard (Workers & Pages → your Worker → Settings → Bindings → Workers AI, binding name `AI`) to enable live EduAI responses. The API accepts `POST /api/ai` with JSON `{ "question": "...", "course": "...", "level": "..." }`. The model defaults to `@cf/meta/llama-3.1-8b-instruct` and can be overridden with the `AI_MODEL` Worker variable.

## Database and multi-user readiness
A starter Cloudflare D1 schema is provided at `migrations/0001_initial_schema.sql`. Create a D1 database and apply the migration before building database-backed account features:
```bash
npx wrangler d1 create edusmart-db
npx wrangler d1 execute edusmart-db --remote --file=migrations/0001_initial_schema.sql
```
Then add the returned database ID to `wrangler.json` under `d1_databases` with binding name `DB` and database name `edusmart-db`.

**Important current limitations:** Student profile, courses, tasks, timetable entries and notes currently persist in the browser's local storage on that device only. They do not synchronize between devices or students. The included D1 schema is a foundation, not a completed data API. Student registration, secure login, password reset, per-user authorization, shared file uploads, admin controls and production-grade multi-user synchronization still require implementation and security testing. Do not advertise these as available until completed. Do not store passwords in local storage or plaintext.

## Features currently included
- NACOE and general-institution student profile fields
- Add, list and remove courses
- Create, complete and delete study tasks with dates and duration
- Add and remove weekly timetable entries
- Create, search and delete personal notes
- Starter multiple-choice revision quiz with score feedback
- Personal notes library view
- Dark mode and responsive navigation
- Server-side EduAI endpoint with clear setup errors when AI is not configured
- D1 database schema foundation
