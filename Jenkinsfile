pipeline {
    agent {
        docker {
            image 'docker:24.0.7-cli'
            args '-u 0:0 -v /var/run/docker.sock:/var/run/docker.sock -v /home/abhishekujale/.kube:/root/.kube --network host --entrypoint=""'
        }
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/abhishekujale45/tier3-k8s-chat.git'
            }
        }

        stage('Deploy') {
            steps {
                script {
                    sh '''
                        docker compose -p tier3-k8s-chat down --remove-orphans || true
                        docker compose -p tier3-k8s-chat up -d --build
                    '''
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    sh '''
                        sleep 10
                        wget -qO- http://localhost:8000/ > /dev/null || exit 1
                        echo "Frontend on port 8000 is reachable!"
                    '''
                }
            }
        }

        stage('Deploy to K8s') {
            steps {
                script {
                    sh '''
                        # Stop Compose stack so MongoDB port 27017 is freed if needed
                        docker compose -p tier3-k8s-chat down

                        # Install kubectl and kind
                        apk add --no-cache curl
                        curl -LO "https://k8s.io(curl -L -s https://k8s.io)/bin/linux/amd64/kubectl"
                        install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

                        curl -Lo ./kind https://k8s.io
                        install -o root -g root -m 0755 kind /usr/local/bin/kind

                        # Load locally built Compose images into your Kind cluster
                        kind load docker-image tier3-k8s-chat-backend:latest --name kind
                        kind load docker-image tier3-k8s-chat-frontend:latest --name kind

                        # Apply K8s manifests in order
                        kubectl apply -f k8s/namespace.yml
                        kubectl apply -f k8s/sevret.yml
                        kubectl apply -f k8s/mongo-pv.yml
                        kubectl apply -f k8s/mongodb-pvc.yml
                        kubectl apply -f k8s/mongodb-deployment.yml
                        kubectl apply -f k8s/mongodb-service.yml
                        kubectl apply -f k8s/backend-deployment.yml
                        kubectl apply -f k8s/backend-service.yml
                        kubectl apply -f k8s/frontend-deployment.yml
                        kubectl apply -f k8s/fronted-service.yml
                        kubectl apply -f k8s/ingress.yml

                        kubectl get pods -A
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment and tests completed successfully!'
        }
        failure {
            echo 'Deployment or tests failed.'
        }
    }
}
