
// Jenkinsfile - Project 02
// Replace the placeholder values in the environment block.

pipeline {

    agent none

    options {
        skipDefaultCheckout(true)
    }

    environment {

        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'

        DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'

        GITHUB_REPOSITORY_URL = 'GITHUB_REPOSITORY_URL'

        IMAGE_NAME = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"

        CONTAINER_NAME = 'company-website'
    }

    stages {

        // ==========================================
        // PART 1: RUNS ON THE BUILD SERVER
        // ==========================================

        stage('Build Server Tasks') {

            agent {
                label 'build-server'
            }

            stages {

                stage('Checkout') {

                    steps {

                        git branch: 'main',
                            url: "${GITHUB_REPOSITORY_URL}"

                    }
                }

                stage('Docker Image Build') {

                    steps {

                        sh '''
                            docker build \
                                -t $IMAGE_NAME:$BUILD_NUMBER \
                                -t $IMAGE_NAME:latest .
                        '''

                    }
                }

                stage('Docker Hub Login') {

                    steps {

                        withCredentials([usernamePassword(
                            credentialsId: env.DOCKERHUB_CREDENTIAL_ID,
                            usernameVariable: 'DH_USER',
                            passwordVariable: 'DH_PASS'
                        )]) {

                            sh '''
                                set +x

                                echo "$DH_PASS" | docker login \
                                    -u "$DH_USER" \
                                    --password-stdin
                            '''
                        }

                    }
                }

                stage('Docker Image Push') {

                    steps {

                        sh '''
                            docker push $IMAGE_NAME:$BUILD_NUMBER

                            docker push $IMAGE_NAME:latest
                        '''

                    }

                    post {

                        always {

                            sh 'docker logout || true'

                        }
                    }
                }
            }
        }

        // ==========================================
        // PART 2: RUNS ON THE DEPLOYMENT SERVER
        // ==========================================

        stage('Deployment Server Tasks') {

            agent {
                label 'deployment-server'
            }

            stages {

                stage('Check Deployment Server') {

                    steps {

                        sh '''
                            hostname

                            docker --version
                        '''

                    }
                }

                stage('Docker Hub Login') {

                    steps {

                        withCredentials([usernamePassword(
                            credentialsId: env.DOCKERHUB_CREDENTIAL_ID,
                            usernameVariable: 'DH_USER',
                            passwordVariable: 'DH_PASS'
                        )]) {

                            sh '''
                                set +x

                                echo "$DH_PASS" | docker login \
                                    -u "$DH_USER" \
                                    --password-stdin
                            '''

                        }

                    }
                }

                stage('Pull Latest Image') {

                    steps {

                        sh '''
                            docker pull $IMAGE_NAME:latest
                        '''

                    }
                }

                stage('Stop Old Container') {

                    steps {

                        sh '''
                            docker stop $CONTAINER_NAME || true

                            docker rm $CONTAINER_NAME || true
                        '''

                    }
                }

                stage('Run New Container') {

                    steps {

                        sh '''
                            docker run -d \
                                --name $CONTAINER_NAME \
                                --restart unless-stopped \
                                -p 9090:80 \
                                $IMAGE_NAME:latest
                        '''

                    }
                }

                stage('Verify Deployment') {

                    steps {

                        sh '''
                            sleep 3

                            docker ps --filter name=$CONTAINER_NAME

                            curl -fsS \
                                -o /dev/null \
                                http://localhost:9090

                            echo "Website is running successfully!"
                        '''

                    }
                }
            }

            post {

                always {

                    sh 'docker logout || true'

                }
            }
        }
    }

    post {

        success {

            echo '''
            Deployment Successful!

            Open:
            http://DEPLOYMENT_SERVER_PUBLIC_IP:9090
            '''

        }

        failure {

            echo '''
            Deployment Failed!

            Check Jenkins Console Output
            to identify the failed stage.
            '''

        }

        always {

            echo 'Pipeline execution completed.'

        }
    }
}
