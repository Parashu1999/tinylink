# TinyLink

Next.js + Prisma Tiny URL project scaffold prepared for the TinyLink take-home assignment.

## Setup (local)

1. Copy `.env.example` to `.env` and set `DATABASE_URL`.
2. `npm install`
3. `npx prisma generate`
4. `npx prisma migrate dev --name init`
5. `npm run dev`

## Endpoints required by autograder

- GET /healthz
- POST /api/links
- GET /api/links
- GET /api/links/:code
- DELETE /api/links/:code
- GET /:code (302 redirect)

