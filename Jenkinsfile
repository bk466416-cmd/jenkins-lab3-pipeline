pipeline {
    agent any

    options {
        timeout(time: 10, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Hello from my updated Jenkinsfile') {
            steps {
                echo 'Repository files are in the Jenkins workspace.'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn -B clean test'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution has finished.'
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'
        }
        success {
            echo 'SUCCESS: Build and tests completed.'
        }
        failure {
            echo 'FAILURE: Check Console Output for the error.'
        }
    }
}
