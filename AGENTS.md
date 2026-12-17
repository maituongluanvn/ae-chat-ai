
# ae-chat AI - Project Instructions

## Project Overview

ae-chat-ai is a ChatGPT-like AI chat application.

The project is a TypeScript monorepo using Bun.

## Technology Stack

- The repository name: https://github.com/maituongluanvn/ae-chat-ai
- Runtime and package manager: Bun
- Monorepo: Turborepo
- Frontend: Next.js App Router
- Backend: NestJS with Fastify
- Database: PostgreSQL
- ORM: Prisma
- Validation: Zod
- AI inference: Cloudflare Workers AI
- AI streaming: SSE
- Deployment: Cloudflare and Railway

## Architecture Rules

- Use a modular monolith for the NestJS backend.
- Keep controllers thin.
- Put business logic in services.
- Keep database access in repositories or clearly defined data-access services.
- Keep AI provider SDKs behind provider adapters.
- Do not expose provider credentials to the frontend.
- Do not couple the frontend directly to Cloudflare AI.
- Use shared types and validation packages only when needed.

## TypeScript Rules

- Enable strict TypeScript.
- Avoid `any`.
- Prefer explicit interfaces and types.
- Use async/await.
- Keep code simple and maintainable.

## Coding Rules

- Use English for code comments.
- Do not introduce unnecessary abstractions.
- Do not add dependencies without explaining why.
- Do not implement features outside the current task.
- Preserve existing working functionality.

## Testing Rules

- Add tests for business logic.
- Add tests for error cases.
- Run lint, typecheck, tests and build before completing a task.
- Never claim a test passed unless it was actually executed.

## Workflow

Before implementation:

1. Inspect the repository.
2. Explain the implementation plan.
3. Identify files that will be created or changed.

After implementation:

1. Run relevant checks.
2. Report changed files.
3. Report commands executed.
4. Report known issues and follow-up tasks.
