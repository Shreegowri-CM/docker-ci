
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "anil-demo-app"
        DOCKER = "C:\\Users\\Shreegowri\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
        PYTHON = "C:\\Python314\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Pulling code from GitHub...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Python version...'
                bat '"%PYTHON%" --version'

                echo 'Checking Python syntax...'
                bat '"%PYTHON%" -m py_compile app.py'

                echo 'Python syntax check completed successfully!'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Checking Docker installation...'
                bat '"%DOCKER%" --version'

                echo 'Checking Docker Engine connection...'
                bat '"%DOCKER%" info'

                echo 'Building Docker image...'
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Checking local Docker registry...'
                bat 'curl http://localhost:5000/v2/'

                echo 'Pushing build-number image...'
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'

                echo 'Pushing latest image...'
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'
            }
        }
    }

    post {
        success {
            echo "SUCCESS: CI Pipeline completed!"
            echo "Docker Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            echo "Latest Image: ${REGISTRY}/${IMAGE_NAME}:latest"
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
