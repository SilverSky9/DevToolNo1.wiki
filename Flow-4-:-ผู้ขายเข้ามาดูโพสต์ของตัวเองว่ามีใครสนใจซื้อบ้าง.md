# Flow 4 : ผู้ขายเข้ามาดูโพสต์ของตัวเองว่ามีใครสนใจซื้อบ้าง


# User flow
### ในมุมมองแบ่งตาม Page
![user-flow](https://files.nopdon.com/devtools/flow4-userflow.png)
[Full image](https://files.nopdon.com/devtools/flow4-userflow.png)

### ในมุมมองการทำงาน


# UI flow
### Part 1
![ui-flow](https://files.nopdon.com/devtools/Flow4-uiflow1.png)
[Full image](https://files.nopdon.com/devtools/Flow4-uiflow1.png)<Br/>
เมื่อผู้ใช้งานที่เป็นเจ้าของโพส ต้องการเข้ามาดูรายชื่อคนที่สนใจในสินค้าของเราจะมีขั้นตอนการทำงานดังนี้
* คลิก ปุ่ม ``option`` บนขวาเลือก ``View`` 
* จะมีหน้าต่าง modal ขึ้นมาเพื่อให้ผู้ใช้ยืนยันตัวตนว่าเป็นเจ้าของโพสจริง
* เจ้าของโพสกรอก PIN 4 หลัก ที่ได้จากเมื่อมีการสร้างโพสเสร็จสิ้น แล้วกด Confirm
* เมื่อ PIN 4 หลักถูกต้องจะสามารถเข้ามารายชื่อผู้ที่ต้องการซื้อสินค้าของโพสนี้ได้
* เลือกรายชื่อที่ต้องการติดต่อกลับโดยกดปุ่ม ``Select``
* จะแสดง modal ที่ขึ้นรายละเอียดของคนที่ต้องการซื้อสินค้า

### Part 2
![ui-flow](https://files.nopdon.com/devtools/Flow4-uiflow2.png)
[Full image](https://files.nopdon.com/devtools/Flow4-uiflow2.png)<Br/>
> ผู้ใช้งานสามารถเลือก ``Cancel`` เพื่อทำการยกเลิกการขายกับผู้สนใจคนนี้ <Br/>
> ผู้ใช้งานสามารถเลือก ``Complete`` เพื่อทำการจบการขายกับผู้สนใจคนนี้ <Br/>
> ผู้ใช้งานสามารถเลือก ``Back`` เพื่อย้อนกลับการไปหน้า View post details
# Technical
## Frontend
![](https://files.nopdon.com/frontend.png)
[Full image](https://files.nopdon.com/frontend.png)
### Design
เลือกใช้เป็น Next.js และใช้ framework เป็น react boostrap โดยจะมีหน้าหลักๆดังนี้ <br>
**1.Home page โดยจะมี feature ดังนี้**
- search product เป็นการที่ให้ผู้ใช้หาโพสที่ตัวเองต้องการโดยจะเป็น realtime search เมื่อพิมพ์ในช่อง search เสร็จจะทำการแสดงผลให้เลยทันที
- Get product เป็นการที่ผู้ใช้เข้ามาในหน้าเว็บ จะเห็นโพสล่าสุดที่ทุกคนสร้างมา
- Filter by tag เป็นการค้นหาโพสโดยใช้ tag ในการค้นหาทำให้ง่ายและครอบคลุมกับสิ่งของที่เราต้องการมากยิ่งขึ้น<br>

### Test
- UI เป็นไปตามที่ design เอาไว้
- สามารถแสดงผลโพสที่ค้นหาได้อย่างถูกต้อง
-  สามารถแสดงข้อมูลและรูปภาพโพสได้

### Deploy
เลือกใช้ Docker container และ Deploy โดยเลือกใช้ Nginx เป็น docker images


## Backend
![Back end](https://files.nopdon.com/Backend1.png)<Br/>
[Full image](https://files.nopdon.com/Backend1.png)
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

# Acceptance Tests
### ตัวอย่าง Acceptance Tests Flow 4 : ผู้ขายเข้ามาดูโพสต์ของตัวเองว่ามีใครสนใจซื้อบ้าง <br/>
ดูรายละเอียดเต็ม ๆ ได้ที่ Google Sheet : [Flow 4 : ผู้ขายเข้ามาดูโพสต์ของตัวเองว่ามีใครสนใจซื้อบ้าง](https://docs.google.com/spreadsheets/d/18ljhKHo7jnDMbrk7Idj1_IaUVhtqaUVJ9BPbEU_slpo/edit#gid=316030227)
|Case No.|      Case Name       | Case Description |    Input   |               Expected Result               |              Test Result             |
|:------:|:--------------------:|:----------------:|:----------:|:-------------------------------------------:|:------------------------------------:|
|1       |เจ้าของโพสต์เข้ามาดูรายชื่อคนที่สนใจในสินค้าของตน| เจ้าของโพสต์เข้ามาดูรายชื่อคนที่สนใจในสินค้าของตน| PIN CODE| เจ้าของโพสต์เข้ามาดูว่ามีใครสนใจสินค้าของตนบ้างที่หน้า View Post| หลังจากกรอก PIN CODE จะพาผู้ใช้มาที่หน้า View Post| เจ้าของโพสต์เลือกรายชื่อที่ต้องการติดต่อกลับได้| หลังจาก Select แล้วจะนำเจ้าของโพสต์ไปที่หน้า Detail Contact| 
|2       |เจ้าของโพสต์เลือกรายชื่อคนที่สนใจในสินค้าของตน| เจ้าของโพสต์เลือกรายชื่อคนที่สนใจในสินค้าของตน| PIN CODE, Select| เจ้าของโพสต์เลือกรายชื่อที่ต้องการติดต่อกลับได้| หลังจาก Select แล้วจะนำเจ้าของโพสต์ไปที่หน้า Detail Contact|
|3       |จบการซื้อขาย| เจ้าของโพสต์จบการขายกับผู้ซื้อคนนี้| PIN CODE, Select, Complete| หลังจากกดปุ่ม Complete จะเด้ง Modal pop up ให้เจ้าของโพสต์กดปุ่ม Yes เพื่อเป็นการจบการขายกับผู้ซื้อคนนี้| หลังจากเจ้าของโพสต์จบการซื้อขายแล้วจะกลับมาที่หน้า View Post|
|4       |ปฏิเสธการซื้อขาย| เจ้าของโพสต์ปฎิเสธการซื้อขายกับผู้ซื้อคนนี้| PIN CODE, Cancel| หลังจากกดปุ่ม Cancel จะเด้ง Modal pop up ให้เจ้าของโพสต์กดปุ่ม Yes เพื่อเป็นการปฏิเสธการขายกับผู้ซื้อคนนี้| หลังจากเจ้าของโพสต์ปฏิเสธการซื้อขายแล้วจะกลับมาที่หน้า View Post|
|5       |กลับหน้า View Post| เจ้าของโพสต์ต้องการกลับไปที่หน้า View Post| PIN CODE, Back| หลังจากกดปุ่ม Back ให้นำผู้ใช้กลับมาที่หน้า View Post| นำผู้ใช้กลับมาที่หน้า View Post|
|6       |ไม่มี PIN CODE| เจ้าของโพสต์จำ PIN CODE ไม่ได้ หรือไม่ได้บันทึกรูปไว้| ไม่มี PIN CODE| เจ้าของโพสต์ไม่สามารถเข้าไปดูว่ามีใครสนใจสินค้าของตนบ้าง และไม่สามารถทำการซื้อขายกันได้ เนื่องจากไม่มี PIN CODE| ไม่สามารถดูว่าใครสนใจสินค้าบ้าง และไม่สามารถทำการซื้อขายกันได้|
|7       |มี PIN CODE| เจ้าของโพสต์จำ PIN CODE ได้| มี PIN CODE|เจ้าของโพสต์สามารถเข้าไปดูว่ามีใครสนใจสินค้าของตนบ้าง และสามารถทำการซื้อขายกันได้| สามารถดูว่าใครสนใจสินค้าบ้าง และสามารถทำการซื้อขายกันได้|

* Select, Cancel, Complete, Back เป็น Button type boolean
* PIN CODE type int
# API
### Get all customer
End point: `/getallcustomer/:post_id/:pin_code` <br/>
Method: `Get` <br/>
Response : 
```
{
  "status": 200,
  "data": [
        {
          "ObjectId" : "0124501233454"
          "Name": "ชาวบ้าน 1",
        }
        {
          "ObjectId" : "0134657345456"
          "Name": "ชาวบ้าน 2",
        }
        {
          "ObjectId" : "045673456564"
          "Name": "ชาวบ้าน 3",
        }
  ]
} 
```
### Get customer info
End point: `/getcustomerinfo/:post_id/:user_id` <br/>
Method: `Get` <br/>
Request:
```
cookie: {
   post : {[
      {
       post_id:  1, 
       pin_code: 123456
      },
      {
       post_id: 2,
       pin_code: 275476
      }
   ]}
 }
```
Response : 
```
{
  "status": 200,
  "data": [
        {
          "ObjectId" : "0124501233454"
          "Name": "ชาวบ้าน 1",
          "Contact": "02-2345678",
          "location": "RNP",
          "description": "อยู่ใต้ฟ้าบนดิน และในใจเธอ"
      }
  ]
} 
```