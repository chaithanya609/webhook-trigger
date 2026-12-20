```groovy
pipeline {
    agent any

    stages {
        stage('Checkout Source Code') {
            steps {
                echo 'Pulling code from Git repository...'
                checkout scm
            }
        }

        stage('Build Java Program') {
            steps {
                echo 'Compiling First.java...'
                bat 'javac First.java'
            }
        }

        stage('Execute Java Program') {
            steps {
                echo 'Running Java program...'
                bat 'java First'
            }
        }

        stage('Code Stability Check') {
            steps {
                echo 'Verifying pipeline execution...'
                bat 'echo Java program executed successfully!'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}
```
