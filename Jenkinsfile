pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "pavvi25/pavvi"
        TAG = "latest"
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/your-username/registration-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:$TAG .'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([string(credentialsId: 'docker-hub-token', variable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u pavvi25 --password-stdin'
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push $DOCKER_IMAGE:$TAG'
            }
        }
    }

    post {
        success {
            echo '✅ Build & Push Successful!'
        }
        failure {
            echo '❌ Build Failed!'
        }
    }
}
