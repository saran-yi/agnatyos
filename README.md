# አግናጥዮስ አብነት School

Online student registration platform for አግናጥዮስ አብነት School, built with React, TanStack Start, TypeScript, Tailwind CSS, and Zod.

## Local Development

```sh
npm install
npm run dev
```

The development server runs at `http://localhost:3000`.

## Scripts

- `npm run dev` — start the development server
- `npm run build` — build for production (supports Node server and Vercel)
- `npm run lint` — run Oxlint checks
- `npm test` — run unit and routing tests with Vitest

## Environment Variables

Copy `.env.example` to `.env` and fill in your credentials if connecting Supabase storage and Resend email notifications:

- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` — server-side registration storage and photo uploads
- `RESEND_API_KEY`, `RESEND_FROM_EMAIL` — admin email notifications on registration
- `DATABASE_URL` — PostgreSQL connection string for Drizzle migrations
