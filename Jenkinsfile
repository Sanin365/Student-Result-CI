pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sanin365/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m venv .venv'
                sh '.venv/bin/python -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                sh '.venv/bin/python -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }
        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}