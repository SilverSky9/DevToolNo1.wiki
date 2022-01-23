# User flow

# UI flow

# Acceptance tests
![Acceptance tests](https://sv1.picz.in.th/images/2022/01/22/nAIx0e.png)
Google Sheet : [Acceptance tests](https://docs.google.com/spreadsheets/d/18ljhKHo7jnDMbrk7Idj1_IaUVhtqaUVJ9BPbEU_slpo/edit?usp=sharing)

# Technical

## Frontend

## backend
![Back end](https://files.nopdon.com/Backend.png)
### Design
เลือกใช้ Django framework ในการใช้งานหลังบ้าน โดยมีหน้าที่จัดการงานหลังบ้านได้แก่
* ทำการค้นหาโพสที่มี Title คล้ายกับสิ่งที่ผู้ใช้งานต้องการค้นหา
* ทำการค้นหาโพสที่เกี่ยวข้อง เมื่อผู้ใช้งานเลือก Tags ที่ต้องการค้นหา
* ตรวจสอบความถูกต้องของข้อมูลที่ Frontend ส่งมาเพื่อตรวจทานความถูกต้อง
* ดูแลและจัดการ API ที่เกี่ยวข้องในการทำ CRUD ของ mongoDB Database
### Test
เลือกใช้ Pytest เป็นเครื่องมือในการ Test ในภาษา Python มีความสามารถในการทำการ test รูปแบบต่างๆ และมี Feature เข่น <Br/>
* สามารถทำ unittest สำหรับการทำ Unit Test ได้
* Auto-discovery สำหรับการ Test modules และ functions ได้
* รองรับการใช้งานใน Python 3.6 ขึ้นไป
### Deploy
เลือกใช้ Docker container และ Deploy โดยเลือกใช้ Python3 เป็น docker images 

## Database