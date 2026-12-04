pipeline {
    agent {
        docker {
            image 'docker:24.0.7-cli'
            // Added -v /home/abhishekujale/.kube:/root/.kube so kubectl can connect to your cluster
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
                    sh 'docker compose -p tier3-k8s-chat up -d --build'
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    sh '''
                        sleep 5
                        wget -qO- http://localhost:5001/health
                        wget -qO- http://localhost/ || exit 1
                    '''
                }
            }
        }

        stage('Deploy to K8s') {
            steps {
                script {
                    sh '''
                        # Install kubectl inside the Alpine docker-cli agent
                        apk add --no-cache curl
                        curl -LO "https://k8s.io(curl -L -s https://k8s.io)/bin/linux/amd64/kubectl"
                        install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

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
