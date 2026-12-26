pipeline {
    agent any

    environment {
        IMAGE_NAME = "ranjith41/abode-webapp"
    }

    stages {
        stage('Job1: build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
                sh 'docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest'
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push ${IMAGE_NAME}:${BUILD_NUMBER}'
                    sh 'docker push ${IMAGE_NAME}:latest'
                }
            }
        }

        stage('Job2: test') {
            steps {
                sh '''
                ssh -o StrictHostKeyChecking=no ubuntu@172.31.9.218 "
                  docker pull ${IMAGE_NAME}:latest &&
                  docker rm -f abode-test || true &&
                  docker run -d --name abode-test -p 80:80 ${IMAGE_NAME}:latest
                "
                '''
            }
        }

        stage('Job3: prod') {
            when {
                branch 'master'
            }
            steps {
                sh '''
                ssh -o StrictHostKeyChecking=no ubuntu@172.31.11.27 "
                  docker pull ${IMAGE_NAME}:latest &&
                  docker rm -f abode-prod || true &&
                  docker run -d --name abode-prod -p 80:80 ${IMAGE_NAME}:latest
                "
                '''
            }
        }
    }
}
