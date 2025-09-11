node {
    // Get Maven and JDK installations by name
    def mvnHome = tool 'default'
    def jdkHome = tool 'default'

    // Update PATH for Windows
    env.PATH = "${mvnHome}\\bin;${jdkHome}\\bin;${env.PATH}"

    try {
        stage('Build') {
            echo 'Building the project...'
            bat 'mvn clean install'
        }

        stage('Test') {
            echo 'Running tests...'
            bat 'mvn test'
        }

        stage('Deploy') {
            echo 'Deploying the application...'
            echo 'This command needs to be modified.'
        }

        echo 'Pipeline succeeded!'
    } catch (Exception e) {
        echo "Pipeline failed: ${e}"
        currentBuild.result = 'FAILURE'
        throw e
    } finally {
        echo 'Operation completed!'
    }
}
