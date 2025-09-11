node {
    // Get Maven and JDK installations
    def mvnHome = tool name: 'default', type: 'maven'
    def jdkHome = tool name: 'default', type: 'jdk'

    // Explicitly update PATH
    withEnv(["PATH=${mvnHome}\\bin;${jdkHome}\\bin;${env.PATH}"]) {

        try {
            stage('Build') {
                echo 'Building the project...'
                bat "${mvnHome}\\bin\\mvn.cmd clean install"
            }

            stage('Test') {
                echo 'Running tests...'
                bat "${mvnHome}\\bin\\mvn.cmd test"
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
}
