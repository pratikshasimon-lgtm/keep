
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "python-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'python app.py'
            }
        }

        stage('3. Build Docker Image') {
            steps {
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }

        stage('5. Verify Docker Image') {
            steps {
                bat 'docker images'
                bat 'curl http://localhost:5000/v2/_catalog'
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Docker image pushed successfully!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo "ERROR: Jenkins pipeline failed!"
        }

        always {
            echo "Jenkins pipeline execution completed."
        }
    }
}
