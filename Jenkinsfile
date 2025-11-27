pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/atul23g/anik_exam.git'
            }
        }

        stage('Pre-check Docker') {
            steps {
                script {
                    def dockerExists = sh(script: "docker --version", returnStatus: true)
                    if (dockerExists != 0) {
                        error("❌ Docker is NOT installed on this Jenkins node.")
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t urbanbasket-svc:3 ."
            }
        }

        stage('Run Container') {
            steps {
                sh """
                docker rm -f urbanbasket-svc || true
                docker run -d --name urbanbasket-svc -p 12088:12088 urbanbasket-svc:3
                """
            }
        }
    }

    post {
        success {
            echo "UrbanBasket Flask service is running on port 12088"
        }
    }
}
