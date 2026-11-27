
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build Started'
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Started'
                echo 'All Tests Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment Started'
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
