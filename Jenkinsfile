pipeline{
    agent any

    environment {
        dockerhub_user = 'parte15'
    }

    stages{
        stage('code checkout ') {
            steps{
                git branch: 'main', url: 'https://github.com/15Vaibhavparte/fusionpact-devops-challenge.git'
            }
        }

        stage('build & test') {
            steps{
                sh '''  
                python3 -m compileall backend/app
                docker compose config --quiet
                '''   
            }
        }

        stage('build docker image') {
            steps{
                 sh '''
                    docker build -t fpact-frontend:${BUILD_NUMBER} ./frontend
                    docker build -t fpact-backend:${BUILD_NUMBER} ./backend
                    '''                
                }
            }
  
        stage('tag and push to dockerhub') {
            steps{
                script {
                    withCredentials([usernamePassword(credentialsId: "dockerhub-creds", usernameVariable: "DOCKER_USER", passwordVariable: "DOCKER_PASS")]) {
                        sh '''
                    
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER -p $DOCKER_PASS

                        // Tag the images with the build number and latest tag    
                        docker tag fpact-frontend:${BUILD_NUMBER} $dockerhub_user/fpact-frontend:${BUILD_NUMBER}
                        docker tag fpact-frontend:${BUILD_NUMBER} $dockerhub_user/fpact-frontend:latest
                        docker tag fpact-backend:${BUILD_NUMBER} $dockerhub_user/fpact-backend:${BUILD_NUMBER}
                        docker tag fpact-backend:${BUILD_NUMBER} $dockerhub_user/fpact-backend:latest

                        // Push the images to Docker Hub       
                        docker push $dockerhub_user/fpact-frontend:${BUILD_NUMBER}
                        docker push $dockerhub_user/fpact-frontend:latest
                        docker push $dockerhub_user/fpact-backend:${BUILD_NUMBER}
                        docker push $dockerhub_user/fpact-backend:latest
                        
                        docker logout
                        '''
                    }
                }
            }
        }

        stage('deploy to production') {
            steps{
                sh '''
                docker compose down
                docker compose up -d
                '''
            }
        }
    }
}