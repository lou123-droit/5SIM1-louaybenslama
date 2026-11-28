pipeline {
    agent any

    environment {
        APP_DIR = 'backend/backend'
        IMAGE   = 'louaybenslama-5sim1-gestionprojets'
        SPRING_DATASOURCE_URL      = 'jdbc:mysql://mysql-dev:3306/test_db?createDatabaseIfNotExist=true'
        SPRING_DATASOURCE_USERNAME = 'root'
        SPRING_DATASOURCE_PASSWORD = 'root'
    }

    stages {
        stage('Build & Test') {
            steps {
                dir("${APP_DIR}") {
                    sh 'mvn -B clean verify'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir("${APP_DIR}") {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar -Dsonar.host.url=http://sonarqube:9000 -Dsonar.projectKey=5SIM1-louay -Dsonar.token=$SONAR_TOKEN -Dsonar.scanner.skipJreProvisioning=true'
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir("${APP_DIR}") {
                    sh "docker build -t ${IMAGE}:${BUILD_NUMBER} -t ${IMAGE}:latest ."
                }
            }
        }

        stage('Deploy (Docker Compose)') {
            steps {
                dir("${APP_DIR}") {
                    sh 'docker compose -f docker-compose.yml up -d --force-recreate --remove-orphans'
                }
            }
        }

        stage('Deploy (Kubernetes)') {
            steps {
                sh 'docker save ${IMAGE}:latest | docker exec -i minikube ctr -n k8s.io images import -'
                sh 'kubectl apply -f k8s/'
                sh 'kubectl rollout restart deployment/app-spring'
                sh 'kubectl rollout status deployment/app-spring --timeout=180s'
            }
        }
    }

    post {
        always {
            echo "Pipeline terminé : ${currentBuild.currentResult}"
        }
    }
}
