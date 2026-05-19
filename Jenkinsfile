pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t vibenest:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f vibenest-container || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh 'docker run -d --name vibenest-container -p 80:80 vibenest:latest'
            }
        }
    }
}