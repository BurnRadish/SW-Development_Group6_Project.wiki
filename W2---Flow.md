# Flow: หาสถานที่เที่ยว
#### User flow
![](https://i.imgur.com/lKmTeei.png)
#### UI flow
![](https://i.imgur.com/poSxoog.png)

## Acceptance test
| Case No.| Case Name| Case Description| Input | Expected result |
|---------|--------|-----------|-----------|-------------|
| 1| ค้นหาสถานที่เที่ยว success  | ใส่คำค้นหาสถานที่เที่ยวและกำหนดเงื่อนไขเช่น จังหวัด  | คำค้นหา (String) | แสดงรายชื่อสถานที่ที่ตรงกับหรือใกล้เคียงกับคำค้นหาและเงื่อนไขที่ได้รับมา |
| 2 | ค้นหาสถานที่เที่ยว fail |  ใส่คำค้นหาสถานที่เที่ยวแต่ไม่พบในระบบหรือใส่ชื่อผิดทำให้หาไม่เจอ | คำค้นหา (String) | แสดงข้อความ “ไม่พบสถานที่เที่ยวที่กำลังคนหา กรุณาลองใหม่อีกครั้ง” |
## Technical :
#### Frontend
![](https://i.imgur.com/BOVVXrz.png)
* ออกแบบ UI ด้วย vue.js
* เขียนโค้ดด้วย Vue.js
* Test API โดยการส่ง Request และตรวจสอบผลลัพธ์ 
     * Tour API -> API สำหรับดึงข้อมูลสถานที่
     * Map -> API สำหรับแสดงผลลัพธ์แผนที่
* ทดสอบการทำงาน
* Deploy ระบบ
#### Backend 
![](https://i.imgur.com/1coSZCZ.png) 
* สร้าง vue router เพื่อทำการเชื่อมต่อ path ไปแต่ละหน้า
* ทำการสร้าง CRUD
* ทำการ Test API ด้วย POSTMAN
* Deploy ระบบ
#### Database :
* ดึง Comment ของแต่ละสถานที่มาแสดง

<br/>

# Flow : หาสถานที่พัก
#### User flow :
![](https://i.imgur.com/A5b8mFa.png)
#### UI flow :
![](https://i.imgur.com/b9SmpE6.png)
## Acceptance test :
| Case No. | Case Name | Case Description | Input | Expected result |
|--------------|------------------|------------------------|--------|-----------------------|
| 1 | Search hotel success | ใส่คำค้นหาสถานที่พัก | คำค้นหา (String) | แสดงรายชื่อสถานที่พักที่ตรงกับ/หรือใกล้เคียงกับคำค้นหา |
| 2 | Search hotel fail | กรณีใส่คำค้นหาที่พัก แต่ไม่มีในระบบหรือใส่ชื่อผิด | คำค้นหา (String) | แสดง dialog message ว่า “ไม่พบโรงแรมที่ค้นหากรุณาค้นใหม่อีกครั้ง” |
## Technical :
#### Frontend
![](https://i.imgur.com/4JUnIiQ.png)
* ออกแบบ UI ด้วย vue.js
* เขียนโค้ดด้วย Vue.js
* Test API โดยการส่ง Request และตรวจสอบผลลัพธ์ 
     * Tour API -> API สำหรับดึงข้อมูลสถานที่
     * Map -> API สำหรับแสดงผลลัพธ์แผนที่
* ทดสอบการทำงาน
* Deploy ระบบ
#### Backend
![](https://i.imgur.com/cjZx7b1.png)
* สร้าง vue router เพื่อทำการเชื่อมต่อ path ไปแต่ละหน้า
* ทำการสร้าง CRUD
* ทำการ Test API ด้วย POSTMAN
* Deploy ระบบ
#### Database :
* ดึง Comment ของแต่ละสถานที่มาแสดง

<br/>