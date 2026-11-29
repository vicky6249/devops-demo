pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv .venv'
                sh '. .venv/bin/activate && pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                sh '. .venv/bin/activate && pip install pytest'
                sh '. .venv/bin/activate && pytest -v'
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage completed successfully.'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy stage completed successfully.'
            }
        }
    }

    post {
        success {
            echo 'DevOps Pipeline completed successfully!'
        }

        failure {
            echo 'DevOps Pipeline failed!'
        }
    }
}
