pipeline {
    agent any

    tools {
        maven 'Maven 3.9.11'
        jdk 'Java 21.0.8'
    }

    stages {
        stage('Build') {
            steps {
                script {
                    echo 'Building the project...'
                    sh 'mvn clean install'
                }
            }
        }


        stage('Test') {
            steps {
                script {
                    echo 'Running tests...'
                    sh 'mvn test'
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    echo 'Deploying the application...'
                    echo 'This command needs to be modified.'
                }
            }
        }
    }

    post {
        always {
            echo 'Operation completed!'
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}