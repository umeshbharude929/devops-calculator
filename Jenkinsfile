pipeline {

    agent any

    environment {

        DOCKER_IMAGE = 'YOUR_DOCKERHUB_USERNAME/devops-calculator'
        IMAGE_TAG = "${BUILD_NUMBER}"

        SONARQUBE_SERVER = 'SonarQube'

        DOCKER_CREDENTIALS =
            credentials('dockerhub-credentials')
    }

    stages {

        stage('Checkout') {

            steps {

                checkout scm

                sh '''
                    echo "Source code:"
                    ls -la
                '''
            }
        }


        stage('SonarQube Scan') {

            steps {

                withSonarQubeEnv("${SONARQUBE_SERVER}") {

                    sh '''
                        sonar-scanner \
                        -Dsonar.projectKey=devops-calculator \
                        -Dsonar.sources=.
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


        stage('Docker Build') {

            steps {

                sh '''
                    docker build \
                    -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                    -t ${DOCKER_IMAGE}:latest \
                    .
                '''
            }
        }


        stage('Docker Image Scan') {

            steps {

                sh '''
                    trivy image \
                    --severity HIGH,CRITICAL \
                    --exit-code 1 \
                    ${DOCKER_IMAGE}:${IMAGE_TAG}
                '''
            }
        }


        stage('Docker Login') {

            steps {

                sh '''
                    echo "${DOCKER_CREDENTIALS_PSW}" | \
                    docker login \
                    -u "${DOCKER_CREDENTIALS_USR}" \
                    --password-stdin
                '''
            }
        }


        stage('Docker Push') {

            steps {

                sh '''
                    docker push ${DOCKER_IMAGE}:${IMAGE_TAG}

                    docker push ${DOCKER_IMAGE}:latest
                '''
            }
        }

    }


    post {

        success {

            echo "Pipeline completed successfully!"

            echo "Image: ${DOCKER_IMAGE}:${IMAGE_TAG}"
        }

        failure {

            echo "Pipeline failed."
        }

        always {

            sh 'docker logout || true'
        }
    }
}