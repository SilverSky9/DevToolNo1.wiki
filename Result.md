# Test result
* Unit test

| No             | Test case|      Result |
|:--------------:|:--------|:-----------:|
| 1              |  การทดสอบ function การเลือกประเภทสินค้า 1 ชนิด|        PASS |
| 2              | การทดสอบ function การเลือกประเภทสินค้า 1 ชนิดและยกเลิกการเลือกประเภทสินค้านั้นๆ |    PASS        |
| 3              |  การทดสอบ function การเลือกประเภทสินค้าทุกชนิด|         PASS   |
| 4              | การทดสอบ function การเลือกประเภทสินค้าหลายประเภทและมีการยกเลิกการเลือกประเภทสินค้าบางส่วน |    PASS        |
| 5              | การทดสอบการสร้าง Hash pin ของ pin generator ใน pin-services.go |    PASS        |
| 6              | การทดสอบการเปรียบเทียบค่า Hash pin ของ compareHashedPin ใน pin-services.go |    PASS        |
* Component test

| No             | Test case|      Result |
|:--------------:|:--------|:-----------:|
| 1              |ทดสอบการค้นหาโพสต์ด้วยชื่อของสินค้า|        PASS |
| 2              |ทดสอบการค้นหาโพสต์ด้วย blank space|    PASS        |
| 3              |ทดสอบการค้นหาโพสต์ด้วย white space|         PASS   |
| 4              |ทดสอบการกรองโพสต์ด้วยประเภทของสินค้าครั้งละ 1 ชนิด|    PASS        |
* End-to-end test

| No             | Test case|      Result |
|:--------------:|:--------|:-----------:|
| 1              |ทดสอบการทำงานทั้งระบบ |        PASS |
# Code/test coverage
![unknown](https://user-images.githubusercontent.com/54405491/156898645-186cde9e-3e58-4fca-9548-fa29fc9877b3.png)
* ได้ค่า test coverage คือ 7.1 % ในการเขียน Unit test ของ Backend
