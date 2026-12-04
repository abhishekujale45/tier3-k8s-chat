pipeline {
        agent {
        docker {
            image 'docker:24.0.7-cli'
            // Mount the host's Docker socket so docker-compose can build/run containers on the host
            args '-v /var/run/docker.sock:/var/run/docker.sock --network host'
        }
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/abhishekujale45/tier3-k8s-chat.git'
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

        stage('Deploy') {
            steps {
                script {
                    sh 'docker compose -p tier3-k8s-chat up -d --build'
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
