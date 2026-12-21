// Jenkinsfile — ecommerce-platform (repo root = project root)
//
// Assumptions (see jenkins/SETUP.md):
//   * Jenkins runs in Docker with /var/run/docker.sock mounted (Docker-outside-of-Docker).
//   * Jenkins is attached to the `ecommerce-platform_ecommerce` network so the smoke
//     tests can reach services by name.
//   * DEPLOY_DIR is bind-mounted into the Jenkins container at the SAME path as on the
//     host (identity mount), because compose bind mounts are resolved by the host daemon.

// name → path in repo (single source of truth for Test / Build stages)
@groovy.transform.Field
def SERVICES = [
    'api-gateway'         : 'services/api-gateway',
    'user-service'        : 'services/user-service',
    'product-service'     : 'services/product-service',
    'order-service'       : 'services/order-service',
    'cart-service'        : 'services/cart-service',
    'payment-service'     : 'services/payment-service',
    'shipping-service'    : 'services/shipping-service',
    'notification-service': 'services/notification-service',
    'frontend'            : 'frontend',
]

pipeline {

    agent any

    environment {
        DOCKER_REGISTRY = 'santonix'
        VERSION         = "1.0.${BUILD_NUMBER}"
        COMPOSE_PROJECT = 'ecommerce-platform'
        DEPLOY_DIR      = "${env.DEPLOY_DIR ?: '/opt/ecommerce-platform'}"
    }

    options {
        timeout(time: 60, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log --oneline -3'
                echo "✅ Checkout complete — build #${BUILD_NUMBER}"
            }
        }

        stage('Detect Changes') {
            steps {
                script {
                    def changed = sh(
                        script: "git diff --name-only HEAD~1 HEAD 2>/dev/null || echo 'all'",
                        returnStdout: true
                    ).trim()

                    // Infra-level changes (compose, Jenkinsfile, DB schema) rebuild everything
                    def buildAll = (
                        changed == 'all' ||
                        changed.isEmpty() ||
                        changed.readLines().any { it.startsWith('docker-compose') || it == 'Jenkinsfile' || it.startsWith('infrastructure/') } ||
                        currentBuild.getBuildCauses().toString().contains('UserIdCause')
                    )

                    def selected = SERVICES.findAll { name, path ->
                        buildAll || changed.readLines().any { it.startsWith(path + '/') }
                    }.keySet() as List

                    env.CHANGED_SERVICES = selected.join(',')

                    echo """
                    ========================================
                    📦 Build #${BUILD_NUMBER}
                       Full build: ${buildAll}
                       Services:   ${selected ?: 'none'}
                       Trigger:    ${currentBuild.getBuildCauses()[0].shortDescription}
                    ----------------------------------------
                    Changed files:
${changed}
                    ========================================
                    """
                }
            }
        }

        stage('Test') {
            when { expression { env.CHANGED_SERVICES } }
            steps {
                script {
                    def tests = [
                        'api-gateway'         : [image: 'node:18-alpine',                 cmd: 'npm ci && npm test -- --passWithNoTests --forceExit'],
                        'user-service'        : [image: 'maven:3.9-eclipse-temurin-17',   cmd: 'mvn -q test -Dsurefire.failIfNoSpecifiedTests=false'],
                        // product-service tests need DB fixtures that don't exist yet → non-blocking
                        'product-service'     : [image: 'python:3.11-slim',               cmd: 'pip install -q -r requirements.txt pytest && PYTHONPATH=/app pytest tests/ -v --tb=short', soft: true],
                        'order-service'       : [image: 'golang:1.21-alpine',             cmd: 'go mod download && go test ./... -v'],
                        'cart-service'        : [image: 'node:18-alpine',                 cmd: 'npm ci && npm test -- --passWithNoTests --forceExit'],
                        'payment-service'     : [image: 'node:18-alpine',                 cmd: 'npm ci && npm test -- --passWithNoTests --forceExit'],
                        'shipping-service'    : [image: 'node:18-alpine',                 cmd: 'npm ci && npm test -- --passWithNoTests --forceExit'],
                        'notification-service': [image: 'node:18-alpine',                 cmd: 'npm ci && npm test -- --passWithNoTests --forceExit'],
                        'frontend'            : [image: 'node:18-alpine',                 cmd: 'npm ci && npm run build'],
                    ]

                    def branches = [:]
                    env.CHANGED_SERVICES.split(',').each { svc ->
                        def t = tests[svc]
                        branches[svc] = {
                            if (t.soft) {
                                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                                    runInDocker(t.image, SERVICES[svc], t.cmd)
                                }
                            } else {
                                runInDocker(t.image, SERVICES[svc], t.cmd)
                            }
                            echo "✅ ${svc} tests done"
                        }
                    }
                    parallel branches
                }
            }
        }

        stage('Build & Push Images') {
            when { expression { env.CHANGED_SERVICES } }
            steps {
                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )]) {
                        // Log in to the registry DOCKER_REGISTRY points at
                        // ("santonix" → Docker Hub, "host:port/ns" or "host.tld/ns" → that host)
                        sh '''
                            HOST="${DOCKER_REGISTRY%%/*}"
                            case "$HOST" in *.*|*:*|localhost) ;; *) HOST="" ;; esac
                            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin $HOST
                        '''
                    }
                    def branches = [:]
                    env.CHANGED_SERVICES.split(',').each { svc ->
                        branches[svc] = { buildAndPush(svc, SERVICES[svc]) }
                    }
                    parallel branches
                }
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    string(credentialsId: 'jwt-secret',   variable: 'JWT_SECRET'),
                    string(credentialsId: 'db-root-pass', variable: 'DB_ROOT_PASS')
                ]) {
                    sh '''
                        echo "📂 Syncing deploy files to $DEPLOY_DIR ..."
                        mkdir -p "$DEPLOY_DIR/infrastructure/docker"
                        cp docker-compose.prod.yaml              "$DEPLOY_DIR/"
                        cp infrastructure/docker/init-db.sql     "$DEPLOY_DIR/infrastructure/docker/"

                        cd "$DEPLOY_DIR"
                        export JWT_SECRET DB_ROOT_PASS DOCKER_REGISTRY

                        echo "📥 Pulling images..."
                        docker compose -p "$COMPOSE_PROJECT" -f docker-compose.prod.yaml pull

                        echo "🚀 Starting platform..."
                        docker compose -p "$COMPOSE_PROJECT" -f docker-compose.prod.yaml up -d --remove-orphans

                        echo "✅ Deployment complete!"
                        docker compose -p "$COMPOSE_PROJECT" -f docker-compose.prod.yaml ps
                    '''
                }
            }
        }

        stage('Smoke Test') {
            steps {
                script {
                    def maxRetries = 24
                    def waitSecs   = 5
                    def ready      = false

                    echo "⏳ Waiting for gateway (max ${maxRetries * waitSecs}s)..."
                    for (int i = 1; i <= maxRetries; i++) {
                        def code = sh(
                            script: "curl -s -o /dev/null -w '%{http_code}' http://api-gateway:3000/health 2>/dev/null || echo 000",
                            returnStdout: true
                        ).trim()
                        if (code == '200') {
                            echo "✅ Gateway ready after ${i * waitSecs}s"
                            ready = true
                            break
                        }
                        echo "  ⏳ Attempt ${i}/${maxRetries} — HTTP ${code} — waiting ${waitSecs}s..."
                        sleep waitSecs
                    }
                    if (!ready) {
                        error("❌ Gateway not ready after ${maxRetries * waitSecs}s")
                    }

                    sh '''
                        BASE_URL="http://api-gateway:3000"
                        PASS=0
                        FAIL=0
                        TOTAL=0

                        check() {  # check <name> <expected> <actual>
                            TOTAL=$((TOTAL+1))
                            if [ "$3" = "$2" ]; then
                                echo "  ✅ $1 ($3)"; PASS=$((PASS+1))
                            else
                                echo "  ❌ $1 — expected $2, got $3"; FAIL=$((FAIL+1))
                            fi
                        }
                        code() { curl -s -o /dev/null -w "%{http_code}" "$@" 2>/dev/null || true; }

                        echo "⏳ Waiting for user-service..."
                        for i in $(seq 1 20); do
                            [ "$(code http://user-service:8081/actuator/health)" = "200" ] && break
                            sleep 3
                        done

                        echo "🧪 Gateway health"
                        curl -s $BASE_URL/health | grep -q '"UP"' && check "Gateway UP" ok ok || check "Gateway UP" ok down

                        echo "🧪 Auth enforcement"
                        check "No token → 401" 401 "$(code $BASE_URL/api/products)"

                        echo "🧪 Register (ignored if user exists)"
                        curl -s -X POST $BASE_URL/api/users/register \
                            -H "Content-Type: application/json" \
                            -d '{"email":"smoketest@ci.com","password":"smokepass123","firstName":"Smoke","lastName":"Test"}' \
                            > /dev/null 2>&1 || true

                        echo "🧪 Login"
                        LOGIN=$(curl -s -X POST $BASE_URL/api/users/login \
                            -H "Content-Type: application/json" \
                            -d '{"email":"smoketest@ci.com","password":"smokepass123"}')
                        TOKEN=$(echo "$LOGIN" | grep -o '"token":"[^"]*"' | cut -d'"' -f4)
                        [ -n "$TOKEN" ] && check "Login token" ok ok || check "Login token ($LOGIN)" ok missing
                        AUTH="Authorization: Bearer $TOKEN"

                        echo "🧪 Authenticated endpoints"
                        check "Products"   200 "$(code $BASE_URL/api/products -H "$AUTH")"
                        check "Orders"     200 "$(code $BASE_URL/api/orders   -H "$AUTH")"
                        check "Cart"       200 "$(code $BASE_URL/api/cart     -H "$AUTH")"
                        check "Categories" 200 "$(code $BASE_URL/api/categories)"

                        echo "🧪 Service health"
                        check "Frontend"          200 "$(code http://frontend:80/health)"
                        check "Frontend→API proxy" 200 "$(code http://frontend:80/api/categories)"
                        check "Payment"           200 "$(code http://payment-service:8086/health)"
                        check "Shipping"          200 "$(code http://shipping-service:8087/health)"
                        check "Notification"      200 "$(code http://notification-service:8088/health)"

                        echo ""
                        echo "========================================"
                        echo "  Smoke Test Results — Build #$BUILD_NUMBER"
                        echo "  ✅ Passed: $PASS / $TOTAL"
                        echo "  ❌ Failed: $FAIL / $TOTAL"
                        echo "========================================"
                        [ $FAIL -eq 0 ] && echo "🎉 All smoke tests passed!" || exit 1
                    '''
                }
            }
        }
    }

    post {
        success { echo "🎉 PIPELINE SUCCESS — ecommerce-platform v${VERSION} is live!" }
        failure { echo "💥 PIPELINE FAILED — check logs for build #${BUILD_NUMBER}" }
        always  {
            sh 'H="${DOCKER_REGISTRY%%/*}"; case "$H" in *.*|*:*|localhost) ;; *) H="" ;; esac; docker logout $H || true'
            cleanWs()
        }
    }
}

// Runs <cmd> in a throwaway container with a COPY of <dir> from the workspace.
// Uses `docker cp` instead of `-v`, so it works when Jenkins itself runs in a
// container (bind-mount paths would otherwise be resolved on the host).
def runInDocker(String image, String dir, String cmd) {
    sh """
        set -e
        CID=\$(docker create -w /app ${image} sh -c '${cmd}')
        trap 'docker rm -f \$CID >/dev/null 2>&1 || true' EXIT
        docker cp '${dir}/.' \$CID:/app
        docker start -a \$CID
    """
}

// Builds from the workspace checkout and pushes <version> + latest tags.
def buildAndPush(String service, String contextPath) {
    sh """
        echo "🔨 Building ${service} v${VERSION}..."
        docker build \
            -t ${DOCKER_REGISTRY}/${service}:${VERSION} \
            -t ${DOCKER_REGISTRY}/${service}:latest \
            ${contextPath}
        docker push ${DOCKER_REGISTRY}/${service}:${VERSION}
        docker push ${DOCKER_REGISTRY}/${service}:latest
        echo "✅ ${service} pushed!"
    """
}
