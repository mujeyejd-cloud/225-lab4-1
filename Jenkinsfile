

pipeline {
    agent any

    environment {
        DOCKER_CREDENTIALS_ID = 'roseaw-dockerhub'
        DOCKER_IMAGE = 'cithit/mujeyejd'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        GITHUB_URL = 'https://github.com/mujeyejd-cloud/225-lab4-1.git'
    }

    stages {
        stage('Checkout') {
            steps {
                cleanWs()
                checkout([$class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[url: "${GITHUB_URL}"]]
                ])
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://registry.hub.docker.com',
                        "${DOCKER_CREDENTIALS_ID}"
                    ) {
                        docker.build("${DOCKER_IMAGE}:${IMAGE_TAG}")
                    }
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        "${DOCKER_CREDENTIALS_ID}"
                    ) {
                        docker.image("${DOCKER_IMAGE}:${IMAGE_TAG}").push()
                    }
                }
            }
        }

        stage('Deploy to Dev Environment') {
            steps {
                withCredentials([file(
                    credentialsId: 'mujeyejd-fl26',
                    variable: 'KUBECONFIG'
                )]) {
                    sh '''
                        sed -i "s|cithit/mujeyejd:latest|cithit/mujeyejd:${BUILD_NUMBER_TAG}|" deployment-dev.yaml
                        kubectl --kubeconfig="$KUBECONFIG" apply -f deployment-dev.yaml
                    '''
                }
            }
        }

        stage('Check Kubernetes Cluster') {
            steps {
                withCredentials([file(
                    credentialsId: 'mujeyejd-fl26',
                    variable: 'KUBECONFIG'
                )]) {
                    sh 'kubectl --kubeconfig="$KUBECONFIG" get all'
                }
            }
        }
    }

    post {
        success {
            slackSend color: "good",
                message: "Build Completed: ${env.JOB_NAME} ${env.BUILD_NUMBER}"
        }
        unstable {
            slackSend color: "warning",
                message: "Build Completed: ${env.JOB_NAME} ${env.BUILD_NUMBER}"
        }
        failure {
            slackSend color: "danger",
                message: "Build Completed: ${env.JOB_NAME} ${env.BUILD_NUMBER}"
        }
    }
}
