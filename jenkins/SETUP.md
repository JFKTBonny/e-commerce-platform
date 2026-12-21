# Jenkins setup (Docker-outside-of-Docker)

Jenkins runs in a container and drives the host's Docker daemon via the mounted socket.

## 1. Build the Jenkins image (Docker CLI + compose plugin included)

```bash
docker build \
  --build-arg DOCKER_GID=$(stat -c %g /var/run/docker.sock) \
  -t jenkins-docker jenkins/
```

## 2. Prepare host directories

```bash
mkdir -p ~/jenkins_home
sudo chown -R 1000:1000 ~/jenkins_home          # jenkins runs as uid 1000

# Where the pipeline's Deploy stage writes docker-compose.prod.yaml + init-db.sql
sudo mkdir -p /opt/ecommerce-platform
sudo chown -R 1000:1000 /opt/ecommerce-platform
```

## 3. Create the network and run Jenkins

The smoke tests reach services by name (`api-gateway`, `frontend`, ...), so Jenkins must
be on the compose network. Create it up front so Jenkins can join before the first deploy:

```bash
docker network create ecommerce-platform_ecommerce 2>/dev/null || true

docker run -d \
  --name jenkins \
  --network ecommerce-platform_ecommerce \
  -p 8084:8080 -p 50000:50000 \
  -v ~/jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /opt/ecommerce-platform:/opt/ecommerce-platform \
  --restart unless-stopped \
  jenkins-docker
```

> `/opt/ecommerce-platform` **must be mounted at the same path** inside Jenkins: compose
> bind mounts (e.g. `init-db.sql`) are resolved by the *host* daemon. To use a different
> directory, mount it identically and set a global Jenkins env var `DEPLOY_DIR`.

If the network was first created by `docker compose` instead, compose may warn that it
wasn't created by compose — that's harmless.

## 4. Verify Docker access from Jenkins

```bash
docker exec jenkins docker ps
docker exec jenkins docker compose version
```

No `chmod 666 /var/run/docker.sock` is needed when `DOCKER_GID` matches the host.

## 5. Jenkins credentials the pipeline expects

| ID               | Type                | Used for                     |
|------------------|---------------------|------------------------------|
| `dockerhub-creds`| Username/password   | `docker login` + push        |
| `jwt-secret`     | Secret text (>=32 chars) | `JWT_SECRET` for all services |
| `db-root-pass`   | Secret text         | MySQL root password          |

Pipeline job: point it at this repo with Script Path `Jenkinsfile` (repo root).
