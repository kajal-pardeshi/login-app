pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/kajal-pardeshi/login-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image...'
                bat 'docker build -t login-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                echo 'Stopping old container if exists...'
                bat 'docker stop login-container || exit 0'
                bat 'docker rm login-container || exit 0'
            }
        }

        stage('Run Container') {
            steps {
                echo 'Running container on port 8081...'
                bat 'docker run -d -p 8081:80 --name login-container login-app'
            }
        }

        stage('Deploy Success') {
            steps {
                echo 'Application deployed successfully!'
            }
        }
    }
}
