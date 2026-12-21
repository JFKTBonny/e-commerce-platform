# e-commerce-platform

Polyglot microservices e-commerce platform with a Jenkins CI/CD pipeline.

| Service              | Stack               | Port | Database     |
|----------------------|---------------------|------|--------------|
| frontend             | React + Vite, nginx | 80   | —            |
| api-gateway          | Node.js / Express   | 3000 | —            |
| user-service         | Java / Spring Boot  | 8081 | `users_db`   |
| product-service      | Python / FastAPI    | 8082 | `products_db`|
| order-service        | Go                  | 8083 | `orders_db`  |
| cart-service         | Node.js / Express   | 8085 | `cart_db`    |
| payment-service      | Node.js / Express   | 8086 | `orders_db`  |
| shipping-service     | Node.js / Express   | 8087 | `orders_db`  |
| notification-service | Node.js / Express   | 8088 | `orders_db`  |
| mysql                | MySQL 8.0           | —    | schema: `infrastructure/docker/init-db.sql` |

The browser only talks to the frontend; nginx proxies `/api/*` to the gateway, which
validates the JWT and forwards to the right service.

## Run locally

```bash
cp .env.example .env          # optional — sensible dev defaults are built in
docker compose up -d --build
open http://localhost         # UI
curl http://localhost:3000/health
```

Frontend dev server with hot reload (proxies `/api` to `localhost:3000`):

```bash
cd frontend && npm ci && npm run dev    # http://localhost:5173
```

API examples: [docs/api-curl-examples.md](docs/api-curl-examples.md).

## Layout

```
frontend/                      React SPA + nginx config
services/<name>/               one folder per microservice (own Dockerfile)
infrastructure/docker/         init-db.sql, SonarQube compose
infrastructure/eks-workflows/  GitHub Actions for EKS (need a terraform/ dir — not wired up yet)
jenkins/                       Jenkins image + SETUP.md
docs/                          API examples and study notes
docker-compose.yaml            dev: builds from source
docker-compose.prod.yaml       CI/prod: pulls ${DOCKER_REGISTRY}/<service>:${IMAGE_TAG}
Jenkinsfile                    test → build & push → deploy → smoke test
```

## CI/CD

See [jenkins/SETUP.md](jenkins/SETUP.md). The pipeline only tests/builds services whose
folder changed (any change to compose files, `Jenkinsfile` or `infrastructure/` rebuilds all),
then deploys with `docker-compose.prod.yaml` and runs smoke tests through the gateway.

## Known gaps

- `product-service` tests reference `auth_headers` / `db_session` fixtures that don't exist
  yet (no `conftest.py`); CI marks that stage UNSTABLE instead of failing.
- `user-service` has no tests.
- The EKS workflows expect a `terraform/` directory that isn't in this repo.
