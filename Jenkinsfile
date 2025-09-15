pipeline {
    // Specifies where the Pipeline will run. 'any' means on any available agent.
    agent any

    // Defines the stages of your pipeline (e.g., Build, Test, Deploy).
    stages {
        // First stage: Build
        stage('Build') {
            steps {
                // Executes a shell command to print a message
                echo 'Building the application...'
                // Example: Execute a build command (e.g., Maven, npm)
                // sh 'mvn clean install'
            }
        }

        // Second stage: Test
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Example: Execute test commands
                // sh 'mvn test'
                // junit '**/target/*.xml' // Collects JUnit test results
            }
        }

        // Third stage: Deploy
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                // Example: Deploy to a server or cloud provider
                // sh 'scp target/my-app.jar user@server:/opt/app'
            }
        }
    }

    // Optional post-build actions, executed after all stages
    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Pipeline successful!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
