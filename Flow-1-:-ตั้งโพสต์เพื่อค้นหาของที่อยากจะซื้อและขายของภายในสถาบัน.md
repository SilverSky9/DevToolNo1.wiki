# Flow : ตั้งโพสต์เพื่อค้นหาของที่อยากจะซื้อและขายของภายในสถาบัน


# User flow
### ในมุมมองแบ่งตาม Page
![User Flow](https://www.img.in.th/images/176168395506cc831be59c2786359ae7.jpg)
> เมื่อผู้ใช้เปิดมาจะพบกับหน้า Home Page ซึ่งเป็นหน้าหลักการใช้งานที่สามารถดูโพสต์ต่างๆได้ และผู้ใช้สามารถกดปุ่มเพื่อสร้างโพสต์ใหม่ได้เมื่อผู้ใช้กดปุ่มสร้างโพสต์จะเข้าสู่ Create Post Page ซึ่งเมื่อผู้ใช้สร้างโพสต์สำเร็จ จะเข้าสู่หน้า Identify Page ซึ่งจะแสดงเป็น Modal ขึ้นมาในหน้า Create Post Page และเมื่อผู้ใช้กดปุ่มบันทึก จะกลับเข้าสู่หน้า Home Page อีกครั้งและโพสต์ที่สร้างก็จะปรากฏบนฟีดในหน้า Home Page
### ในมุมมองการทำงาน
![user Flow 2](https://files.nopdon.com/user-flow2.png)



# UI flow
![a6049c384ac2427b558c4ac9d70a59b8.jpg](https://www.img.in.th/images/a6049c384ac2427b558c4ac9d70a59b8.jpg)
> * ในหน้า **Home Page** สามารถค้นหาชื่อสินค้าได้จากคำคีย์เวิร์ด และสามารถกรองประเภทของที่ต้องการค้นหาได้จากฟีเจอร์ฟิลเตอร์ นอกจากนี้ในหน้านี้สามารถดูโพสต์ต่างๆ และสามารถสร้างโพสต์ได้อีกด้วย ถ้าผู้ใช้มีการกดปุ่มสร้างโพสต์ก็จะเข้าสู่หน้า Create Post Page
> * ในหน้า **Create Post Page** ผู้ใช้สามารถอัปโหลดรูปภาพที่ต้องการได้ โดยในหน้านี้ผู้ใช้จะต้องให้รายละเอียดที่สำคัญได้แก่ ทำการเลือกว่าต้องการเป็นผู้ยืมหรือผู้ต้องการให้ยืม ชื่อสินค้า เลือกประเภทสินค้า รายละเอียดสินค้า และที่อยู่การติดต่อ หากมีการกรอกรายละเอียดครบสามารถกดปุ่ม ``Post`` ได้หลักจากกดปุ่ม ``Post`` 
และจะมีโพสต์ที่สร้างใหม่ปรากฏอยู่ในหน้าฟีด
> * **PIN Modal** เป็นกล่องข้อความ ที่จะปรากฎขึ้นเมื่อผู้ใช้กดปุ่ม ``Post`` หลังจากที่ได้ทำการอัปโหลดรูปภาพ และรายละเอียดต่างๆแล้ว ในกล่อง PIN Modal จะแสดงชื่อของสินค้า หรือของที่ผู้ใช้ต้องการจะขาย และตัวเลข PIN 4หลัก ของ Postนั้นๆ ซึ่งผู้ใช้ต้องใช้ PIN ดังกล่าวในการยืนยังตัวตนเพื่อ แก้ไขPost ลบPost และดูผู้ที่สนใจPostของตนเพื่อทำการเลือกผู้ที่สนใจในตัวสินค้า และด้านล่างของหมายเลข PIN จะมีปุ่ม ``Save`` เมื่อผู้ใช้กดปุ่ม ``Save`` กล่อง PIN Modaleนี้จะถูกบันทึกเป็นรูปภาพลงในอุปกรณ์ของผู้ใช้ และจะกลับเข้าสู่หน้า Home Page




# Acceptance Tests
### ตัวอย่าง Acceptance Tests Flow 1 : ตั้งโพสต์เพื่อค้นหาของที่อยากจะซื้อและขายของภายในสถาบัน <br/>
สามารถดูรายละเอียดเต็ม ๆ ได้ที่ Google Sheet : [Flow 1 : ตั้งโพสต์เพื่อค้นหาของที่อยากจะซื้อและขายของภายในสถาบัน](https://docs.google.com/spreadsheets/d/18ljhKHo7jnDMbrk7Idj1_IaUVhtqaUVJ9BPbEU_slpo/edit#gid=1391857246)
| Case No. |        Case Name        | Case Description |    Input   |               Expected Result               |              Test Result             |
|:--------:|:-----------------------:|:----------------:|:----------:|:-------------------------------------------:|:------------------------------------:|
|     1    | Search By Keyword Success |   ค้นหาโพสต์สำเร็จ   | เครื่องคิดเลข |    แสดงโพสต์ที่เกี่ยวข้องกับคำค้นหาที่หน้า Home Page    | โชว์โพสต์ที่เกี่ยวข้องกับคำค้นหาที่หน้า Home Page |
|     2    |   Search By Keyword Fail  |  ค้นหาโพสต์ไม่สำเร็จ  | เครื่องคิดเลข | แสดงข้อความที่หน้า Home Page ว่าไม่มีโพสต์ที่เกี่ยวข้องกับคำค้นหานี้ | ไม่โชว์โพสต์ที่เกี่ยวข้องกับคำค้นหาที่หน้า Home Page |
|     3    | Filter Success          |  Filter Success  |  เลือก Tag ของใช้ และเครื่องครัว   |      โชว์หน้า Home Page ที่มีโพส Tagของใช้ และ โพสที่มีTagเครื่องครัว                                       |    Pass  |
|     4    | Filter Fail             |  Filter Fail     |  เลือก Tag ของใช้ และเครื่องครัว   |      Error Message :: Failure (ไม่มีโพสที่เกี่ยวข้อง)                             |  Fail    |
|     5    |  Upload Product Photos Success  |  Upload Photos Success  |    อัปโหลดเป็นสกุลไฟล์รูปภาพ และมีขนาดไม่เกินที่กำหนด   |   แสดงรูปภาพที่ผู้ใช้ได้ทำการอัปโหลด                                          |  Pass    |
|     6    |  Upload Product Photos Fail     |  Upload Photos Fail     |  อัปโหลดไฟล์ที่ไม่ใช่รูปภาพ หรือมีขนาดเกินที่กำหนด |  Error Message :: Failure (ไม่ใช่ไฟล์รูปภาพ หรือไฟล์มีขนาดเกินที่กำหนด) | Fail |



# Technical

## Frontend
![](https://files.nopdon.com/frontend.png)
### Design
เลือกใช้เป็น Next.js และใช้ framework เป็น react boostrap โดยจะมีหน้าหลักๆดังนี้ <br>
**1.Home page โดยจะมี feature ดังนี้**
- search product เป็นการที่ให้ผู้ใช้หาโพสที่ตัวเองต้องการโดยจะเป็น realtime search เมื่อพิมพ์ในช่อง search เสร็จจะทำการแสดงผลให้เลยทันที
- Get product เป็นการที่ผู้ใช้เข้ามาในหน้าเว็บ จะเห็นโพสล่าสุดที่ทุกคนสร้างมา
- Filter by tag เป็นการค้นหาโพสโดยใช้ tag ในการค้นหาทำให้ง่ายและครอบคลุมกับสิ่งของที่เราต้องการมากยิ่งขึ้น<br>

**2.Create post page โดยจะมี feature ดังนี้**

- Upload photo product เป็นส่วนที่ผู้ใช้จะนำรูปภาพที่ตัวเเองต้องการมาใส่ไว้หรือว่าไม่จำเป็นจะต้องใส่ก็ได้
- Add detail post เป็นส่วนที่ผู้ใช้ต้องใส่ข้อมูลรายละเอียดที่ตัวเองต้องการ
- Select catagory จะสามารถเลือกได้ 1 tag ต่อ 1 โพส เพื่อให้คนที่มาตามหาหรือใช้ยืมนั้น ค้นหาได้ง่ายขึ้น

### Test
- UI เป็นไปตามที่ design เอาไว้
- สามารถแสดงผลโพสที่ค้นหาได้อย่างถูกต้อง
-  สามารถแสดงข้อมูลและรูปภาพโพสได้
-  สามารถเลือก tag และแสดงผลตาม tag ที่ต้องการไว้ได้
- สามารถอัพโหลดรูปภาพและแสดงบนโพสได้
- สามารถพิมพ์และแสดงผลข้อมูลบนโพสได้
- สามารถเลือกและจัด tag ได้อย่างถูกต้อง
- มีการ Validate ข้อมูลก่อนโพสได้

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

### Get Post By Type
End point: `/post/getbytype/drink` <br/>
Method: `Get` <br/>
Response : 
```
{
  "status": 200,
  "data": [{
    "product_name": "Cola",
    "product_option": "lend",
    "product_type": "drink",
    "product_tag": "cola",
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

### Create Post
End point: `/post/create` <br/>
Method: `Post` <br/>
Request : 
```
{
  "product_name": "Gucci Belt",
  "product_option": "lend",
  "product_type": "belt",
  "product_tag": "gucci",
  "location": "RNP",
  "phone_number": "0812345678",
  "address": "Uplace"
}
```
```
Response : 
{
  "status": 200,
  "data": {
    "pin_code": "123456"
  }
}
```

## Database
![DB](https://files.nopdon.com/db.png)
### MongoDB Atlas
ต้องการเก็บข้อมูลในรูปแบบของ Object ซึ่งเหมาะสมกับการใช้งานเป็น
ฐานข้อมูลที่ต้องการความหยืดหยุนสูง สามารถมีรูปแบบในการเก็บข้อมูลที่หลายรูปแบบ เหมาะสมกับการที่เราต้องการสร้างโพส คอมเมนต์ และข้อมูลที่เกี่ยวกับการยืม รวมทั้งการจัดเก็บ Token JWT ในการจัดการสิทธิ์การเข้าถึงและอายุของโพส


