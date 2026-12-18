pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\TamilarasanVasu\\AppData\\Local\\Programs\\Python\\Python313\\python.exe'
    }

    stages {
        stage('Python Version') {
            steps {
                bat '"%PYTHON%" --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"%PYTHON%" -m pip install -r requirements.txt'
            }
        }

        stage('Build') {
            steps {
                bat '"%PYTHON%" calculator.py'
            }
        }

        stage('Test') {
            steps {
                bat '"%PYTHON%" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'Python application build and tests completed successfully!'
        }

        failure {
            echo 'Python CI/CD pipeline failed!'
        }
    }
}
