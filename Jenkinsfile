
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        SONAR_PROJECT_KEY = 'Second-IA'
        DOCKERHUB_REPO = 'second-ia'
        DOCKERHUB_CREDENTIALS = 'dockerhub-creds'
    }

    stages {

        stage('GitHub Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sharadhishreebv-arch/Second-IA.git'
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Maven Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=%SONAR_PROJECT_KEY% -Dsonar.token=%SONAR_AUTH_TOKEN%'
                }
            }
        }

        stage('Docker Build') {
            steps {
                bat 'mvn package -DskipTests'
                bat 'docker build -t %DOCKERHUB_REPO%:latest .'
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                    docker login -u "%DOCKER_USER%" --password-stdin
                    '''
                    bat 'docker tag %DOCKERHUB_REPO%:latest %DOCKER_USER%/%DOCKERHUB_REPO%:latest'
                    bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'
                    bat 'docker push %DOCKER_USER%/%DOCKERHUB_REPO%:latest'
                    bat 'docker logout'
                }
            }
        }
    }

    post {
        success {
            echo 'Second-IA Pipeline Completed Successfully!'
        }
        failure {
            echo 'Second-IA Pipeline Failed. Check Console Output.'
        }
    }
}
