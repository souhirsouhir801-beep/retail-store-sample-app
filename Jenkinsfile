
pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        CLUSTER = 'eks-shopops'
    }

    stages {
        stage('Initialize AWS') {
            steps {
                script {
                    def account = sh(
                        script: 'aws sts get-caller-identity --query Account --output text',
                        returnStdout: true
                    ).trim()

                    def registry = "${account}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"
                    def repository = "${registry}/retail-ui"

                    env.ECR_REGISTRY = registry
                    env.ECR_REPO = repository

                    echo "AWS Account: ${account}"
                    echo "ECR Registry: ${registry}"
                    echo "ECR Repository: ${repository}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${env.ECR_REPO}:${env.BUILD_NUMBER} src/ui"
                }
            }
        }

        stage('Trivy Security Scan') {
            steps {
                script {
                    sh "trivy image --severity HIGH,CRITICAL --exit-code 0 ${env.ECR_REPO}:${env.BUILD_NUMBER}"
                }
            }
        }

        stage('Push to Amazon ECR') {
            steps {
                script {
                    sh """
                        aws ecr get-login-password --region ${env.AWS_REGION} |
                        docker login --username AWS --password-stdin ${env.ECR_REGISTRY}

                        docker push ${env.ECR_REPO}:${env.BUILD_NUMBER}
                    """
                }
            }
        }

        stage('Deploy to Amazon EKS') {
            steps {
                script {
                    sh """
                        aws eks update-kubeconfig --name ${env.CLUSTER} --region ${env.AWS_REGION}
                        kubectl set image deployment/ui ui=${env.ECR_REPO}:${env.BUILD_NUMBER} -n retail
                        kubectl rollout status deployment/ui -n retail --timeout=180s
                    """
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
