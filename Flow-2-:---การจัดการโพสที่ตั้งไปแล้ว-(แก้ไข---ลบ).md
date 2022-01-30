# Flow 2 : การจัดการโพสต์ที่ตั้งไปแล้ว (แก้ไข / ลบ)


# User flow
### ในมุมมองแบ่งตาม Page
![User-flow](https://www.img.in.th/images/f97a3ff26f624b907207f2106f9b64af.png)
[Full Screen](https://www.img.in.th/images/f97a3ff26f624b907207f2106f9b64af.png)
> * เริ่มจากผู้ใช้เข้าสู้หน้าหลักการใช้งาน 
> * เมื่อต้องการแก้ไข / ลบ โพสต์ผู้ใช้ต้องทำการใส่ PIN ที่ได้รับมาในตอนแรกที่ได้ตั้งโพสต์ไว้เพื่อทำการยืนยันตัวตน
> * หลังจากผู้ใช้ยืนยันตัวตนสำเร็จจะเข้าสู่หน้า Detail Post เพื่อทำการแก้ไข / ลบ โพสต์
> * เมื่อทำการแก้ไข / ลบโพสต์สำเร็จจะกลับเข้าสู่หน้าหลักการใช้งาน


### ในมุมมองการทำงาน


# UI flow
![059a67d282588c1636a2750d9a9ca30b.png](https://www.img.in.th/images/059a67d282588c1636a2750d9a9ca30b.png)
[Full Screen](https://www.img.in.th/images/059a67d282588c1636a2750d9a9ca30b.png)

# Acceptance Tests
### ตัวอย่าง Acceptance Tests Flow 2 : การจัดการโพสต์ที่ตั้งไปแล้ว (แก้ไข / ลบ) <br/>
ดูรายละเอียดเต็ม ๆ ได้ที่ Google Sheet : [Flow 2 : การจัดการโพสต์ที่ตั้งไปแล้ว (แก้ไข / ลบ)](https://docs.google.com/spreadsheets/d/18ljhKHo7jnDMbrk7Idj1_IaUVhtqaUVJ9BPbEU_slpo/edit#gid=274414651)
|Case No.|      Case Name       | Case Description |    Input   |               Expected Result               |              Test Result             |
|:------:|:--------------------:|:----------------:|:----------:|:-------------------------------------------:|:------------------------------------:|
|1       |Edit Post Success     |แก้ไขโพสต์สำเร็จ     |PIN CODE, Toggle ต้องการขาย / ต้องการซื้อ, Product Name, Product Type, Address, Product Detail, Photos |ผู้ใช้สามารแก้ไขโพสต์ได้ |โชว์โพสต์พร้อมข้อมูลที่ถูกแก้ไขแล้วที่หน้า Home Page| 
|2       |Edit Post Fail        |แก้ไขโพสต์ไม่สำเร็จ |PIN CODE, Toggle ต้องการขาย / ต้องการซื้อ, (-) , (-) , Address, Product Detail, Photos |ผู้ใช้ไม่สามารแก้ไขโพสต์ได้เนื่องจากกรอกข้อมูลไม่ครบ และแสดงข้อความ "ไม่สามารถบันทึกได้ กรุณากรอกข้อมูลให้ครบถ้วน" |โชว์ Error Message ที่หน้า Create Post|
|3       |Delete Post Success   |ลบโพสต์สำเร็จ |PIN CODE |ลบโพสต์สำเร็จ และนำผู้ใช้กลับไปที่หน้า Home Page |โชว์หน้า Home Page หลังจากลบโพสต์สำเร็จ |
|4       |Delete Post Fail      |ลบโพสต์ไม่สำเร็จ |ไม่มี PIN CODE | ลบโพสต์สำเร็จ เนื่องจากไม่มี PIN CODE |Fail |
|5       |ไม่มี PIN CODE          |ผู้ใช้จำ PIN CODE ไม่ได้ หรือไม่ได้บันทึกรูปไว้ |ไม่มี PIN CODE |ผู้ใช้ไม่สามารถแก้ไขโพสต์ หรือ ลบโพสต์ได้ เนื่องจากไม่มี PIN CODE ของโพสต์นี้ |ไม่สามารถแก้ไข หรือ ลบโพสต์ได้ |
|6       |มี PIN CODE            |ผู้ใช้จำ PIN CODE ได้ |PIN CODE |ผู้ใช้กรอก PIN CODE ที่หน้า Modal และสามารถเข้าแก้ไขโพสต์ หรือ ลบโพสต์ได้ |นำผู้ใช้กลับมาที่หน้า Home page หลังจากแก้ไขโพสต์ หรือ ลบโพสต์สำเร็จ|

* (-) = ไม่ได้กรอกข้อมูล



## API
### Delete post 
End point: ``/Delete`` <br/>
Request : 
```json
{
  "PIN": 654321,
}
```
Response : 
```json
{
  "Status": 200,
}
```