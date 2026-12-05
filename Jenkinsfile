
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/thanugowda2006/Student-Result-CI.git'
            }
        }

        stage('Check Python') {
            steps {
                bat '"C:\\Users\\gowda\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\gowda\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\gowda\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: All unit tests passed!'
        }

        failure {
            echo 'FAILURE: Unit testing failed. Check the console output.'
        }
    }
}
