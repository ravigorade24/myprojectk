pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo "Building..."
                sh 'echo Build Done > build.txt'
            }
        }

        stage('Test') {
            steps {
                echo "Testing..."
                sh 'echo Test Passed'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'build.txt'
            }
        }
    }
}