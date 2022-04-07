## Backend
- [silversky9/team-10-backend](https://hub.docker.com/r/silversky9/team-10-backend)
- [silversky9/team-10-frontend](https://hub.docker.com/r/silversky9/team-10-frontend)
## Frontend
## [สรุป Best practices for writing Dockerfiles](https://github.com/SilverSky9/DevToolNo1/wiki/%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B-Best-practices-for-writing-Dockerfiles)
## สรุปการสร้าง Dockerfile
# Backend
<img width="596" alt="image" src="https://user-images.githubusercontent.com/30598909/161383075-4c9a8a7c-e269-418e-af00-40f0087a5d9a.png"> <br>
* image ที่ใช้คือ golang 1.17-alpine
* ติดตั้ง cors
* ติดตั้ง go air 
* ติดตั้ง package ของ go <br>
เนื่องจาก Dockerfile ใช้ในการช่วง dev ด้วย ทำให้ทีมตัดสินใจที่ยังไม่ build binary file ออกมา โดยวางแผนที่จะใช้ใน v.2.0
# Frontend
<img width="981" alt="image" src="https://user-images.githubusercontent.com/30598909/161389262-da6119ab-f11d-4087-8d6a-7519a288d45f.png"><br>
* Copy package.json ไปยัง /app/ ภายใน Container
* ติดตั้ง package 
* Build static file และ export ออกมา
* นำ Output จาก Stage Build นำมา Deploy ใน Path ของ nginx
# Best practices in Dockerfile
## Dockerfile instructions
* ใช้ Alpine ในการใช้งานเป็น Base OS ของ Docker container ที่เป็น Linux distributes ที่มีขนาดเล็ก เพื่อไม่ให้ขนาดของ Docker image มีขนาดใหญ่เกินไป โดยปัจจุบันมีขนาดที่น้อยกว่า 6 MB <Br>
![image](https://user-images.githubusercontent.com/30598909/162216132-5b1172a9-5d45-40b5-abd2-aeacad0cc52e.png)
## Use multi-stage builds
* ใช้งาน multi-stage builds ใน Dockerfile ของ front end เพื่อช่วยลด Layer ในการทำงานของ Dockerfile 
![image](https://user-images.githubusercontent.com/30598909/162216318-80b183f5-c6b7-479e-b11b-e7da3915fa75.png)
## Don’t install unnecessary packages
* ไม่ติดตั้ง Package ที่ไม่มีความจำเป็นใน Dockerfile
เพื่อไม่ให้ขนาดของ Docker image ใหญ่จนเกินไป และใช้เวลานานในการ Build จึงไม่ควรติดตั้ง Packge ที่ไม่ใช้งานหรือไม่มีความจำเป็นในการใช้งาน Docker
## RUN
![image](https://user-images.githubusercontent.com/30598909/162218226-56eaaada-5b93-46b7-bec7-318d04abda9b.png)
* แยกคำสั่งออกมาเป็น Array เพื่อทดแทนการใช้งานคำสั่งในรูปแบบ String เพื่อลดความผิดพลาดในการพิมพ์ Spacebar ในคำสั่ง