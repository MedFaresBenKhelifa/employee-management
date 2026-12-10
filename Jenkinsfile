
pipeline {
    agent any
    triggers {
      githubPush()
    }
    environment {
        BACKEND_IMAGE = "emp_backend"
        FRONTEND_IMAGE = "emp_frontend"

        DOCKERHUB_CREDENTIALS = "dockerhub-cred"

        BACKEND = "emp_backend"
        FRONTEND = "emp_frontend"

        GIT_REPO = "https://github.com/MedFaresBenKhelifa/employee-management"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "==> Recuperation du code source depuis GitHub"

                git branch: 'main',
                    credentialsId: 'github-cred',
                    url: "${env.GIT_REPO}"
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
        }

        stage('Tests integration - Spring Boot + H2') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -DskipTests package'
                }
            }
        }

        stage('Build Docker Image - Backend') {
            steps {
                echo "==> Build image Backend"

                bat "docker build -t ${BACKEND_IMAGE}:latest ${BACKEND}"
            }
        }

        stage('Build Docker Image - Frontend') {
            steps {
                echo "==> Build image Frontend"

                bat "docker build -t ${FRONTEND_IMAGE}:latest ${FRONTEND}"
            }
        }

        stage('Push Docker Images') {
            steps {
                script {
                    withCredentials([
                        usernamePassword(
                            credentialsId: "${DOCKERHUB_CREDENTIALS}",
                            usernameVariable: 'DOCKERHUB_USER',
                            passwordVariable: 'DOCKERHUB_PASS'
                        )
                    ]) {

                        bat '''
                            @echo off
                            echo %DOCKERHUB_PASS% | docker login -u %DOCKERHUB_USER% --password-stdin

                            docker tag emp_backend:latest %DOCKERHUB_USER%/emp_backend:latest
                            docker push %DOCKERHUB_USER%/emp_backend:latest

                            docker tag emp_frontend:latest %DOCKERHUB_USER%/emp_frontend:latest
                            docker push %DOCKERHUB_USER%/emp_frontend:latest

                            docker logout
                        '''
                    }
                }
            }
        }

        stage('Deploiement avec Docker Compose') {
            steps {
                bat 'docker compose up -d'
            }
        }
    }

    post {
        always {
            junit(
                testResults: 'emp_backend/target/surefire-reports/*.xml',
                allowEmptyResults: true
            )
        }

        success {
            echo 'Pipeline termine : tests valides, images construites et publiees.'
        }

        failure {
            echo 'Pipeline en echec : consulter les stages et les rapports de tests.'
        }
    }
}
