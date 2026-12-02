pipeline {
    /* On dit à Jenkins d'exécuter le pipeline sur n'importe quel agent.
       ⚠ Cet agent doit avoir Docker installé et le droit d'exécuter "docker build / docker push". */
    agent any

    /* Variables globales */
    environment {
        // Nom local de l'image 
        BACKEND_IMAGE = ""
        FRONTEND_IMAGE = ""
        DOCKERHUB_CREDENTIALS = ""
        
        // Repo folders
        
        BACKEND = ""
        FRONTEND = ""

        // URL du repo GitHub
        GIT_REPO = ""
    }

    stages {

        stage('Checkout') {
            steps {
                echo "==> Récupération du code source depuis GitHub"

                /* Clone le repo avec tes identifiants Jenkins ''
                   - branch: mets 'main' ou 'master' selon ta branche */
                git branch: 'main',
                    credentialsId: '',
                    url: "${GIT_REPO}"
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir('emp_backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
        }

        stage('Tests d’intégration - Spring Boot + H2') {
            steps {
                dir('emp_backend') {
                    sh './mvnw -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir('emp_backend') {
                    sh './mvnw -B -DskipTests package'
                }
            }
        }

 
        stage('Build Docker Image emp -- backend') {
            steps {
                echo "==> Build de l'image Docker locale"

                    /* On construit l'image Docker en tag 'latest'
                    Le Dockerfile doit être à la racine du repo */
                //sh """
                //    docker build -t ${BACKEND_IMAGE}:latest ${BACKEND}
                //"""
                sh 'docker build -t ${BACKEND_IMAGE}:latest ${BACKEND}'            
            }
        }
                
        stage('Build Docker Image emp -- frontend') {
            steps {
                echo "==> Build de l'image Docker locale"

                 /* On construit l'image Docker en tag 'latest'
                    Le Dockerfile doit être à la racine du repo */
                /*sh """
                    docker build -t ${FRONTEND_IMAGE}:latest ${FRONTEND}
                """*/
                sh 'docker build -t ${FRONTEND_IMAGE}:latest ${FRONTEND}'
            }
        }
            
        
        stage('Push Docker Image emp -- backend') {
            steps {
                echo "==> Push de l'image sur Docker Hub (tag: latest)"

                /* On utilise les identifiants Jenkins ''
                   ATTENTION :
                   - usernameVariable = ton username Docker Hub
                   - passwordVariable = le mot de passe / token Docker Hub
                */
                script {
                    withCredentials([usernamePassword(
                        credentialsId: '',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )]) {

                        // login Docker Hub
                        sh """
                            echo "${DOCKERHUB_PASS}" | docker login -u "${DOCKERHUB_USER}" --password-stdin
                        """

                        // retag l'image locale avec ton namespace Docker Hub
                        sh """
                            docker tag ${BACKEND_IMAGE}:latest ${DOCKERHUB_USER}/${BACKEND_IMAGE}:latest
                            docker push ${DOCKERHUB_USER}/${BACKEND_IMAGE}:latest
                        """

                        // logout 
                        sh "docker logout"
                    }
                }
            }
        }

        
        stage('Push Docker Image emp -- frontend') {
            steps {
                echo "==> Push de l'image sur Docker Hub (tag: latest)"

                /* On utilise les identifiants Jenkins ''
                   ATTENTION :
                   - usernameVariable = ton username Docker Hub
                   - passwordVariable = le mot de passe / token Docker Hub
                */
                script {
                    withCredentials([usernamePassword(
                        credentialsId: '',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASS'
                    )]) {

                        // login Docker Hub
                        sh """
                            echo "${DOCKERHUB_PASS}" | docker login -u "${DOCKERHUB_USER}" --password-stdin
                        """

                        // retag l'image locale avec ton namespace Docker Hub
                        sh """
                            docker tag ${FRONTEND_IMAGE}:latest ${DOCKERHUB_USER}/${FRONTEND_IMAGE}:latest
                            docker push ${DOCKERHUB_USER}/${FRONTEND_IMAGE}:latest
                        """

                        // logout 
                        sh "docker logout"
                    }
                }
            }
        }

        stage('Déploiement avec Docker Compose') {
            steps {
                sh 'docker compose up -d'
            }
        }

    }

    post {
        always {
            junit testResults: 'emp_backend/target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }
        success {
            echo 'Pipeline terminé : tests validés, images construites et publiées.'
        }
        failure {
            echo 'Pipeline en échec : consulter le stage et les rapports de tests.'
        
        }
    }
}
