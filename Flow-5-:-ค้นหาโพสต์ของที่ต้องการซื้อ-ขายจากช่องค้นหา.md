# Flow : ค้นหาโพสต์ของที่ต้องการซื้อ/ขายจากช่องค้นหา


# User flow
### ในมุมมองแบ่งตาม Page
![User Flow](https://imgz.io/images/2022/01/30/User_flow5.jpg)
เมื่อผู้ใช้เปิดมาจะพบกับหน้า Home Page ซึ่งเป็นหน้าหลักการใช้งานที่สามารถดูโพสต์ต่างๆได้ และผู้ใช้สามารถกดช่องค้นหาบริเวณด้านบนของหน้า Home Page และกดปุ่มเพื่อค้นหา หลังจากนั้นโพสต์บนหน้า  Home Page จะแสดงเป็นโพสต์ที่เกี่ยวข้องกับคำค้นหา


### ในมุมมองการทำงาน
![user Flow 2]()



# UI flow
![UI flow](https://imgz.io/images/2022/01/30/UI_flow5.jpg)
> * ในหน้า **Home Page** สามารถค้นหาชื่อสินค้าได้จากคำคีย์เวิร์ด และสามารถกรองประเภทของที่ต้องการค้นหาได้จากฟีเจอร์ฟิลเตอร์ นอกจากนี้ในหน้านี้สามารถดูโพสต์ต่างๆ และสามารถสร้างโพสต์ได้อีกด้วย 
> * **ช่องค้นหา** จะอยู่บริเวณด้านบนของหน้า Home Page เมื่อผู้ใช้กดในช่องค้นหาผู้ใช้จะสามารถพิมพ์คำค้นหา และกดปุ่ม ``ค้นหา`` เพื่อทำการค้นหาโพสต์ที่เกี่ยวข้องกับคำที่พิมพ์ในช่องค้นหาได้


# Acceptance Tests
### ตัวอย่าง Acceptance Tests Flow 5 : ค้นหาโพสต์ของที่ต้องการซื้อ/ขายจากช่องค้นหา <br/>
สามารถดูรายละเอียดเต็ม ๆ ได้ที่ Google Sheet : [Flow 5 : ค้นหาโพสต์ของที่ต้องการซื้อ/ขายจากช่องค้นหา]()
| Case No. |        Case Name        | Case Description |    Input   |               Expected Result               |              Test Result             |
|:--------:|:-----------------------:|:----------------:|:----------:|:-------------------------------------------:|:------------------------------------:|
|     1    | Search By Keyword Success |   ค้นหาโพสต์สำเร็จ   | เครื่องคิดเลข |    แสดงโพสต์ที่เกี่ยวข้องกับคำค้นหาที่หน้า Home Page    | โชว์โพสต์ที่เกี่ยวข้องกับคำค้นหาที่หน้า Home Page |
|     2    |   Search By Keyword Fail  |  ค้นหาโพสต์ไม่สำเร็จ  | เครื่องคิดเลข | แสดงข้อความที่หน้า Home Page ว่าไม่มีโพสต์ที่เกี่ยวข้องกับคำค้นหานี้ | ไม่โชว์โพสต์ที่เกี่ยวข้องกับคำค้นหาที่หน้า Home Page |



# Technical

## Frontend
![](https://files.nopdon.com/frontend.png)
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
## API
### Get Post By Post Id
End point: `/post/getpostbyid/10` <br/>
Method: `Get` <br/>
Response : 
```
{
  "status": 200,
  "data": {
    "product_name": "Gucci Belt",
    "product_option": "lend",
    "product_type": "belt",
    "product_tag": "gucci",
    "location": "RNP"
  }
} 
```

### Get All Post
End point: `/post/getall` <br/>
Method: `Get` <br/>
Response : 
```
{
  "status": 200,
  "data": [{
    "product_name": "Gucci Belt",
    "product_option": "lend",
    "product_type": "belt",
    "product_tag": "gucci",
    "location": "RNP"
  }, 
  {
    "product_name": "Green Tea",
    "product_option": "borrow",
    "product_type": "drink",
    "product_tag": "tea",
    "location": "College"
  }]
}
```

### Get Post By Tag
End point: `/post/getbytag/tea` <br/>
Method: `Get` <br/>
Response : 
```
{
  "status": 200,
  "data": [{
    "product_name": "Red Tea",
    "product_option": "lend",
    "product_type": "drink",
    "product_tag": "tea",
    "location": "RNP"
  }, 
  {
    "product_name": "Green Tea",
    "product_option": "borrow",
    "product_type": "drink",
    "product_tag": "tea",
    "location": "College"
  }]
}
```

### Get Post By Name
End point: `/post/getbyname/green` <br/>
Method: `Get` <br/>
Response : 
```
{
  "status": 200,
  "data": [{
    "product_name": "Green Shirt",
    "product_option": "lend",
    "product_type": "cloth",
    "product_tag": "shirt",
    "location": "RNP"
  }, 
  {
    "product_name": "Green Tea",
    "product_option": "borrow",
    "product_type": "drink",
    "product_tag": "tea",
    "location": "College"
  }]
}
```

## Database
![DB](https://files.nopdon.com/db.png)
### MongoDB Atlas
ต้องการเก็บข้อมูลในรูปแบบของ Object ซึ่งเหมาะสมกับการใช้งานเป็น
ฐานข้อมูลที่ต้องการความหยืดหยุนสูง สามารถมีรูปแบบในการเก็บข้อมูลที่หลายรูปแบบ เหมาะสมกับการที่เราต้องการสร้างโพส คอมเมนต์ และข้อมูลที่เกี่ยวกับการยืม รวมทั้งการจัดเก็บ Token JWT ในการจัดการสิทธิ์การเข้าถึงและอายุของโพส
