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

# Acceptance Tests
### ตัวอย่าง Acceptance Tests Flow 4 : ผู้ขายเข้ามาดูโพสต์ของตัวเองว่ามีใครสนใจซื้อบ้าง <br/>
ดูรายละเอียดเต็ม ๆ ได้ที่ Google Sheet : [Flow 4 : ผู้ขายเข้ามาดูโพสต์ของตัวเองว่ามีใครสนใจซื้อบ้าง](https://docs.google.com/spreadsheets/d/18ljhKHo7jnDMbrk7Idj1_IaUVhtqaUVJ9BPbEU_slpo/edit#gid=316030227)
|Case No.|      Case Name       | Case Description |    Input   |               Expected Result               |              Test Result             |
|:------:|:--------------------:|:----------------:|:----------:|:-------------------------------------------:|:------------------------------------:|
|1       |
|2       |
|3       |
|4       |
|5       |
|6       |
|7       |
# API