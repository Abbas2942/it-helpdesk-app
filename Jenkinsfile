pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                writeFile file: 'hello.txt', text: 'Built by Jenkins\n'
            }
        }

        stage('Test') {
            steps {
                sh 'grep -Fx "Built by Jenkins" hello.txt'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'hello.txt'
            }
        }
    }
}
