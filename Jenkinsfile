pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        CLUSTER = 'eks-shopops'
        ECR_REGISTRY = ''
        ECR_REPO = ''
    }

    stages {
        stage('Initialize AWS') {
            steps {
                script {
                    def account = sh(
                        script: 'aws sts get-caller-identity --query Account --output text',
                        returnStdout: true
                    ).trim()

                    env.ECR_REGISTRY = "${account}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"
                    env.ECR_REPO = "${env.ECR_REGISTRY}/retail-ui"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${ECR_REPO}:${BUILD_NUMBER} src/ui"
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh "trivy image --severity HIGH,CRITICAL --exit-code 0 ${ECR_REPO}:${BUILD_NUMBER}"
            }
        }

        stage('Push to Amazon ECR') {
            steps {
                sh """
                    aws ecr get-login-password --region ${AWS_REGION} |
                    docker login --username AWS --password-stdin ${ECR_REGISTRY}

                    docker push ${ECR_REPO}:${BUILD_NUMBER}
                """
            }
        }

        stage('Deploy to Amazon EKS') {
            steps {
                sh """
                    aws eks update-kubeconfig --name ${CLUSTER} --region ${AWS_REGION}
                    kubectl set image deployment/ui ui=${ECR_REPO}:${BUILD_NUMBER} -n retail
                    kubectl rollout status deployment/ui -n retail --timeout=180s
                """
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
