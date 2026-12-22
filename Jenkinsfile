pipeline{
    agent any
    environment{
        CONTAINER_NAME="nestjs.app"
        IMAGE_NAME="nestjs-image"
        EMAIL="akashassassin2005@gmail.com"
        PORT="3000"
    }
    stages{
        stage('Clone Repo'){
            steps{
                git branch: 'main' , url: 'https://github.com/Akash555-Ajith/CI-CD-pipeline-using-jenkins-github-webhook-ubuntu-AWS-EC2-Docker.git'
            }
        }

        stage('Build Docker Image'){
            steps{
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Stop and Remove Previous Container'){
            steps{
                sh '''
                    docker stop $CONTAINER_NAME || true
                    docker rm $CONTAINER_NAME || true
                '''
            }
        }

        stage('Docker Conatiner Run'){
            steps{
                sh '''
                    docker run -d -p ${PORT}:${PORT} --name $CONTAINER_NAME $IMAGE_NAME || true
                    docker rm $CONTAINER_NAME || true
                '''
            }
        }

        stage('Send Email Notification'){
            steps{
                emailtext(
                    subject: "Nestjs App Deployed Successfully on EC2",
                    body: "Your nestjs app is deployed http://13.238.142.84:${PORT}/",
                    to: "${EMAIL}"
                )
            }
        }
    }
}
