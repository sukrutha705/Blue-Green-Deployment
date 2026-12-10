
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_NETWORK = 'blue-green-deployment_default'
        ROUTER = 'traffic-router'
        ROUTER_CONFIG = '/workspace/nginx/default.conf'
        HISTORY = '/var/jenkins_home/deployment-history.csv'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully.'
            }
        }

        stage('Blue-Green Deployment') {
            steps {
                sh '''
                    set -Eeuo pipefail

                    ACTIVE=""
                    TARGET=""
                    CONTAINER=""
                    OLD_IMAGE=""
                    OLD_STOPPED=0
                    CANDIDATE=""
                    DEPLOY_SUCCESS=0
                    BACKUP_READY=0

                    BACKUP="$WORKSPACE/nginx-default.conf.backup"
                    TEMP_CONFIG="$WORKSPACE/nginx-default.conf.new"

                    mkdir -p "$(dirname "$HISTORY")"

                    if [ ! -f "$HISTORY" ]; then
                        echo '"Timestamp","Build","Previous Environment","Target Environment","Version","Result"' > "$HISTORY"
                    fi

                    rm -f "$BACKUP" "$TEMP_CONFIG"

                    rollback() {
                        STATUS=$?
                        trap - EXIT
                        set +e

                        if [ "$STATUS" -ne 0 ] && [ "$DEPLOY_SUCCESS" -ne 1 ]; then

                            echo "!!! DEPLOYMENT FAILED - STARTING ROLLBACK !!!"

                            if [ -n "$CANDIDATE" ]; then
                                docker rm -f "$CANDIDATE" 2>/dev/null
                            fi

                            if [ "$OLD_STOPPED" = "1" ] && [ -n "$OLD_IMAGE" ]; then

                                echo "Restoring previous $TARGET container..."

                                docker rm -f "$CONTAINER" 2>/dev/null

                                PORT=8082
                                [ "$TARGET" = "blue" ] && PORT=8081

                                docker run -d \
                                    --name "$CONTAINER" \
                                    --restart unless-stopped \
                                    --network "$DOCKER_NETWORK" \
                                    --network-alias "$TARGET" \
                                    -p "$PORT:80" \
                                    "$OLD_IMAGE"
                            fi

                            if [ "$BACKUP_READY" = "1" ] && [ -f "$BACKUP" ]; then

                                cat "$BACKUP" > "$ROUTER_CONFIG"

                                docker exec "$ROUTER" nginx -t &&
                                docker exec "$ROUTER" nginx -s reload
                            fi

                            echo "Rollback procedure finished."

                            printf '"%s","%s","%s","%s","%s","FAILURE"\\n' \
                                "$(date -u '+%Y-%m-%d %H:%M:%S UTC')" \
                                "$BUILD_NUMBER" \
                                "$ACTIVE" \
                                "$TARGET" \
                                "$EXPECTED" >> "$HISTORY"
                        fi

                        exit "$STATUS"
                    }

                    trap rollback EXIT

                    echo "===== 1. DETECT ACTIVE ENVIRONMENT ====="

                    CURRENT=$(curl -fsS "http://$ROUTER")

                    if echo "$CURRENT" | grep -q "BLUE"; then
                        ACTIVE="blue"
                        TARGET="green"
                    elif echo "$CURRENT" | grep -q "GREEN"; then
                        ACTIVE="green"
                        TARGET="blue"
                    else
                        echo "Cannot identify active environment."
                        exit 1
                    fi

                    echo "Active environment: $ACTIVE"
                    echo "Deployment target: $TARGET"

                    PORT=8082
                    [ "$TARGET" = "blue" ] && PORT=8081

                    CONTAINER="vvce-$TARGET"
                    IMAGE="vvce-$TARGET:build-$BUILD_NUMBER"
                    CANDIDATE="vvce-$TARGET-candidate-$BUILD_NUMBER"

                    EXPECTED=$(printf "%s" "$TARGET" | tr "[:lower:]" "[:upper:]")

                    echo "===== 2. BUILD NEW IMAGE ====="

                    docker build \
                        -t "$IMAGE" \
                        "$WORKSPACE/$TARGET"

                    OLD_IMAGE=$(docker inspect \
                        --format='{{.Image}}' "$CONTAINER")

                    cp "$ROUTER_CONFIG" "$BACKUP"
                    BACKUP_READY=1

                    echo "Previous image: $OLD_IMAGE"

                    echo "===== 3. DEPLOY CANDIDATE ====="

                    docker run -d \
                        --name "$CANDIDATE" \
                        --network "$DOCKER_NETWORK" \
                        "$IMAGE"

                    echo "===== 4. CANDIDATE HEALTH CHECK ====="

                    HEALTHY=0

                    for i in $(seq 1 20); do

                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            "$CANDIDATE" 2>/dev/null || echo "starting")

                        echo "Candidate status: $STATUS"

                        if [ "$STATUS" = "healthy" ]; then
                            HEALTHY=1
                            break
                        fi

                        if [ "$STATUS" = "unhealthy" ]; then
                            break
                        fi

                        sleep 2
                    done

                    if [ "$HEALTHY" != "1" ]; then
                        echo "Candidate health check failed."
                        exit 1
                    fi

                    echo "Candidate passed Docker health checks."

                    echo "===== 5. PRE-DEPLOYMENT SMOKE TEST ====="

                    if docker exec "$CANDIDATE" \
                        wget -q -O - http://127.0.0.1/ | grep -q "$EXPECTED"; then

                        echo "Pre-deployment test PASSED."
                        echo "Expected application version: $EXPECTED"

                    else
                        echo "Pre-deployment test FAILED."
                        echo "Expected version: $EXPECTED"
                        exit 1
                    fi

                    docker rm -f "$CANDIDATE"
                    CANDIDATE=""

                    echo "===== 6. PROMOTE NEW VERSION ====="

                    docker stop "$CONTAINER"
                    OLD_STOPPED=1

                    docker rm "$CONTAINER"

                    docker run -d \
                        --name "$CONTAINER" \
                        --restart unless-stopped \
                        --network "$DOCKER_NETWORK" \
                        --network-alias "$TARGET" \
                        -p "$PORT:80" \
                        "$IMAGE"

                    echo "New container started."

                    echo "===== 7. PROMOTED CONTAINER HEALTH CHECK ====="

                    FINAL_HEALTHY=0

                    for i in $(seq 1 20); do

                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            "$CONTAINER" 2>/dev/null || echo "starting")

                        echo "Promoted container status: $STATUS"

                        if [ "$STATUS" = "healthy" ]; then
                            FINAL_HEALTHY=1
                            break
                        fi

                        if [ "$STATUS" = "unhealthy" ]; then
                            break
                        fi

                        sleep 2
                    done

                    if [ "$FINAL_HEALTHY" != "1" ]; then
                        echo "Promoted container health check failed."
                        exit 1
                    fi

                    echo "Promoted container is healthy."

                    echo "===== 8. SWITCH NGINX TRAFFIC ====="

                    sed -E \
                        "s#proxy_pass http://[^:]+:80;#proxy_pass http://${TARGET}:80;#" \
                        "$ROUTER_CONFIG" > "$TEMP_CONFIG"

                    cat "$TEMP_CONFIG" > "$ROUTER_CONFIG"

                    docker exec "$ROUTER" nginx -t
                    docker exec "$ROUTER" nginx -s reload

                    echo "Nginx traffic switched to $TARGET."

                    echo "===== 9. POST-DEPLOYMENT VALIDATION ====="

                    sleep 2

                    LIVE=$(curl -fsS "http://$ROUTER")

                    if ! echo "$LIVE" | grep -q "$EXPECTED"; then
                        echo "Live traffic validation failed."
                        exit 1
                    fi

                    echo "Live traffic is serving $TARGET successfully."

                    DEPLOY_SUCCESS=1

                    printf '"%s","%s","%s","%s","%s","SUCCESS"\\n' \
                        "$(date -u '+%Y-%m-%d %H:%M:%S UTC')" \
                        "$BUILD_NUMBER" \
                        "$ACTIVE" \
                        "$TARGET" \
                        "$EXPECTED" >> "$HISTORY"

                    rm -f "$BACKUP" "$TEMP_CONFIG" || true

                    echo "===== DEPLOYMENT SUCCESSFUL ====="
                '''
            }
        }
    }

    post {
        success {
            echo 'Blue-Green deployment completed successfully!'
        }

        failure {
            echo 'Deployment failed. Check the logs and rollback output.'
        }

        always {
            sh '''
                if [ -f "$HISTORY" ]; then
                    cp "$HISTORY" "$WORKSPACE/deployment-history.csv"
                fi
            '''

            archiveArtifacts artifacts: 'deployment-history.csv',
                             allowEmptyArchive: true

            echo 'Pipeline execution finished.'
        }
    }
}
