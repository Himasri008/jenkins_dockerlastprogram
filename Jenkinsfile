
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "hima-app"
        DOCKER_EXE = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

        stage('3. Check Docker') {
            steps {
                bat '"%DOCKER_EXE%" --version'
                bat '"%DOCKER_EXE%" info'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER_EXE%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                bat '"%DOCKER_EXE%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Docker image pushed successfully!"
        }

        failure {
            echo "Pipeline failed. Check Console Output."
        }
    }
}
