pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checkout successful'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t jenkins-multibranch-demo .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Docker image'
                sh 'docker image inspect jenkins-multibranch-demo'
            }
        }

        stage('Package') {
            steps {
                echo 'Docker image packaged successfully'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Docker container'
                sh 'docker rm -f jenkins-demo || true'
                sh 'docker run -d --name jenkins-demo -p 8081:80 jenkins-multibranch-demo'
            }
        }
    }
}
