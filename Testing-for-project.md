# How to run ??
[Click here!!!!!!!!!!!!!!!!](https://github.com/SilverSky9/DevToolNo1/tree/dev)
***

# Frontend
* ในการทดสอบหน้าบ้านเครื่องมือที่เลือกใช้คือ Cypress
* มีการแบ่งการทดสอบออกเป็น 3 ระดับ คือ 1. Unit test 2. Component test 3. End-to-end test


## Unit test


### 1. การทดสอบ function การเลือกประเภทสินค้า 1 ชนิด
```
describe('Select com tag', () =>{
    before(() => {
        cy.visit("http://localhost:8080").wait(1000)
    })
    it('should com and click next btn', () =>{
        cy.get('button').contains('com').click().wait(1000)
        cy.get('#next-button').click().wait(1000)
        cy.get('#productName').contains("Computer 2").wait(1000)
    })
})
```
> เป็นการทดสอบการกดปุ่มชนิดสินค้า 1 ชนิดที่ชื่อว่า `com` 





### 2. การทดสอบ function การเลือกประเภทสินค้า 1 ชนิดและยกเลิกการเลือกประเภทสินค้านั้นๆ
```
describe('Select com tag and undo click tag', ()=>{
    before(() => {
        cy.visit("http://localhost:8080").wait(1000)
    })
    it('should undo tag', () =>{
        cy.get('button').contains('com').click().wait(1000)
        cy.get('button').contains('com').click().wait(1000)
    })
})
```
> เป็นการทดสอบการเลือกประเภทสินค้าที่ชื่อว่า `com` และทำการยกเลิกการเลือกประเภทสินค้าชื่อว่า `com`


### 3. การทดสอบ function การเลือกประเภทสินค้าทุกชนิด
```
describe('Select all tag', () =>{
    before(() => {
        cy.visit("http://localhost:8080").wait(1000)
    })
    it('should display all tag display', () =>{
        cy.get('button').click({ multiple: true }).wait(1000)
        cy.get('#next-button').click().wait(1000)
    })
})
``` 
> เป็นการทดสอบการเลือกประเภทสินค้าทุกชนิดที่ระบบมี


### 4. การทดสอบ function การเลือกประเภทสินค้าหลายประเภทและมีการยกเลิกการเลือกประเภทสินค้าบางส่วน
```
describe('Select com tag and undo click tag and select food tag', ()=>{
    before(() => {
        cy.visit("http://localhost:8080").wait(1000)
    })
    it('should undo com tag and select food tag', () =>{
        cy.get('button').contains('com').click().wait(1000)
        cy.get('button').contains('it').click().wait(1000)
        cy.get('button').contains('food').click().wait(1000)
        cy.get('button').contains('com').click().wait(1000)
        cy.get('#next-button').click().wait(1000)
    })
})
```
> การทดสอบการเลือกประเภทสินค้าชื่อ `com` `it` `food` และมีการยกเลิกการเลือกประเภทสินค้า ชื่อ `com`

## Component test
### 1. ทดสอบการค้นหาโพสต์ด้วยชื่อของสินค้า
```
describe('Search by title', () =>{
    before(() =>{
        cy.visit("http://localhost:8080/Home")
    })
    it('search "com"', () =>{
        cy.get('input').type('com').wait(1000)
        cy.get('#search').click().wait(1000)
    })
})
```
> * เป็นการทดสอบการค้นหาโพสต์ด้วยชื่อของสินค้าที่ชื่อ `com` จากนั้นจะมีการกดปุ่ม `Search` 
> * หลังจากการกดปุ่ม `Search` แล้วการแสดงผลของโพสต์จะเปลี่ยนไป โดยจะปรากฏขึ้นเฉพาะโพสต์ที่มีชื่อสินค้าตรงกับที่ได้ค้นหา


### 2. ทดสอบการค้นหาโพสต์ด้วย blank space
```
describe('Search by blank space', () =>{
    before(() =>{
        cy.visit("http://localhost:8080/Home")
    })
    it('search ""', () =>{
        cy.get('#search').click().wait(1000)
    })
})

```
> * เป็นการทดสอบการค้นหาโพสต์ด้วยชื่อของสินค้าด้วย blank space จากนั้นจะมีการกดปุ่ม `Search` 
> * หลังจากการกดปุ่ม `Search` แล้วการแสดงผลของโพสต์จะเปลี่ยนไป โดยจะปรากฏขึ้นมาทุกโพสต์ที่อยู่ในระบบ


### 3. ทดสอบการค้นหาโพสต์ด้วย white space
```
describe('Search by white space', () =>{
    before(() =>{
        cy.visit("http://localhost:8080/Home")
    })
    it('search " "', () =>{
        cy.get('#search').click().wait(1000)
    })
})

```
> * เป็นการทดสอบการค้นหาโพสต์ด้วยชื่อของสินค้าด้วย white space จากนั้นจะมีการกดปุ่ม `Search` 
> * หลังจากการกดปุ่ม `Search` แล้วการแสดงผลของโพสต์จะเปลี่ยนไป โดยจะปรากฏขึ้นมาทุกโพสต์ที่อยู่ในระบบ

### 4. ทดสอบการกรองโพสต์ด้วยประเภทของสินค้าครั้งละ 1 ชนิด
```
describe('Select tag in home page', () =>{
    before(() =>{
        cy.visit("http://localhost:8080/Home")
    })
    it('Select all tag in home page', () =>{
        cy.get('.tag').eq(0).click().wait(1000)
        cy.get('.tag').eq(1).click().wait(1000)
        cy.get('.tag').eq(2).click().wait(1000)
    })
})
```
> * เป็นทดสอบการกรองโพสต์ด้วยประเภทของสินค้าครั้งละ 1 ชนิด
> * หลังจากการกดปุ่มประเภทของสินค้าในแต่ละครั้งการแสดงผลของโพสต์จะเปลี่ยนไป โดยโพสต์ที่ปรากฏขึ้นจะถูกกรองตามประเภทสินค้าที่ได้เลือกกรอง



## End-to-end test
```
describe('Select com tag', () =>{
    before(() => {
        cy.visit("http://localhost:8080").wait(1000)
    })
    it('should com and click next btn', () =>{
        cy.get('button').contains('com').click().wait(1000)   
        cy.get('button').contains('food').click().wait(1000)
        cy.get('button').contains('it').click().wait(1000)
        cy.get('button').contains('com').click().wait(1000)
        cy.get('button').contains('food').click().wait(1000)
        cy.get('#next-button').click().wait(1000)
        cy.get('#productName').contains("Moblie phone 2 hand").wait(1000)
        cy.contains('com').click().wait(1000)
        cy.contains('it').click().wait(1000)
        cy.contains('food').click().wait(1000)
        cy.get('input').type('thai').wait(1000)
        cy.get('#search').click().wait(1000)
    })
})
```
> *  เริ่มจากหน้าแรก มีการทดลองกดปุ่มประเภทรายการสินค้าต่างๆ เพื่อทดสอบ function ภายในปุ่มมีรายละเอียดการทำงานคือ ต้องกดเลือกประเภทสินค้าอย่างน้อย 1 รายการและสามารถเลือกประเภทสินค้าหลายรายการได้ และหากต้องการยกเลิกการเลือกประเภทสินค้านั้น ๆ สามารถกดปุ่มเดิมซ้ำเพื่อเป็นการยกเลิกได้ 
> * เมื่อเลือกรายการสินค้าสำเร็จจะกดปุ่ม `Next` เพื่อไปยังหน้าถัดไป
> * หน้าถัดไปคือ หน้าหลักการใช้งานจะมีโพสต์ปรากฏขึ้น ซึ่งโพสต์ที่ปรากฏขึ้นจะเป็นโพสต์ที่อยู่ในประเภทสินค้าที่เลือกไว้ในหน้าแรก โดยมีการทดสอบให้กดโพสต์นั้นได้
> * ในหน้าหลักการใช้งานยังสามารถเลือกการกรองอีกครั้งจากประเภทสินค้าที่ปรากฏทางแถบขวามือ และยังสามารถค้นหาชื่อสินค้าที่ต้องการจากช่อง `search`


***

# Backend
## Unit test
## Component test
## End-to-end test