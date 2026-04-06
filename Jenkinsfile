pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "bedersaad/devops-spring"
        DOCKER_TAG = "latest"
        NAMESPACE = "devops"
    }

    stages {
        stage('GIT') {
            steps {
                echo "Getting Project from Git"
                git branch: 'main', url: 'https://github.com/BederSaad/devops'
            }
        }

        stage('MVN CLEAN') {
            steps {
                sh 'mvn clean'
            }
        }

        stage('MVN COMPILE') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('MVN SONARQUBE') {
            steps {
                sh 'mvn sonar:sonar \
                    -Dsonar.host.url=http://192.168.33.10:9000 \
                    -Dsonar.login=54f92d29f786c240c0b72791319f0cbdc5d344db'
            }
        }

        stage('Docker Build & Push') {
            steps {
                echo 'Building Docker image...'
                sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh "echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin"
                    sh "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                }
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                echo 'Deploying to Kubernetes...'
                sh "kubectl apply -f /home/vagrant/k8s-atelier/pv-sql.yaml"
                sh "kubectl apply -f /home/vagrant/k8s-atelier/pvc-sql.yaml"
                sh "kubectl apply -f /home/vagrant/k8s-atelier/deploy-sql.yaml"
                sh "kubectl apply -f /home/vagrant/k8s-atelier/service-sql.yaml"
                sh "kubectl apply -f /home/vagrant/k8s-atelier/configmap-spring.yaml"
                sh "kubectl apply -f /home/vagrant/k8s-atelier/secret-spring.yaml"
                sh "kubectl apply -f /home/vagrant/k8s-atelier/deploy-spring.yaml"
                sh "kubectl apply -f /home/vagrant/k8s-atelier/service-spring.yaml"
                sh "kubectl rollout restart deployment/spring-app-deployment -n ${NAMESPACE}"
                sh "kubectl rollout status deployment/spring-app-deployment -n ${NAMESPACE}"
                sh "kubectl get pods -n ${NAMESPACE}"
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
