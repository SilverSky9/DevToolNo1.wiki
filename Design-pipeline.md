# Design pipeline
ใช้  ``Jenkins`` ที่เป็น Software (Tool) ที่ใช้ทำ CI/CD (Continuous Integration/Continuous Delivery) เพื่อให้เราสามารถที่จะผลิตและส่งมอบ Software ไปยังผู้ใช้ได้อย่างต่อเนื่อง เกิดความราบรื่น และลดต้นทุนด้านเวลาในระหว่างการพัฒนา Software โดยอาศัยหลักการของ Automation การทำทุกอย่างให้เป็นไปอย่างอัตโนมัติ ดังนี้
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

โดยเราจะเขียน Pipeline ไว้บน Jenkins เลย มีข้อดีและข้อเสีย ดังนี้
* ``ข้อดี`` ก็คือ เหมาะกับการทดลองเขียน Pipeline เพื่อทดสอบดูผลลัพธ์ เนื่องจากเราสามารถแก้ไข และทดสอบคำสั่งจาก Jenkins ได้ทันที
* ``ข้อเสีย`` คือ ถ้ามีการย้าย Jenkins Server ต้องทำการเขียน Pipeline บน Jenkins Server ใหม่ทุกครั้ง เพราะไม่ได้ Save เป็น File เก็บไว้

# Frontend
![1647797285382](https://user-images.githubusercontent.com/54405491/159174926-aad7b5a9-1b70-4462-9a36-642e19f80d7f.jpg)
 * ไม่สามารถรัน Component test และ E2E ได้เนื่องจากใช้ Docker
### agent
* เป็นคำสั่งที่เอาไว้บอก Jenkins ว่าจะให้ใช้ executor ตัวใดมา run คำสั่งใน stages ทั้งหมดนี้
```
    agent {
        docker { image 'maven:3.3.3'}
    }
```

### Pull code
* เป็น stage ที่จะทำการ Pull code จาก GitHub branch main
```
    stage('Pull code') {
        steps {
            git branch: 'main', url: 'https://github.com/SilverSky9/DevToolNo1.git'
        }
    }
```

### Download dependency
* เป็น stage ที่จะทำการ Download dependency ต่างๆ ด้วยคำสั่ง ``npm install``
```
    stage('Download dependency') {
        steps {
            sh 'cd frontend'
            sh 'npm install'
        }
    }
```

### Run unit test
* ทำการทดสอบแบบ Unit Test ด้วยคำสั่ง ``npm run test``
```
    stage('Run unit test') {
        steps {
            echo 'npm run test'
        }
    }
```

### Run component test
* ทำการทดสอบแบบ Component Test ด้วยคำสั่ง ``npm run test``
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
* ทำการทดสอบแบบ E2E test ด้วยคำสั่ง ``...``
```
    stage('Run E2E test') {
        steps {
            sh ''
        }
    }
```







# Backend
### agent
* any คือ ใช้ executor ใด ๆ ก็ได้
```
    agent any
```


### tools
* เป็นการเรียกใช้ tools เพื่อนำมาใช้งาน
```
    tools {
        go 'Go 1.18'
        dockerTool 'Docker-compose-for-all-student-from-team10'
    }
```
### environment
* เป็นการ config environment ของระบบ
```
    environment {
        GO114MODULE = 'on'
        CGO_ENABLED = 0 
        GOPATH = "${JENKINS_HOME}/jobs/${JOB_NAME}/builds/${BUILD_ID}"
        COMPOSE_FILE = "docker-compose.yml"
    }
```

### Pull code
* เป็น stage ที่จะทำการ Pull code จาก GitHub branch main
```
    stage('Pull code') {
        steps {
           git branch: 'dev', url: 'https://github.com/SilverSky9/DevToolNo1.git'
        }
    }
```

### Download dependencies
* เป็น stage ที่จะทำการ Download dependency ต่างๆ ด้วยคำสั่ง ``go mod tidy``
```
    stage('Download dependencies') {
        steps {
            dir("backend"){
                sh 'pwd'
                sh 'go mod tidy'
            }
        }
    }
```


### Unit testing
* ทำการทดสอบแบบ Unit Test ของฝั่ง Backend ด้วยคำสั่ง ``go test pin-services.go pin-services_test.go -cover``
```
    stage('Unit test'){
        steps{
            dir("backend"){
                dir("services"){
                    sh 'go test pin-services.go pin-services_test.go -cover'
                }
            }
        }
    }
```


### Deployment
* ยัง deploy ไม่ได้ เพราะไม่สามารถ run docker ได้
```
    stage('Deployment') {
        steps {
            echo 'Now we skip deployment becuase we can\'t run docker'
        }
    }
```

### E2E Testing
* ทำการทดสอบด้วย E2E Testing ไม่ได้ เพราะไม่สามารถ run docker ได้
```
    stage('E2E Testing') {
        steps {
            echo 'Now we skip E2E because we can\'t run docker'
        }
    }
```

### Notification
* ทำการแจ้งเตือนไปที่ email 62070101@it.kmitl.ac.th เมื่อทำ CI/CD สำเร็จ
```
    stage('Noti') {
        steps {
            emailext body: 'Please check job Team-10-Backend ', 
            subject: 'Team-10-Backend successful to CI/CD', 
            to: '62070101@it.kmitl.ac.th'
        }
    }
```