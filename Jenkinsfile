pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'abhishek99280'
        IMAGE_NAME = 'site-under-construction'
        DEPLOYMENT_NAME = 'site-app'
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER .'
                sh 'docker tag $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER $DOCKERHUB_USER/$IMAGE_NAME:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh 'docker push $DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER'
                    sh 'docker push $DOCKERHUB_USER/$IMAGE_NAME:latest'
                }
            }
        }

        stage('Update Kubernetes Deployment') {
            steps {
                sh 'kubectl set image deployment/$DEPLOYMENT_NAME site-under-construction=$DOCKERHUB_USER/$IMAGE_NAME:$BUILD_NUMBER'
                sh 'kubectl rollout status deployment/$DEPLOYMENT_NAME'
            }
        }
    }
}
