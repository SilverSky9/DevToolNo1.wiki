# Design pipeline

## Frontend
```
pipeline {
    agent {
        docker { image 'maven:3.3.3'}
    }
    stages {
        stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-tdd-nodejs-20201018.git'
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
### คำอธิบาย
* ``stage('Pull code')`` : เป็น stage ที่จะทำการ Pull code จาก GitHub ลงมาที่เครื่อง
* ``stage('Download dependency')`` : เป็น stage ที่จะทำการ Download dependency ที่ต้องใช้ภายใน Project
* ``stage('Run unit test')`` : 
* ``stage('Run component test')`` : 
* ``stage('Deploy')`` : 
* ``stage('Run E2E test')`` : 


## Backend
### คำอธิบาย