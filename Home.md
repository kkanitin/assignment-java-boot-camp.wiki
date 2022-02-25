## Entity

***
*  USER_INFO - เก็บข้อมูลuser
*  USER_CARD - เก็บข้อมูลบัตรเครดิตของuser 1 คนมีได้หลายใบ
* PRODUCT - เก็บข้อมูลสินค้า
* ADDRESS - เก็บข้อมูลที่อยู่ของuser 1 คนมีได้หลายที่อยู่
* BASKET - เก็บข้อมูลตระกร้าสินค้าของuser 1 recordต่อproduct
* TRANSACTION - เก็บข้อมูลtransaction มีการเก็บสถานะต่างๆเช่น PENDING,CONFIRM และ SUCCESS เป็นต้น

***


## Feature

***
### 1. Search product by name
[GET]/v1/product/listByName <br>
รับชื่อสินค้า(name) ทางquery param
### 2. Choose a product
[GET]/v1/product/{id}
### 3. Show product detail
[GET]/v1/product/{id}
### 4. Add product to basket
[POST]/v1/basket <br>
โดยถ้ามีสินค้า(product) ในตระกร้าอยู่แล้ว จะไม่create แต่จะไปupdate เพิ่ม จำนวน(quantity)ให้แทน
### 5. Show data in basket
[GET]/v1/basket/listByUserId/{userId}
### 6. Checkout
[PUT]/v1/basket/checkout/{userId} <br>
ในbody รับlist id ของ product <br>
หลังจากนั้นจะเช็คในตระกร้า(basket) ว่ามีproduct ตามidที่ส่งมาจริงไหม (จะcheckoutเฉพาะproduct ที่addใส่ตระกร้า(basket)จริง ที่เหลือไม่สนใจ) <br>
จากนั้นจะสร้างtransaction โดยมีสถานะเป็น PENDING และเก็บบัตรเครดิต(userCard)และที่อยู่(address)ที่prioสูงสุด(ค่าน้อยที่สุด) <br>
และเก็บgroupNumber(ทุกrecordของtransactionที่เกิดจากการcheckoutนี้ จะมีgroupNumberเดียวกัน) เพื่อใช้trackกลับมาหาการcheckout เพื่อทำให้summaryได้<br>
return เป็นของในตระกร้าที่เหลืออยู่ (ไม่จำเป็นต้องcheckout สินค้าทุกชิ้นในตระกร้า)
### 7. Shipping
[PATCH]/v1/transaction/shipping/{id} <br>
เปลี่ยนสถานะtransaction เป็น SHIPPING
### 8. Payment
[GET]/v1/userCard/listByUserId/{userId} <br>
โดยเรียงตามpriorityที่สูงที่สุด(ค่าน้อยที่สุด) recordแรกเป็นบัตรdefault
### 9. Confirm to order
[PATCH]/v1/transaction/confirmList <br>
รับ list id ของtransaction เพื่อupdateสถานะเป็น CONFIRM <br>
จากนั้นจะไปหักจำนวนสินค้าออก ตามจำนวนสินค้าที่confirm
### 10. Summary
[GET]/v1/transaction/listByGroupNumber/{groupNumber}

***


## ETC

***
Swagger สามารถเรียกได้ที่ /swagger-ui.html <br>
สร้างinit data ใช้ command : mvn spring-boot:run -D"spring-boot.run.arguments=--spring.profiles.active"=init 


