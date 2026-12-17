
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    parameters {
        choice(
            name: 'RUN_STAGE',
            choices: ['SONAR', 'DOCKER'],
            description: 'Select which integration to execute'
        )
    }

    environment {
        SONAR_PROJECT_KEY = 'Second-IA'
        DOCKERHUB_REPO = 'second-ia'
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sharadhishreebv-arch/Second-IA.git'
            }
        }

        stage('Maven Build') {
            when {
                expression { params.RUN_STAGE == 'SONAR' }
            }
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Maven Test') {
            when {
                expression { params.RUN_STAGE == 'SONAR' }
            }
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            when {
                expression { params.RUN_STAGE == 'SONAR' }
            }
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=%SONAR_PROJECT_KEY%'
                }
            }
        }

        stage('Docker Build') {
            when {
                expression { params.RUN_STAGE == 'DOCKER' }
            }
            steps {
                bat 'mvn clean package -DskipTests'
                bat 'docker build -t %DOCKERHUB_REPO%:latest .'
            }
        }

        stage('Docker Hub Push') {
            when {
                expression { params.RUN_STAGE == 'DOCKER' }
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                    @echo off
                    echo %DOCKER_PASS%| docker login -u "%DOCKER_USER%" --password-stdin
                    docker tag %DOCKERHUB_REPO%:latest %DOCKER_USER%/%DOCKERHUB_REPO%:latest
                    docker push %DOCKER_USER%/%DOCKERHUB_REPO%:latest
                    docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Selected pipeline stages completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
