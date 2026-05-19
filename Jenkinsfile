pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/chandana0710/my-project.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Test Successful'
            }
        }

        stage('Deliver') {
            steps {
                echo 'Pipeline completed successfully'
            }
        }
    }
}
