pipeline {
    agent any

    stages {
        stage('1. Checkout Code') {
            steps {
                echo 'Cloning latest code from GitHub repository...'
                checkout scm
            }
        }

        stage('2. Verify Files & Workspace') {
            steps {
                echo 'Inspecting files inside Jenkins Workspace:'
                sh 'pwd && ls -la'
            }
        }

        stage('3. Test HTML Quality') {
            steps {
                echo 'Running automated HTML validation test...'
                sh 'grep -q "Version" index.html && echo "TEST PASSED: Version tag found!"'
            }
        }

        stage('4. Deploy Artifact') {
            steps {
                echo 'Deploying updated webpage to Jenkins simulated web server...'
                sh 'mkdir -p /var/jenkins_home/live-site && cp index.html /var/jenkins_home/live-site/index.html'
                sh 'cat /var/jenkins_home/live-site/index.html'
            }
        }
    }

    post {
        success {
            echo 'PIPELINE SUCCEEDED: All CI/CD stages completed cleanly!'
        }
        failure {
            echo 'PIPELINE FAILED: Check Console Output logs for errors!'
        }
    }
}
