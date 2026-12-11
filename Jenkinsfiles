
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    stages {
        stage('GitHub Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Unit Testing') {
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar ^
                        -Dsonar.projectKey=second-assessment ^
                        -Dsonar.projectName=second-assessment
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Calculator Pipeline Successful!'
        }

        failure {
            echo 'Calculator Pipeline Failed!'
        }
    }
}
