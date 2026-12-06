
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

                        IMAGE="$DOCKER_IMAGE:$APP_VERSION"

                        echo "================================"
                        echo "Getting currently deployed image"
                        echo "================================"

                        OLD_IMAGE=$(docker inspect petclinic \
                            --format='{{.Image}}' 2>/dev/null || true)

                        echo "Previous image: $OLD_IMAGE"
                        echo "New image: $IMAGE"

                        echo "================================"
                        echo "Pulling new Docker image"
                        echo "================================"

                        docker pull "$IMAGE"

                        echo "================================"
                        echo "Stopping old container"
                        echo "================================"

                        docker rm -f petclinic 2>/dev/null || true

                        echo "================================"
                        echo "Starting new container"
                        echo "================================"

                        docker run -d \
                            --name petclinic \
                            -p "$APP_PORT:8080" \
                            --restart unless-stopped \
                            "$IMAGE"

                        echo "================================"
                        echo "Health Check"
                        echo "================================"

                        HEALTHY=false

                        for i in {1..30}; do

                            if curl -fsS "http://localhost:$APP_PORT/" >/dev/null; then
                                HEALTHY=true
                                echo "Application is healthy!"
                                break
                            fi

                            echo "Waiting for application..."
                            echo "Attempt $i/30"

                            sleep 5
                        done

                        echo "================================"

                        if [ "$HEALTHY" = true ]; then

                            echo "Deployment successful!"
                            docker ps
                            exit 0

                        else

                            echo "Health check failed!"
                            echo "================================"
                            echo "Starting rollback"
                            echo "================================"

                            docker rm -f petclinic 2>/dev/null || true

                            if [ -n "$OLD_IMAGE" ]; then

                                echo "Starting previous version..."

                                docker run -d \
                                    --name petclinic \
                                    -p "$APP_PORT:8080" \
                                    --restart unless-stopped \
                                    "$OLD_IMAGE"

                                echo "Rollback container started."
                                docker ps

                            else

                                echo "No previous image available!"

                            fi

                            exit 1

                        fi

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
