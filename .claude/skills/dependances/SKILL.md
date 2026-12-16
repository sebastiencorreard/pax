---
name: dependances
description: Mettre à jour une dépendance backend (requirements.txt) ou frontend (npm), et vérifier que la mise à jour a bien pris. Utiliser dès qu'une dépendance est ajoutée, retirée ou changée de version, ou pour comprendre les contrôles automatiques (dependabot, pip-audit, npm audit) et les avis de sécurité ignorés.
---

# Mettre à jour une dépendance

### Applying an upgrade — rebuild, never restart

A `restart` reuses the container's own packages. Both stacks hide a stale
install in a way that makes a verification look green when it tested nothing:

```bash
# Backend — after editing backend/requirements.txt
docker compose build backend && docker compose up -d backend
docker compose exec -T backend pytest tests/ -q
```
`pip install -r requirements.txt` inside a live container keeps whatever is
already installed, so a dependency that is *used but not declared* stays
invisible. That is how `email-validator` — pulled implicitly by FastAPI 0.111,
no longer by 0.141 — only surfaced on a full image rebuild, as an ImportError
on the `auth` router at startup.

**A PR merged from Dependabot is not an upgrade applied.** SQLAlchemy 2.1.0
(`c27f2b35`, 2026-09-28) went to `main` without a local rebuild and broke two
things that only a fresh image shows — CI stayed red three commits before
anyone looked:
- `greenlet` is no longer pulled by default: declare `sqlalchemy[asyncio]`,
  or the async engine dies on import (`ModuleNotFoundError: greenlet`);
- a bare `postgresql://` now means `psycopg` (v3), not `psycopg2`: Alembic's
  sync URL must name its driver (`postgresql+psycopg2://`, `migrations/env.py`).
The `pip-audit` job must also run the image's Python (3.14): 2.1 requires
≥ 3.11, and under 3.10 pip cannot even resolve the file.

```bash
# Frontend
cd frontend && npm install <pkg>@<version> && cd ..
docker compose build frontend
docker compose down frontend && docker compose up -d frontend   # `restart` is NOT enough
```
`/app/node_modules` is an **anonymous volume** (`docker-compose.override.yml`),
so a `restart` keeps the image's original packages and host-side `npm install`
never reaches the running app. Only `down` drops the volume.

For a non-trivial upgrade, add the corpus regression (backend) and
`cd frontend && npx playwright test`. The e2e suite **passes 37 / 0 failures**
(2 skipped) since it was put back in step on 2026-09-06 — this page long said
«17 pre-existing failures», which stopped being true then. `CLAUDE.md` carries
the live baselines for lint / typecheck / e2e; read them there rather than
here, so one number has one home. Its accounts (`eleve@pax.fr` / `eleve1234`,
`prof@pax.fr` / `prof1234`) must exist in the DB.

**Check the installed version, not the command's exit code.** A
`docker compose build backend` can return 0 while the container still runs the
old packages — seen on 2026-09-21, where sqlalchemy/alembic/uvicorn stayed put
and only `cryptography` moved, because it is pinned `>=` and floats on its own.
Trusting that one package would have validated three upgrades that were never
installed, with a green test suite proving nothing:

```bash
docker compose exec -T backend python3 -c \
  "import sqlalchemy, alembic, uvicorn; print(sqlalchemy.__version__, alembic.__version__, uvicorn.__version__)"
docker compose exec -T frontend node -e "console.log(require('vue/package.json').version)"
```

**A major that forces a duplicated toolchain is a migration, not an upgrade.**
TypeScript 7 (PR #60, 2026-09-21) is green in CI but seven `@typescript-eslint/*`
packages cap it at `<6.1.0`: the bump only lands by installing a **second,
nested TypeScript**, so eslint and `vue-tsc` would no longer judge the same
language and the 69-error typecheck baseline would lose its meaning. Held until
`@typescript-eslint` accepts TS 7 — same reasoning as the ignored
`nuxt`/`pinia`/`@vueuse` majors. PR #60 was closed on 2026-09-28 and the
`typescript` major joined the `ignore` list of `dependabot.yml`; the
`vigie-typescript` job of `dependencies.yml` (scheduled runs only) opens an
issue the day the published `@typescript-eslint/typescript-estree` accepts
7.0.0 — that is the signal to remove the `ignore` and retry.

### Automated checks

`.github/dependabot.yml` (weekly PRs) and `.github/workflows/dependencies.yml`
(`pip-audit` + `npm audit`) — **both inert until `.github/` reaches the default
branch**: Dependabot reads its config there, and scheduled workflows only run
from it. Same check locally, GitHub-free: `./scripts/check-deps.sh [backend|frontend]`,
exit 1 on a blocking advisory.

Backend minor/patch updates are **grouped into one PR** on purpose: FastAPI pins
starlette and pydantic follows FastAPI, so split PRs could never be green.
`nuxt` / `pinia` / `@vueuse` majors are ignored — migrations, not upgrades.

No advisory is ignored. `PYSEC-2026-1325` (`ecdsa`, Minerva) was, until
2026-12-16: unfixable upstream, unreachable under HS256. Then
`python-jose` — the only thing pulling `ecdsa` — got PYSEC-2026-4298, again
with no fix release, and CI stayed red ten weeks unnoticed. It was replaced by
**PyJWT**, which needs nothing extra for HS256. Lesson: an unmaintained
dependency accumulates ignores; replace it rather than adding a second one.

**`overrides.tar` in `frontend/package.json`** (2026-12-16) — JSON takes no
comment, so it lives here. Every `tar` 7.x carries advisories (`<=8.0.1`), and
`@mapbox/node-pre-gyp` 2.0.3 (via nuxt → nitropack → `@vercel/nft`) pins
`^7.4.0`, so there is no fix upstream. Forced to `^8.1.9`; the prod build
(`--target prod`, the only place nft runs) passes. **Remove it once
node-pre-gyp accepts tar 8.**

`npm audit fix` is not the tool for such a case: it rewrote ~2 000 lockfile
lines, dropped 12 `libc` fields, and left the audit red. Fix the offending
package by name (`npm update <pkg> --package-lock-only`, or an override), then
check that the lock diff stays small and `git diff package-lock.json | grep -c
'^-\s*"libc"'` is 0.
