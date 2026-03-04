pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/hariprabhu80183/simple-html-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t html-app:v1 .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop html-container || true'
                sh 'docker rm html-container || true'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run -d -p 8081:80 --name html-container html-app:v1'
            }
        }

    }
}