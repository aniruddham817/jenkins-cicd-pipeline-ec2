pipeline {
    agent any

    environment {
        IMAGE_NAME = "aniruddham817/sample-app"
        IMAGE_TAG  = "${BUILD_NUMBER}"
    }

    triggers {
        // GitHub webhook: configure in GitHub repo Settings > Webhooks
        // Payload URL: http://<jenkins-server>:8080/github-webhook/
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Install & Test') {
            steps {
                sh 'pip install -r app/requirements.txt'
                sh 'cd app && python -m pytest test_app.py -v'
            }
        }
        stage('SonarQube Scan') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner -Dsonar.projectKey=sample-app -Dsonar.sources=app'
                }
            }
        }
        stage('Build Docker Image') {
            steps { sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .' }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $IMAGE_NAME:$IMAGE_TAG'
                }
            }
        }
        stage('Deploy to EC2') {
            steps {
                sshagent(['ec2-ssh-key']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ubuntu@\${EC2_HOST} '
                        docker pull $IMAGE_NAME:$IMAGE_TAG &&
                        docker stop sample-app || true &&
                        docker rm sample-app || true &&
                        docker run -d --name sample-app -p 5000:5000 $IMAGE_NAME:$IMAGE_TAG'
                    """
                }
            }
        }
    }

    post {
        always { sh 'docker logout || true' }
        success { echo 'Pipeline completed. App deployed on EC2.' }
        failure { echo 'Pipeline failed. Check the stage logs above.' }
    }
}
