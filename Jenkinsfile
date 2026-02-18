pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Build stage started'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Test stage running'
                sh 'echo Testing project...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage running'
                sh 'echo Deploying application...'
            }
        }
    }
}
