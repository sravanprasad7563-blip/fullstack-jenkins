pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Code checkout completed'
            }
        }

        stage('Backend Install') {
            steps {
                dir('backend') {
                    sh 'npm install'
                }
            }
        }

        stage('Backend Test') {
            steps {
                dir('backend') {
                    sh 'node index.js & sleep 5'
                    sh 'curl http://localhost:3000'
                }
            }
        }

        stage('Frontend Build') {
            steps {
                echo 'Frontend is static HTML - no build needed'
            }
        }
    }
}

