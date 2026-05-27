pipeline {
    agent any

    environment {
        // Define your Docker Hub registry information
        DOCKER_HUB_USER       = 'your_dockerhub_username'
        BACKEND_IMAGE_NAME    = 'farmer-backend'
        FRONTEND_IMAGE_NAME   = 'farmer-frontend'
        
        // Crucial: The public-facing address of the backend.
        // E.g., http://your-domain.com:5001/api or https://api.farmersmarthelp.com
        VITE_API_URL          = 'http://localhost:5001/api'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Backend') {
            steps {
                dir('farmer-backend') {
                    // Install and compile check
                    sh 'npm install'
                }
            }
        }

        stage('Verify Frontend') {
            steps {
                dir('farmer-frontend') {
                    // Install check
                    sh 'npm install'
                }
            }
        }

        stage('Build Backend Image') {
            steps {
                sh "docker build -t ${DOCKER_HUB_USER}/${BACKEND_IMAGE_NAME}:latest ./farmer-backend"
                sh "docker build -t ${DOCKER_HUB_USER}/${BACKEND_IMAGE_NAME}:${BUILD_NUMBER} ./farmer-backend"
            }
        }

        stage('Build Frontend Image') {
            steps {
                // We pass VITE_API_URL as a build-arg so it gets compiled into the React static files
                sh "docker build --build-arg VITE_API_URL=${VITE_API_URL} -t ${DOCKER_HUB_USER}/${FRONTEND_IMAGE_NAME}:latest ./farmer-frontend"
                sh "docker build --build-arg VITE_API_URL=${VITE_API_URL} -t ${DOCKER_HUB_USER}/${FRONTEND_IMAGE_NAME}:${BUILD_NUMBER} ./farmer-frontend"
            }
        }

        stage('Push to Registry') {
            steps {
                // Authenticate with Docker Hub using credentials securely stored in Jenkins (ID: 'docker-hub-credentials')
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh "echo ${PASS} | docker login -u ${USER} --password-stdin"
                }
                
                sh "docker push ${DOCKER_HUB_USER}/${BACKEND_IMAGE_NAME}:latest"
                sh "docker push ${DOCKER_HUB_USER}/${BACKEND_IMAGE_NAME}:${BUILD_NUMBER}"
                
                sh "docker push ${DOCKER_HUB_USER}/${FRONTEND_IMAGE_NAME}:latest"
                sh "docker push ${DOCKER_HUB_USER}/${FRONTEND_IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }

    post {
        always {
            // Clean up workspace to prevent disk bloat
            cleanWs()
        }
        success {
            echo "CI Pipeline completed successfully! Images have been built and pushed to the registry."
        }
        failure {
            echo "CI Pipeline failed. Check Jenkins console log for details."
        }
    }
}
