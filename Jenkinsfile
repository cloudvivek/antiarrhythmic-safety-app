
pipeline {
    agent any

    environment {
        IMAGE_TAG = "latest"
        BACKEND_IMAGE = "antiarrhythmic-backend"
        FRONTEND_IMAGE = "antiarrhythmic-frontend"
    }

    stages {

        // =================================
        // STAGE 1: CHECKOUT SOURCE CODE
        // =================================
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'

                git branch: 'main',
                    url: 'https://github.com/cloudvivek/antiarrhythmic-safety-app.git'
            }
        }

        // =================================
        // STAGE 2: BUILD BACKEND
        // =================================
        stage('Build Backend') {
            steps {
                echo 'Building Backend Docker Image...'

                sh """
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} ./backend
                """
            }
        }

        // =================================
        // STAGE 3: BUILD FRONTEND
        // =================================
        stage('Build Frontend') {
            steps {
                echo 'Building Frontend Docker Image...'

                sh """
                    docker buildss -t ${FRONTEND_IMAGE}:${IMAGE_TAG} ./frontend
                """
            }
        }

        // =================================
        // STAGE 4: VERIFY BUILD
        // =================================
        stage('Verify Images') {
            steps {
                echo 'Build completed successfully.'

                sh 'docker images | grep antiarrhythmic'
            }
        }
    }

    post {
        success {
            echo 'Application build completed successfully!'
        }

        failure {
            echo 'Application build failed!'
        }
    }
}
