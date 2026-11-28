pipeline {
    agent any

    environment {
        IMAGE_NAME = 'devops-practice'
        CONTAINER_NAME = 'devops-practice-app'
        HOST_PORT = '8081'
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying website container'
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true
                    docker run -d --restart unless-stopped \\
                        -p ${HOST_PORT}:80 \\
                        --name ${CONTAINER_NAME} \\
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking the deployed website'
                sh 'sleep 3'
                sh 'curl --fail --retry 5 --retry-delay 2 http://localhost:${HOST_PORT}/'
                sh 'docker ps --filter name=${CONTAINER_NAME}'
            }
        }
    }

    post {
        success {
            echo 'Website deployed and verified successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs above.'
        }
    }
}