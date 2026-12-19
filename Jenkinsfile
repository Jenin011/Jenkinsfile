pipeline {
    agent any

    environment {
        IMAGE_NAME = "jenin-ci-app"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning source code from repository...'
                checkout scm
            }
        }

        stage('Verify & Test') {
            steps {
                echo 'Checking for Dockerfile...'
                sh 'ls -la'
                sh 'test -f Dockerfile'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image: ${IMAGE_NAME}:${IMAGE_TAG}..."
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                sh "docker images | grep ${IMAGE_NAME}"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${IMAGE_NAME}:${IMAGE_TAG} built successfully."
        }
        failure {
            echo "Pipeline failed! Sending email alert..."
            mail to: 'ksjenin65@gmail.com.com',
                 subject: "FAILED: Jenkins Build #${env.BUILD_NUMBER} (${env.JOB_NAME})",
                 body: """The Jenkins CI pipeline failed.

Project: ${env.JOB_NAME}
Build Number: #${env.BUILD_NUMBER}
Check Console Output: ${env.BUILD_URL}console"""
        }
    }
}
