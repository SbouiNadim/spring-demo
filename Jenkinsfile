pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Compile') {
            steps {
                sh '/usr/bin/mvn -B compile'
            }
        }
    }
}
