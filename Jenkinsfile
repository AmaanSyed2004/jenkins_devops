node {
    // Set up tools manually
    def mvnHome = tool 'default'  // Maven installation name from Jenkins Global Tools
    def jdkHome = tool 'default'  // JDK installation name from Jenkins Global Tools
    env.PATH = "${jdkHome}/bin;${mvnHome}/bin;${env.PATH}"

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
