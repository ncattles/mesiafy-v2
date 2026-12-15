# CLAUDE.md: Mesiafy v2

Read this file before every task in this repo. It covers what the product is, the stack we use, what to port from v1, and how to work in this repo.

## What we're building

**Mesiafy** (mesiafy.com) is a social site for gaming clips.

- **v1**, which already exists ([ncattles/twitch-clip-app-new](https://github.com/ncattles/twitch-clip-app-new)), is a Flask app. You type a Twitch channel name and browse all of that channel's clips, with sorting by views or date and filtering by game or creator.
- **v2**, this repo, rebuilds v1 as a full-stack app and then adds social features:
  1. Search clips by channel, like v1 (milestone 1).
  2. Accounts, saved clips and collections, such as "Best clutches" (milestone 2).
  3. Profiles, follows, a home feed, likes and comments (milestone 3).
  4. An Explore page of trending clips from the last 7 days, filterable by game (milestone 3 or later).
- Clips are **embedded** from Twitch or YouTube. We don't host video. S3 uploads are a stretch goal.

This is a portfolio project for junior SWE applications. Clean code, tests, a clear README and a live deploy matter more than a long feature list.

## Learning mode (always on)

Norman is building this to learn, and he must be able to explain every line in an interview. Teach first and code second. These rules override any urge to finish quickly.

1. **Work in small slices.** Do one endpoint, one page, one migration or one component at a time. Never scaffold several features in one go. A slice should be small enough to review in about 10 minutes.
2. **Explain before you code.** At the start of each slice, say in a few sentences what you'll build, how it fits the architecture, and which design choice you're making and why (for example, why a DTO instead of returning the entity, or why keyset paging instead of offset). Name one alternative you considered. Wait for Norman to say go.
3. **Norman writes the first draft.** For each slice, describe the shape: the files, class and method names, and what each part must do. Point to the relevant docs. Then let Norman write it. Don't write the code yourself unless he asks for it, or he's stuck after trying.
4. **Review his draft. Don't replace it.** Comment on his code the way a senior engineer would in a PR review: what's correct, what's wrong, and why, with line references. Suggest the smallest change that fixes each issue and let him make it. Rewrite a piece only if he asks you to, and then explain the difference.
5. **Hints come in levels when he's stuck.** Give a conceptual hint first, then a pointer to the API or docs, then a partial snippet. A full solution comes last, and only if he asks.
6. **Quiz him before moving on.** When a slice is done and its tests pass, ask 2 or 3 short questions, like an interviewer would: why it works, what would break if X changed, and how it would scale. Correct any wrong answers and explain. Start the next slice only when he can answer them.
7. **Keep a learning log.** After each slice, add a short entry to `docs/LEARNING.md`: the date, what was built, the concepts it covered, any questions he got wrong, and the right answers. This becomes his interview prep.
8. **Boilerplate is the exception.** You may write generated or config-only files yourself (Gradle setup, `docker-compose.yml`, Tailwind config, CI YAML), but walk through what each part does.

## Stack

| Layer | Choice |
|---|---|
| Backend | Java 21, Spring Boot (latest stable): Web, Validation, Data JPA, Security (from milestone 2), Actuator |
| Build | Gradle (Kotlin DSL) |
| Database | PostgreSQL, with Flyway migrations. Hibernate `ddl-auto` stays at `validate`, never `update`. |
| Frontend | Next.js (App Router), TypeScript in strict mode, Tailwind CSS |
| Tests | JUnit 5 with Testcontainers (Postgres), and MockMvc or RestClient for API tests. Frontend: Vitest with React Testing Library, plus Playwright for end-to-end tests. |
| Local dev | `docker compose up` starts Postgres, the backend and the frontend |
| CI/CD | GitHub Actions: lint, test, build, then push an image tagged with the commit SHA, then deploy |
| Infra | Terraform on AWS: start on the existing EC2 box behind nginx, with RDS and ECS as optional later steps |

Check the current stable versions when you scaffold. Don't copy version numbers from memory.

## Repo layout

```
backend/    Spring Boot app (package com.mesiafy)
frontend/   Next.js app
infra/      terraform/, nginx/, docker-compose.prod.yml
.github/workflows/
docs/       architecture diagram, ADRs, test notes
```

## Porting from v1 (twitch-clip-app-new)

v1 is the reference, not the source: rewrite its logic in Java and React, don't translate it line by line.

| v1 location | What it does | v2 home |
|---|---|---|
| `app.py:14-22`, `28-43` (`refresh_token`, `twitch_get`) | Gets an app access token (client credentials) and retries once after refreshing the token on a 401 | `TwitchClient` (Spring `RestClient`). Fetch the token lazily on first use, cache it in memory, and refresh it on a 401 or when it expires. **Never fetch it at startup.** v1 does that at import time (`app.py:18`), so the app can't start while Twitch is down. |
| `app.py:45-59` `get_broadcaster_id` | `GET /helix/users?login=`, returning `None` when the channel isn't found | `TwitchClient.findUserByLogin`, which returns an `Optional` and maps to a 404 in the API |
| `app.py:62-91` `fetch_all_clips` | Follows the `pagination.cursor` through `/helix/clips` | `TwitchClient.fetchClips`, with a page cap (for example 1,000 clips) and a log line when the cap is hit |
| `app.py:101-130` `enrich_clips_with_game_names` | Looks up game names for all unique `game_id`s in one call to `/helix/games?id=…` | Store games in a `games` table. Fetch only the IDs we don't have yet, in batches of up to 100. |
| `app.py:94-99`, `133-140` | Date and duration formatting | Done on the frontend. The API returns ISO timestamps and duration in seconds. |
| `app.py:159-169` and `static/js/pagination.js` (sorting, filtering, paging) | Sends **every** clip to the browser, which sorts and pages them | SQL: `ORDER BY`, `WHERE`, `LIMIT/OFFSET` (or keyset) on the API. The frontend sends query params only. |
| `templates/channels.html`, `static/css/channels.css`, `index.css`, `static/images/m.png` | The look: the controls bar, the clip-card grid, and the card fields (thumbnail, duration, title, views, game, creator, date) | React components (`ClipCard`, `ClipGrid`, `ControlsBar`, `Pagination`) with the same layout, rebuilt in Tailwind |
| `app.py:211-216` `/health` | Health check | Spring Actuator `/actuator/health` |
| `docs/playwright-test-run-2026-02-27.md` | Manual Playwright scenarios: landing page, empty submit, invalid channel, clips page | Turn these into Playwright specs in CI |
| `Dockerfile`, `gunicorn.conf.py`, `nginx.conf`, `docker-compose.yml` | Container setup and reverse proxy (gzip, static files, TLS via Let's Encrypt) | Multi-stage Dockerfiles for `backend/` and `frontend/`, and nginx proxying `/api` to Spring and everything else to Next.js |
| `.github/workflows/deploy.yml` | Builds, then deploys over SSH, then pings `/health` | Kept, but restructured (see below) |
| `terraform/main.tf` | EC2, security group, Elastic IP, Route 53 records | `infra/terraform/`, with the fixes below |

## Infra cleanups (do these, and note each one in the README)

1. **SSH open to the world.** In `terraform/main.tf:40-44`, port 22 allows `0.0.0.0/0`, even though `data.aws_ssm_parameter.home_ip` (line 16) is read and never used. Use `["${data.aws_ssm_parameter.home_ip.value}/32"]`, or drop SSH and use SSM Session Manager.
2. **Deploying before testing.** In `deploy.yml`, the jobs run build → deploy → test, and the only test is a curl to `/health` after the deploy. In v2, tests must pass before the image is built, and the deploy needs the build. Keep the post-deploy smoke check.
3. **`:latest` tags.** Tag images with `${{ github.sha }}` and deploy that exact tag, so a rollback means redeploying the previous SHA.
4. **Hard-coded IDs.** `subnet_id` (line 58), the Route 53 `zone_id` (lines 92 and 100) and the AMI ID are literals. Move them to variables or data sources.
5. **Secrets.** Keep `TWITCH_CLIENT_ID`, `TWITCH_CLIENT_SECRET` and the DB credentials in env vars or GitHub secrets, never in code. Commit a `.env.example`, never a real `.env`.
6. Remove debug `print` logging like v1's. Use SLF4J with log levels instead.

## Milestone 1: match v1 on the new stack (about 2 weeks)

Done means mesiafy.com serves v2 with the same features as v1, from Postgres, with green CI.

1. **Scaffold.** Create `backend/` (Spring Initializr: Web, JPA, Validation, Actuator, Flyway, PostgreSQL driver, Testcontainers), `frontend/` (`create-next-app` with TypeScript, Tailwind and ESLint), and a root `docker-compose.yml` with Postgres. Running `docker compose up` brings up all three.
2. **Schema (Flyway `V1__init.sql`).**
   - `channels(id, twitch_id UNIQUE, login UNIQUE, display_name, clips_fetched_at)`
   - `games(id, twitch_id UNIQUE, name)`
   - `clips(id, twitch_id UNIQUE, channel_id FK, game_id FK NULL, title, creator_name, view_count, duration_seconds, thumbnail_url, url, embed_url, created_at)`
   - Indexes on `clips(channel_id, view_count)`, `clips(channel_id, created_at)` and `clips(channel_id, game_id)`.
3. **TwitchClient.** Token caching and refresh, user lookup, paged clip fetching and batched game lookup, as described in the porting table. Unit-test it with a mocked HTTP server (MockRestServiceServer or WireMock).
4. **Ingest service.** `ClipSyncService.syncIfStale(login)`: when `clips_fetched_at` is missing or older than 1 hour (configurable), fetch the clips from Twitch and upsert them, plus any new games, in one transaction.
5. **API.**
   - `GET /api/channels/{login}/clips?sort=views|date&dir=asc|desc&game=&creator=&page=&size=20` returns `{ items, page, size, totalItems, totalPages }`.
   - `GET /api/channels/{login}/filters` returns the distinct games and creators for the dropdowns.
   - An unknown channel gets a 404 in the RFC 7807 problem format. Validate params, capping `size` at 100.
6. **Frontend.** A home page with the channel search box, and a `/[channel]` page with the controls bar, clip grid and pagination. URL query params drive state, so links can be shared. Loading, empty and error states should match v1's messages.
7. **Tests.** Repository and API integration tests with Testcontainers Postgres, component tests for `ClipCard` and `ControlsBar`, and Playwright specs for the four v1 scenarios.
8. **CI.** On a PR: backend tests, frontend lint, typecheck and tests, and the Playwright run against compose. On `main`: the same, then build and push SHA-tagged images, deploy, and run the smoke check.
9. **Deploy.** Same EC2 box and nginx, with the infra cleanups applied. Postgres runs in a container with a named volume and a nightly `pg_dump` to S3 (RDS can come later).
10. **README.** Screenshots, an architecture diagram, how to run locally, and a "v1 → v2" section explaining why the rewrite happened and what changed (SQL-side paging, caching, tests in CI, the infra fixes).

## Milestone 2 preview (not part of milestone 1)

Spring Security with JWT (or Log in with Twitch), a `users` table, saved clips, and public or private collections.

## Conventions

- **Backend packages** are organized by feature: `com.mesiafy.clips`, `.channels`, `.twitch`, `.common`. Each one has a controller, a service and a repository. Controllers stay thin and return DTOs (Java records), never JPA entities.
- **Use constructor injection only**, with no field `@Autowired`. Config lives in `application.yml` and is bound with `@ConfigurationProperties`.
- **Errors** go through one `@RestControllerAdvice` that returns `ProblemDetail`.
- **Every schema change is a new Flyway migration.** Never edit one that has already been applied.
- **Frontend:** use server components by default and add `"use client"` only for interactive pieces. Keep the API client in `frontend/lib/api.ts` with typed responses. Don't use `any`.
- **Tests come with the change.** Every endpoint gets an integration test, and every bug fix gets a regression test.
- **Git:** short-lived branches (`feat/…`, `fix/…`, `chore/…`), Conventional Commit messages, and PRs into `main` that are small enough to review in 10 minutes. CI must be green before merging.
- **Formatting:** Spotless (google-java-format) for the backend, and Prettier and ESLint for the frontend. CI fails on formatting errors.
- **Don't** add features outside the current milestone, store video, scrape sites against their terms, or commit secrets.
