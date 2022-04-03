## Backend
- [silversky9/team-10-backend](https://hub.docker.com/r/silversky9/team-10-backend)
- [silversky9/team-10-frontend](https://hub.docker.com/r/silversky9/team-10-frontend)
## Frontend
## สรุป Best practices for writing Dockerfiles
## [สรุปการสร้าง Dockerfile](https://github.com/SilverSky9/DevToolNo1/wiki/%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B-Best-practices-for-writing-Dockerfiles)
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