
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
        stage('SonarCloud Analysis') {
    steps {
        powershell '''
            $ErrorActionPreference = 'Stop'

            $url = 'https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-8.3.1.16491-windows-x64.zip'

            Invoke-WebRequest -Uri $url -OutFile 'sonar-scanner.zip'

            Expand-Archive -Path 'sonar-scanner.zip' -DestinationPath 'sonar-scanner' -Force
        '''

        withCredentials([
            string(
                credentialsId: 'SONAR_TOKEN',
                variable: 'SONAR_TOKEN'
            )
        ]) {
            powershell '''
                $scanner = Get-ChildItem -Path 'sonar-scanner' -Filter 'sonar-scanner.bat' -Recurse |
                    Select-Object -First 1

                if (-not $scanner) {
                    throw 'SonarScanner not found'
                }

                & $scanner.FullName
                exit $LASTEXITCODE
            '''
        }
    }
}
    }
}
