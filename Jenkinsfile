pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }
        stage('Build Docker Image') {
            steps {
                bat 'docker build -t hello-app .'
            }
        }
        stage('Run') {
            steps {
                bat 'docker run --rm hello-app'
            }
        }
    }

    post {
        success {
            echo 'Docker build and run succeeded!'
        }
        failure {
            echo 'Build Failed!'
        }
    }
}
