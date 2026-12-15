# Contributing

## Setup
```bash
docker compose up -d
docker compose run --rm django-migrate
cd frontend && npm ci
```
See the README and `docs/` for configuration.

## Workflow
1. Branch from `develop` using `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>`, `test/<topic>` or `ci/<topic>`.
2. Keep commits small and use [Conventional Commits](https://www.conventionalcommits.org/)
   (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`).
3. Run the checks before pushing:
```bash
docker compose run --rm --entrypoint "" django-migrate python manage.py test
cd frontend && npx tsc --noEmit -p tsconfig.app.json && npm test
```
4. Open a pull request into `develop` using the template. CI must pass and review comments (including CodeRabbit's) should be addressed before merging.

## Tests
- Backend tests live in each app's `tests/` package (Django test runner).
- Frontend unit tests use Vitest; end-to-end tests use Playwright (`frontend/e2e/`).
- Add or update a test for every bug fix and new feature.

## Security
Never commit `.env*` files, credentials or database dumps. Report vulnerabilities privately rather than in a public issue.
