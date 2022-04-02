## Backend
- [silversky9/team-10-backend](https://hub.docker.com/r/silversky9/team-10-backend)
## Frontend
## สรุปการสร้าง Dockerfile
# Backend
<img width="596" alt="image" src="https://user-images.githubusercontent.com/30598909/161383075-4c9a8a7c-e269-418e-af00-40f0087a5d9a.png"> <br>
* image ที่ใช้คือ golang 1.17-alpine
* ติดตั้ง cors
* ติดตั้ง go air 
* ติดตั้ง package ของ go <br>
เนื่องจาก Dockerfile ใช้ในการช่วง dev ด้วย ทำให้ทีมตัดสินใจที่ยังไม่ build binary file ออกมา โดยวางแผนที่จะใช้ใน v.2.0