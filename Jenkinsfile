pipeline {

        agent any

        stages {

                stage("Fetch the code") {
                        steps{
                                git branch : 'main', url : "https://github.com/PatelViraj3010/webapp.git"
                        }
                }


                stage("Build Image"){
                        steps{
                                sh "docker build -t patelviraj18x/webapp:${BUILD_NUMBER}  ."
                        }
                }


                stage("Login to DockerHub"){
                        steps{
                                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'd70d8b7c-1778-4d85-8702-66f637ef5f86',
                        passwordVariable: 'DOCKER_PASSWORD',
                        usernameVariable: 'DOCKER_USERNAME'
                    )]) {
                        sh 'echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin'
                    }
                }

                        }
                }


                stage("Push to Docker HUb"){

                steps{
                        sh "docker push patelviraj18x/webapp:${BUILD_NUMBER}"
                }
                }

                stage("Update minikube image"){

                steps{
                        sh "kubectl set image deployment webapp nginx=patelviraj18x/webapp:${BUILD_NUMBER} "
                }
                }

        }


}

