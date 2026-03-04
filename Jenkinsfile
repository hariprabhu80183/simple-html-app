pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/hariprabhu80183/simple-html-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t html-app:v1 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                bat 'docker stop html-container || exit 0'
                bat 'docker rm html-container || exit 0'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker run -d -p 8081:80 --name html-container html-app:v1'
            }
        }

    }
}