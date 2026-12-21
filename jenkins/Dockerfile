FROM jenkins/jenkins:lts
USER root

# GID of /var/run/docker.sock on the HOST — check with: stat -c %g /var/run/docker.sock
# Build with: docker build --build-arg DOCKER_GID=$(stat -c %g /var/run/docker.sock) -t jenkins-docker jenkins/
ARG DOCKER_GID=137

# 1. Prerequisites
RUN apt-get update && apt-get install -y --no-install-recommends \
        lsb-release ca-certificates curl gnupg \
    && rm -rf /var/lib/apt/lists/*

# 2. Docker CLI + Compose v2 plugin (provides `docker compose`)
RUN curl -fsSLo /usr/share/keyrings/docker-archive-keyring.asc \
        https://download.docker.com/linux/debian/gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.asc] \
        https://download.docker.com/linux/debian $(lsb_release -cs) stable" \
        > /etc/apt/sources.list.d/docker.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends docker-ce-cli docker-compose-plugin \
    && rm -rf /var/lib/apt/lists/*

# 3. Let the jenkins user talk to the mounted Docker socket
RUN (getent group docker || groupadd -g ${DOCKER_GID} docker) \
    && groupmod -g ${DOCKER_GID} docker \
    && usermod -aG docker jenkins

USER jenkins
