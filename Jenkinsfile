pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/your-repo/java-docker-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t java-docker-app .'
            }
        }

        stage('Run') {
            steps {
                sh 'docker run -d -p 8081:8080 java-docker-app'
            }
        }
    }
}
