# Design pipeline
ใช้  ``Jenkins`` ที่เป็น Software (Tool) ตัวนึงที่เอามาใช้ทำ CI/CD (Continuous Integration/Continuous Delivery) เพื่อให้เราสามารถที่จะผลิตและส่งมอบ Software ไปยังผู้ใช้ได้อย่างต่อเนื่อง เกิดความราบรื่น และลดต้นทุนด้านเวลาในระหว่างการพัฒนา Software โดยอาศัยหลักการของ Automation คือ การทำทุกอย่างให้เป็นไปอย่างอัตโนมัติ ดังนี้
* การ Build Source Code
* การทดสอบ (Test) Source Code
* การ Release Source Code
* การ Deploy Source Code ไปยัง Environment ต่าง ๆ

### โดยเราออกแบบการเขียน steps ต่างๆ ใน pipeline ไว้ดังนี้
* Pull code
* Download dependency
* Run unit test
* Run component test
* Deploy
* Run E2E test
* Code Coverage Report (ถ้ามี ถ้าไม่มีลบด้วย)

โดยเราจะทำเขียน Pipeline ไว้บน Jenkins เลย มีข้อดี และข้อเสีย ดังนี้
* ``ข้อดี`` ก็คือ เหมาะกับการทดลองเขียน Pipeline เพื่อทดสอบดูผลลัพธ์ เนื่องจากเราสามารถแก้ไข และทดสอบคำสั่งจาก Jenkins ได้ทันที
* ``ข้อเสีย`` คือ ถ้ามีการย้าย Jenkins Server ต้องทำการเขียน Pipeline บน Jenkins Server ใหม่ทุกครั้ง เพราะไม่ได้ Save เป็น File เก็บไว้
## Frontend

### agent
* เป็นคำสั่งที่เอาไว้บอก Jenkins ว่าจะให้ใช้ executor ตัวใดมา run คำสั่งใน stages ทั้งหมดนี้
```
    agent {
        docker { image 'maven:3.3.3'}
    }
```

### Pull code
* เป็น stage ที่จะทำการ Pull code จาก GitHub ลงมาที่เครื่อง
```
    stage('Pull code') {
        steps {
            git branch: 'main', url: 'https://github.com/SilverSky9/DevToolNo1.git'
        }
    }
```

### Download dependency
* เป็น stage ที่จะทำการ Download dependency ที่ต้องใช้ภายใน Project
```
    stage('Download dependency') {
        steps {
            sh 'cd frontend'
            sh 'npm install'
        }
    }
```

### Run unit test
* 
```
    stage('Run unit test') {
        steps {
            echo 'npm run test'
        }
    }
```

### Run component test
* 
```
    stage('Run component test') {
        steps {
            echo 'npm run test'
        }
    }
```

### Deploy
* 
```
    stage('Deploy') {
        steps {
            sh ''
        }
    }
```

### Run E2E test
* 
```
    stage('Run E2E test') {
        steps {
            sh ''
        }
    }
```







## Backend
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
### คำอธิบาย
* ``stage('Pull code')`` : เป็น stage ที่จะทำการ Pull code จาก GitHub ลงมาที่เครื่อง
* ``stage('Download dependencies')`` : 
* ``stage('Unitesting')`` : 
* ``stage('Deployment')`` : 