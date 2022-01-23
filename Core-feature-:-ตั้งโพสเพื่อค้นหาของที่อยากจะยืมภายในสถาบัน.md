# User flow

# UI flow

# Acceptance tests

| Case No. | Case Name | Case Description | Input | Expected Result | Test Result |
| --------------- | --------------- | --------------- | --------------- |--------------- |--------------- |
| 17 | Filter Success | Filter Success | เลือก Tag ของใช้ และเครื่องครัว | โชว์หน้า Home Page ที่มีโพสTagของใช้ และ โพสที่มีTagเครื่องครัว | Pass |

![Acceptance tests](https://sv1.picz.in.th/images/2022/01/22/nAIx0e.png)
Google Sheet : [Acceptance tests](https://docs.google.com/spreadsheets/d/18ljhKHo7jnDMbrk7Idj1_IaUVhtqaUVJ9BPbEU_slpo/edit?usp=sharing)

# Technical

## Frontend

## backend
![Back end](https://files.nopdon.com/Backend1.png)
### Design
เลือกใช้ Go Fiber Framework ในการใช้งานหลังบ้าน โดยมีหน้าที่จัดการงานหลังบ้านได้แก่
* ทำการค้นหาโพสที่มี Title คล้ายกับสิ่งที่ผู้ใช้งานต้องการค้นหา
* ทำการค้นหาโพสที่เกี่ยวข้อง เมื่อผู้ใช้งานเลือก Tags ที่ต้องการค้นหา
* ตรวจสอบความถูกต้องของข้อมูลที่ Frontend ส่งมาเพื่อตรวจทานความถูกต้อง
* ดูแลและจัดการ API ที่เกี่ยวข้องในการทำ CRUD ของ mongoDB Database
### Test
เลือกใช้ Go Test เป็นเครื่องมือในการ Test ในภาษา Golang มีความสามารถในการทำการ test รูปแบบต่างๆ และมี Feature เข่น <Br/>
* สามารถทำ unittest สำหรับการทำ Unit Test ได้
### Deploy
เลือกใช้ Docker container และ Deploy โดยเลือกใช้ Golang เป็น docker images 

## Database
![DB](https://files.nopdon.com/db.png)
### MongoDB Atlas
เหตุผลที่เลือกใช้งาน mongoDB เนื่องจากเราต้องการเก็บข้อมูลในรูปแบบของ Object ซึ่งเหมาะสมกับการใช้งานเป็น
ฐานข้อมูลที่ต้องการความหยืดหยุนสูง สามารถมีรูปแบบในการเก็บข้อมูลที่หลายรูปแบบ เหมาะสมกับการที่เราต้องการสร้างโพส คอมเมนต์ และข้อมูลที่เกี่ยวกับการยืม รวมทั้งการจัดเก็บ Token JWT ในการ

### Cloud mongoDB
เหตุผลที่เลือกใช้งาน cloud mongoDB 
* ใช้งานง่าย
* เนื่องจากเป็น DB on cloud สามารถเข้าถึง