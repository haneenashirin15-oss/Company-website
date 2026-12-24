
pipeline {

    agent none

    environment {
        DOCKER_IMAGE = 'YOUR_DOCKERHUB_USERNAME/company-website'
        IMAGE_TAG = 'latest'
        CONTAINER_NAME = 'company-website'
        DEPLOY_HOST = 'YOUR_DEPLOYMENT_SERVER_IP'
        DEPLOY_USER = 'YOUR_DEPLOYMENT_SERVER_USERNAME'
    }

    stages {

        stage('Checkout') {

            agent { label 'build-server' }

            steps {
                git branch: 'main',
                    url: 'https://github.com/YOUR_GITHUB_USERNAME/company-website.git'
            }
        }

        stage('Build Docker Image') {

            agent { label 'build-server' }

            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                '''
            }
        }

        stage('Login and Push to Docker Hub') {

            agent { label 'build-server' }

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" \
                            --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Application') {

            agent { label 'deployment-server' }

            steps {

                sshagent(credentials: ['deployment-ssh-key']) {

                    sh '''
                        ssh -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            ${DEPLOY_USER}@${DEPLOY_HOST} << EOF

                        set -e

                        docker pull ${DOCKER_IMAGE}:${IMAGE_TAG}

                        docker stop ${CONTAINER_NAME} || true

                        docker rm ${CONTAINER_NAME} || true

                        docker run -d \
                            --name ${CONTAINER_NAME} \
                            --restart unless-stopped \
                            -p 9090:80 \
                            ${DOCKER_IMAGE}:${IMAGE_TAG}

                        EOF
                    '''
                }
            }
        }

        stage('Verify Deployment') {

            agent { label 'deployment-server' }

            steps {

                sshagent(credentials: ['deployment-ssh-key']) {

                    sh '''
                        ssh -o BatchMode=yes \
                            -o StrictHostKeyChecking=yes \
                            ${DEPLOY_USER}@${DEPLOY_HOST} << EOF

                        set -e

                        for i in $(seq 1 12); do

                            if curl -fsS http://127.0.0.1:9090/ \
                                -o /dev/null; then

                                echo "Application deployment successful!"

                                exit 0
                            fi

                            sleep 5

                        done

                        echo "Application deployment verification failed!"

                        docker logs ${CONTAINER_NAME} || true

                        exit 1

                        EOF
                    '''
                }
            }
        }
    }

    post {

        success {
            echo 'Company Landing Page deployed successfully!'
        }

        failure {
            echo 'Company Landing Page CI/CD pipeline failed!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
