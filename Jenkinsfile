pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/niharika48/Student-Result-CI-'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\nihar\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\nihar\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m pytest -v'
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
