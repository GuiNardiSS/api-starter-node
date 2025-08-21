# api-starter-node
Production-ready REST API template with TypeScript, Fastify, Prisma (PostgreSQL), Auth (JWT), Validation (Zod), OpenAPI/Swagger, Testing (Vitest), and CI (GitHub Actions).

## Features
- Fastify + TypeScript + ESLint + Prettier
- Prisma + PostgreSQL (docker-compose)
- Auth (JWT), RBAC-ready, request validation (Zod)
- OpenAPI docs at `/docs`
- Test coverage with Vitest & supertest
- CI: lint, typecheck, test, build, security (npm audit)

## Quickstart
```bash
cp .env.example .env
docker compose up -d db
npm i
npm run prisma:migrate
npm run dev
