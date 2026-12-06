@Library('petclinic-shared') _

pipeline {

    parameters {
        string(
            name: 'APP_VERSION',
            defaultValue: 'v1',
            description: 'Docker image version'
        )

        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'qa', 'production'],
            description: 'Select deployment environment'
        )

        booleanParam(
            name: 'DEPLOY',
            defaultValue: true,
            description: 'Enable or skip deployment'
        )
    }

    agent {
        label 'linux-agent'
    }

    environment {
        DOCKER_IMAGE = 'tamilselvan2803/petclinic'
        DEPLOY_SERVER = '172.31.39.2'
        APP_PORT = '8080'
        SONAR_PROJECT = 'petclinic'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Tamilselvan2026/spring-petclinic.git'
            }
        }

        stage('Shared Library Test') {
            steps {
                script {
                    printBuildInfo()
                }
            }
        }

        stage('Environment Information') {
            steps {
                sh '''
                    echo "================================"
                    echo "Jenkins Environment Information"
                    echo "================================"

                    echo "Job Name: $JOB_NAME"
                    echo "Build Number: $BUILD_NUMBER"
                    echo "Build ID: $BUILD_ID"
                    echo "Workspace: $WORKSPACE"
                    echo "Git Commit: $GIT_COMMIT"

                    echo "Docker Image: $DOCKER_IMAGE"
                    echo "Deployment Server: $DEPLOY_SERVER"
                    echo "Application Port: $APP_PORT"
                    echo "Sonar Project: $SONAR_PROJECT"

                    echo "Application Version: $APP_VERSION"
                    echo "Deployment Environment: $DEPLOY_ENV"
                    echo "Deployment Enabled: $DEPLOY"
                '''
            }
        }

        stage('Compile') {
            steps {
                sh './mvnw -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh './mvnw -B test'
            }
        }

        stage('Package') {
            steps {
                sh './mvnw -B package -DskipTests'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('MySonarQube') {
                    sh '''
                        ./mvnw -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211:sonar \
                        -Dsonar.projectKey="$SONAR_PROJECT"
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts(
                    artifacts: 'target/*.jar',
                    fingerprint: true
                )
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    set -e

                    echo "Building PetClinic Docker Image"

                    docker build -t petclinic:${BUILD_NUMBER} .

                    docker tag petclinic:${BUILD_NUMBER} \
                        ${DOCKER_IMAGE}:${APP_VERSION}

                    docker tag petclinic:${BUILD_NUMBER} \
                        ${DOCKER_IMAGE}:${BUILD_NUMBER}

                    docker tag petclinic:${BUILD_NUMBER} \
                        ${DOCKER_IMAGE}:latest

                    echo "Docker images built successfully"
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set -e

                        echo "$DOCKER_PASS" | docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin

                        docker push ${DOCKER_IMAGE}:${APP_VERSION}
                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout

                        echo "Docker images pushed successfully"
                    '''
                }
            }
        }

        // NEW STAGE: MANUAL DEPLOYMENT APPROVAL

        stage('Deployment Approval') {

            when {
                expression {
                    params.DEPLOY == true
                }
            }

            steps {
                timeout(time: 10, unit: 'MINUTES') {

                    input(
                        message: """Approve deployment?

Docker Image: ${env.DOCKER_IMAGE}:${params.APP_VERSION}
Environment: ${params.DEPLOY_ENV}
Deployment Server: ${env.DEPLOY_SERVER}
Build Number: ${env.BUILD_NUMBER}""",

                        ok: 'Approve Deployment'
                    )
                }
            }
        }

        stage('Deploy to EC2') {

            when {
                expression {
                    params.DEPLOY == true
                }
            }

            steps {
                echo "Deployment Environment: ${params.DEPLOY_ENV}"
                echo "Application Version: ${params.APP_VERSION}"

                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'deployment-ssh-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                            -o StrictHostKeyChecking=no \
                            "$SSH_USER@$DEPLOY_SERVER" \
                            "APP_VERSION=$APP_VERSION DOCKER_IMAGE=$DOCKER_IMAGE APP_PORT=$APP_PORT bash -s" <<'REMOTE'

                        set -e

                        STATE_FILE="/opt/petclinic/previous_version"
                        NEW_IMAGE="$DOCKER_IMAGE:$APP_VERSION"

                        echo "================================"
                        echo "Reading previous deployment"
                        echo "================================"

                        OLD_IMAGE=$(docker inspect petclinic \
                            --format '{{.Config.Image}}' 2>/dev/null || true)

                        if [ -z "$OLD_IMAGE" ] && [ -f "$STATE_FILE" ]; then
                            OLD_IMAGE=$(cat "$STATE_FILE")
                        fi

                        echo "Previous image: ${OLD_IMAGE:-none}"
                        echo "New image: $NEW_IMAGE"

                        echo "================================"
                        echo "Pulling new Docker image"
                        echo "================================"

                        # Pull before stopping the running container.
                        docker pull "$NEW_IMAGE"

                        rollback() {
                            echo "================================"
                            echo "Starting automatic rollback"
                            echo "================================"

                            docker rm -f petclinic >/dev/null 2>&1 || true

                            if [ -z "$OLD_IMAGE" ]; then
                                echo "No previous image is available."
                                return 1
                            fi

                            echo "Restoring previous image: $OLD_IMAGE"

                            if ! docker run -d \
                                --name petclinic \
                                -p "$APP_PORT:8080" \
                                --restart unless-stopped \
                                "$OLD_IMAGE"; then
                                echo "Could not start the previous container."
                                return 1
                            fi
                            for i in {1..30}; do
                                if curl -fsS "http://localhost:$APP_PORT/" >/dev/null; then
                                    echo "Rollback successful. Previous application is healthy."
                                    echo "$OLD_IMAGE" > "$STATE_FILE"
                                    docker ps
                                    return 0
                                fi

                                echo "Waiting for rollback... Attempt $i/30"
                                sleep 5
                            done

                            echo "CRITICAL: Previous application failed its health check."
                            docker logs petclinic || true
                            return 1
                        }

                        echo "================================"
                        echo "Stopping old container"
                        echo "================================"

                        docker rm -f petclinic 2>/dev/null || true

                        echo "================================"
                        echo "Starting new container"
                        echo "================================"

                        if ! docker run -d \
                            --name petclinic \
                            -p "$APP_PORT:8080" \
                            --restart unless-stopped \
                            "$NEW_IMAGE"; then

                            echo "New container failed to start."
                            rollback
                            exit 1
                        fi

                        echo "================================"
                        echo "Checking new application health"
                        echo "================================"

                        HEALTHY=false

                        for i in {1..3}; do
                            if curl -fsS "http://localhost:$APP_PORT/rollback-test-invalid-path" >/dev/null; then
                                HEALTHY=true
                                echo "New application is healthy!"
                                break
                            fi

                            echo "Waiting for application... Attempt $i/3"
                            sleep 5
                        done

                        if [ "$HEALTHY" = true ]; then
                            echo "================================"
                            echo "Deployment successful"
                            echo "================================"

                            echo "$NEW_IMAGE" > "$STATE_FILE"
                            echo "Recorded deployed version:"
                            cat "$STATE_FILE"
                            docker ps
                            exit 0
                        fi

                        echo "New deployment failed its health check."
                        docker logs petclinic || true

                        if rollback; then
                            echo "Previous version restored successfully."
                        else
                            echo "Automatic rollback failed. Manual investigation required."
                        fi

                        exit 1

                        REMOTE
                    '''
                }
            }
        }

    }

    post {
        success {
            emailext(
                to: 'tamilselvanr2005@gmail.com',
                subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
                    <h2>Build Successful!</h2>
                    <p>Project: ${env.JOB_NAME}</p>
                    <p>Build Number: ${env.BUILD_NUMBER}</p>
                    <p>Status: SUCCESS</p>
                    <p>Build URL: ${env.BUILD_URL}</p>
                """,
                mimeType: 'text/html'
            )
        }

        failure {
            emailext(
                to: 'tamilselvanr2005@gmail.com',
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
                    <h2>Build Failed!</h2>
                    <p>Project: ${env.JOB_NAME}</p>
                    <p>Build Number: ${env.BUILD_NUMBER}</p>
                    <p>Status: FAILURE</p>
                    <p>Check Jenkins console output:</p>
                    <a href="${env.BUILD_URL}console">View Console</a>
                """,
                mimeType: 'text/html'
            )
        }
    }
}
