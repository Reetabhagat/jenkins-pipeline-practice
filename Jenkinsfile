
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out application code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }

    post {
        success {
            echo 'GitHub Jenkins Pipeline completed!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
