# CLAUDE.md — e-commerce-platform

Polyglot microservices shop + Jenkins CI/CD. Overview, ports and layout: see `README.md`.
Jenkins setup: `jenkins/SETUP.md`. No secrets in this file — real values live in Jenkins
credentials (`dockerhub-creds`, `jwt-secret`, `db-root-pass`) and a local, git-ignored `.env`.

## Conventions

- Repo root = project root (it used to live at `~/CLAUDE/Aplications/ecommerce-platform/`;
  any path still mentioning that is stale).
- Dev: `docker compose up -d --build` (builds from source, dev defaults built in).
  CI/prod: `docker-compose.prod.yaml` (pulls `${DOCKER_REGISTRY}/<svc>:${IMAGE_TAG}`).
- Browser → frontend nginx → `/api/*` → api-gateway (JWT check) → services. No CORS anywhere;
  keep API calls same-origin (`/api`).
- `JWT_SECRET` must be identical in every service and ≥ 32 chars (user-service signs HS256).
- New service: add it to `SERVICES` + the `tests` map in `Jenkinsfile`, to both compose files,
  to the gateway's `SERVICES` map, and to the smoke tests.
- Never commit `node_modules/`, `dist/`, `target/`, `coverage/`, `.env` (see `.gitignore`).

## Status (2026-12-20)

- Repo cleanup done (generated files untracked, compose files fixed, frontend `/api` proxy,
  Jenkinsfile rewritten for repo-root layout) — **staged, not yet committed**.
- Jenkinsfile dry-run in a throwaway Jenkins + local registry: checkout → tests → build & push
  (9 images) → deploy → smoke tests **12/12 passed**. Result UNSTABLE only because of
  product-service tests. Real Docker Hub push (`santonix`) not yet exercised.
- Already implemented: cart + checkout, order status transitions (Go), admin/customer roles
  (Java, `PATCH /api/users/{id}/promote`), React frontend with admin pages,
  payment / shipping / notification services.

## Next steps (in order)

1. **Commit the staged cleanup** on `main` (one commit) and push.
2. **Change the leaked secrets** — the old DB root password and JWT secret are in git history
   (`CLAUDE_CONTEXT.md`, `application.yml` in the first commits). Set new values in the Jenkins
   credentials `db-root-pass` / `jwt-secret`. Optionally purge history (`git filter-repo`).
3. **Rebuild the real Jenkins** per `jenkins/SETUP.md` (image with `DOCKER_GID`, network
   `ecommerce-platform_ecommerce`, `/opt/ecommerce-platform` identity mount) and run the
   pipeline once with real credentials → confirm the push to Docker Hub and a green build.
4. **Fix product-service tests**: add `tests/conftest.py` with `auth_headers` and `db_session`
   fixtures (SQLite or a mocked session; tests currently fail at import by connecting to MySQL).
   Then remove `soft: true` for product-service in the `Jenkinsfile` so failures block.
5. **Add tests** where there are none: user-service (JUnit), cart / payment / shipping /
   notification (jest + supertest, same pattern as `api-gateway/src/__tests__`).
6. **Pin image tags in deploy**: set `IMAGE_TAG=$VERSION` in the Deploy stage instead of
   `latest`, so rollback = redeploy an older build number.
7. Jenkins multi-env pipeline (dev / staging / prod).
8. SonarQube (`infrastructure/docker/docker-compose.sonar.yaml`), blue-green, rollback,
   notifications.
9. Kubernetes / EKS — workflows in `infrastructure/eks-workflows/` need a `terraform/`
   directory and moving to `.github/workflows/` before they can run.
