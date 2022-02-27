# How to run ??
[Click here!!!!!!!!!!!!!!!!](https://github.com/SilverSky9/DevToolNo1/tree/dev)
***

# Frontend
## Unit test
## Component test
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