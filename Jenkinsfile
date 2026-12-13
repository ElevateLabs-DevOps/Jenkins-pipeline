pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Docker Image'

                bat 'docker build -t jenkins-website .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Docker Image'

                bat 'docker image inspect jenkins-website'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Website'

                bat '''
                powershell -NoProfile -Command "docker rm -f jenkins-website; docker run -d --name jenkins-website -p 8081:80 jenkins-website"
                '''
            }
        }
    }
}