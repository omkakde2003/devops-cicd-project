
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Starting Build Stage'
                echo 'Application Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting Test Stage'
                echo 'All Tests Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting Deployment Stage'
                echo 'Deployment Successful'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'CI/CD Pipeline Failed!'
        }
    }
}
