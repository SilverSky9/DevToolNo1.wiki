# Frontend 
```
pipeline {
    agent {
        docker { image 'maven:3.3.3'}
    }
    stages {
        stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/SilverSky9/DevToolNo1.git'
            }
        }
        stage('Download dependency') {
            steps {
                sh 'cd frontend'
                sh 'npm install'
            }
        }
        stage('Run unit test') {
            steps {
                echo 'npm run test'
            }
        }
        stage('Run component test') {
            steps {
                echo 'npm run test'
            }
        }
        stage('Deploy') {
            steps {
                echo ''
            }
        }
        stage('Run E2E test') {
            steps {
                echo ''
            }
        }
    }
}
```
# Backend
```
pipeline {
    agent any
    tools {
        go 'Go 1.18'
        dockerTool 'Docker-compose-for-all-student-from-team10'
    }
    environment {
        GO114MODULE = 'on'
        CGO_ENABLED = 0 
        GOPATH = "${JENKINS_HOME}/jobs/${JOB_NAME}/builds/${BUILD_ID}"
        COMPOSE_FILE = "docker-compose.yml"
    }
    stages {
        stage('Test echo') {
             steps {
                 echo 'test'
             }
         }
        stage('Pull code') {
            steps {
               git branch: 'dev', url: 'https://github.com/SilverSky9/DevToolNo1.git'
            }
        }
        stage('Download dependencies') {
            steps {
               dir("backend"){
                   sh 'pwd'
                   sh 'go mod tidy'
               }
            }
        }
        stage('Unitesting'){
            steps{
                dir("backend"){
                    sh 'go run main.go'
                    sh 'go test ./... -cover'
                }
            }
        }
        stage('Deployment'){
            steps{
                echo 'Now we skip deployment becuase we can\'t run docker '
            }
        }
    }
}
```