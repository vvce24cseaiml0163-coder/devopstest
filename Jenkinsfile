pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "karthici071/proj3"
        IMAGE_TAG = "build-${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                git branch: 'main',
                    url: 'https://github.com/vvce24cseaiml0163-coder/devopstest.git'
            }
        }

        stage('Application Build') {
            steps {
                echo 'Building Java application...'
                bat 'mvn clean package'
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .'
            }
        }

        stage('Docker Image Tagging') {
            steps {
                echo 'Tagging Docker image...'
                bat '''
                    docker tag %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing Docker image to Docker Hub...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off

                        if "%DOCKER_USERNAME%"=="" (
                            echo ERROR: Docker username is empty!
                            exit /b 1
                        )

                        if "%DOCKER_PASSWORD%"=="" (
                            echo ERROR: Docker password is empty!
                            exit /b 1
                        )

                        echo Logging into Docker Hub...

                        echo %DOCKER_PASSWORD% | docker login -u %DOCKER_USERNAME% --password-stdin

                        if errorlevel 1 (
                            echo Docker login failed!
                            exit /b 1
                        )

                        echo Pushing versioned image...

                        docker push %DOCKER_IMAGE%:%IMAGE_TAG%

                        if errorlevel 1 exit /b 1

                        echo Pushing latest image...

                        docker push %DOCKER_IMAGE%:latest

                        if errorlevel 1 exit /b 1

                        echo Docker images pushed successfully!

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker image pushed to Docker Hub!'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check Jenkins console output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
