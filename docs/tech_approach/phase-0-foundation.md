# Tech Phase 0: Foundation

## Tech_0.1 Repository
- **Tech_0.1.1** `src/app` holds thin routes. `src/modules/<name>` holds domain code, imported only through `index.ts`.
- **Tech_0.1.2** TypeScript strict. CI runs lint, type check, tests and a migration check.

## Tech_0.2 Environments
- **Tech_0.2.1** Separate database and secrets per environment. `.env.example` lists names only.
