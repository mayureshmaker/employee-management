
pipeline {

    agent any
tools {
        jdk 'JDK-21'
        maven 'Maven-3.9' 
}
    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building Java application using Maven'
                bat 'mvn clean package'
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker image'
                bat 'docker build -t employee-management:v1 .'
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'Deploying Employee Management Application'

                bat 'docker rm -f employee-management-container || exit /b 0'

                bat 'docker run -d --name employee-management-container -p 8081:8080 -v employee-data:/app/data employee-management:v1'
            }
        }

    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Jenkins console output.'
        }
    }
}
tools {
    jdk 'JDK-21'
    maven 'Maven-3.9'
}
