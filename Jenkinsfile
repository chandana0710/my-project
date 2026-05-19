pipeline {
    agent any

    tools {
        nodejs 'nodejs'
    }

    environment {
        CI = 'true'
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/chandana0710/my-project.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                    sonar-scanner \
                    -Dsonar.projectKey=myproject \
                    -Dsonar.sources=. \
                    -Dsonar.host.url=http://98.93.144.146:9000 \
                    -Dsonar.login=squ_96100d0f8b8a44c6fc49999b236b2c2c0992344d
                    '''
                }
            }
        }

        stage('Deliver') {
            steps {
                echo 'Pipeline completed successfully'
            }
        }
    }
}
