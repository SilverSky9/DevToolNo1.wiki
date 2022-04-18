# สรุปการพัฒนาที่เพิ่มเติมของ Team 10
## การออกแบบ Diagram สำหรับทีม
ทีมของเราได้ออกแบบ Diagram เพื่อให้ผู้ใช้งานและทีมมีความเข้าใจเกี่ยวกับโครงสร้างของระบบมากขึ้น
![team-10-diagram](https://user-images.githubusercontent.com/30598909/163798817-c9ad8962-d846-484a-8b1a-e9d80284250e.png)
โดยระบบของเราแบ่งออกเป็น 3 Service หลักได้แก่
* Frontend
* Backend
* Database
### Frontend
Target Deploy: ``159.65.12.177`` <br/>
Available service: team10_nginx <br/>
ทำหน้าที่ให้บริการหน้าเว็บของโปนเจค สามารถเข้าใช้งานได้ที่ [159.65.12.177:8010](http://159.65.12.177:8010)

### Backend
Target Deploy: ``159.223.45.216`` <br/>
Available service: team10_go <br/>
ทำหน้าที่ให้เป็นบริการที่ให้ Query ข้อมูลจาก Postgres DB ให้ สามารถเข้าใช้งานได้ที่ [159.223.45.216:3010](http://159.223.45.216:3010)

### Database
Target Deploy: ``128.199.128.171`` <br/>
Available service: 
* Postgres DB
* PGadmin <br/>
ทำหน้าที่ให้เป็นบริการที่ให้ Database สำหรับการเก็บข้อมูลของเว็บไซค์โปรเจค ให้ สามารถเข้าใช้งานได้ที่ [128.199.128.171](http://128.199.128.171:5050)

## การ Build Golang สำหรับการ
จากคำแนะนำของอาจารย์ ทีมของเราได้ทำการเปลี่ยนใช้ Air ที่เป็น Libery สำหรับขั้นตอนการพัฒนามาใช้งานการ Build ออกมาให้เป็น Binary
``` 
#Build stage 
FROM golang:1.17-alpine AS Build
# RUN apk add build-base git breezy mercurial gcc
RUN ["go", "get", "github.com/rs/cors"]
COPY . /src
RUN cd /src && go build -o goapp

#Final stage
FROM alpine:3.15.4
WORKDIR /app
COPY --from=Build /src/goapp /app/
ENTRYPOINT [ "./goapp" ]
```
โดยใช้งาน Multistage ในการใช้ Build

