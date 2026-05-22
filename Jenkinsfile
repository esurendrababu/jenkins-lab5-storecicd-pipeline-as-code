pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'YOUR_GITHUB_REPO'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                sudo rm -rf varwwwhtml
                sudo cp -r  varwwwhtml
                '''
            }
        }
    }
}
