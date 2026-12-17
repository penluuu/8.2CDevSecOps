
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/penluuu/8.2CDevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'node --version'
                bat 'npm --version'
                bat 'npm install --ignore-scripts'
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    def status = bat(
                        script: 'npm test',
                        returnStatus: true
                    )
                    echo "Test exit code: ${status}"
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                script {
                    def status = bat(
                        script: 'npm run coverage',
                        returnStatus: true
                    )
                    echo "Coverage exit code: ${status}"
                }
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                script {
                    def status = bat(
                        script: 'npm audit',
                        returnStatus: true
                    )
                    echo "Security audit exit code: ${status}"
                }
            }
        }
    }
}
