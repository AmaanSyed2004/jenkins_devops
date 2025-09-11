pipeline {
    agent any

    tools {
        maven 'default'
        jdk 'default'
    }

    stages {
        stage('Build') {
            steps {
                script {
                    echo 'Building the project...'
                    bat 'mvn clean install'
                }
            }
        }


        stage('Test') {
            steps {
                script {
                    echo 'Running tests...'
                    bat 'mvn test'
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