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

# Flow : หาร้านอาหาร
#### User flow
1. เลือกประเภทสถานที่เป็นร้านอาหาร
2. ใส่ชื่อร้านอาหารที่ต้องการจะค้นหา
3. เลือกร้านอาหาร
4. แสดงข้อมูลร้านอาหาร

![Imgur](https://i.imgur.com/1pqsiOD.jpg)


#### UI flow
![Imgur](https://i.imgur.com/Qao6V1c.jpg)

## Acceptance test
| Case No. | Case Name | Case Description | Input | Expected result |
|--------------|------------------|------------------------|--------|-----------------------|
| 1 | Search restaurant success | ใส่ชื่อค้นหาร้านอาหารที่ต้องการ | คำค้นหา (String) | แสดงรายชื่อร้านอาหารที่ตรงกับ input หรือใกล้เคียง |
| 2 | Search restaurant fail | กรณีใส่คำค้นหาที่พัก แต่ไม่มีในระบบหรือใส่ชื่อผิด | คำค้นหา (String) | แสดง dialog message ว่า “ไม่พบร้านอาหารที่ค้นหากรุณาค้นใหม่อีกครั้ง” |

## Technical


##### Frontend
+ การออกแบบ UI โดยใช้ Vue.js
+ Coding Vue
+ ออกแบบโครงสร้างและหน้าต่างๆ ประกอบไปด้วย Main.js, ResArea.js, Restaurant.js, ResDetail.js
+ Test API ทดสอบ API โดยการส่ง Request และตรวจสอบผลลัพธ์ ประกอบไปด้วย
  + Tour API -> API สำหรับดึงข้อมูลสถานที่
  + Map -> API สำหรับแสดงผลลัพธ์แผนที่

![Imgur](https://i.imgur.com/zBiubnh.jpg)

##### Backend
* สร้าง Vue Router เพื่อทำการสร้าง Path ไปแต่ละหน้า
* สร้าง CRUD เพื่อใช้กับระบบ Review
* Test ระบบ API ด้วย postman
* Deploy ระบบ

![Imgur](https://i.imgur.com/3x2Pbc3.jpg)

#### Database
* ดึงข้อมูล Comment โดยส่งข้อมูล Comment ที่ ID ตรงกัน

<br/>

## Flow : รีวิวสถานที่

#### User flow :
![](https://i.imgur.com/f800Zhe.png)

#### UI  Flow :
![](https://i.imgur.com/1AqIxzT.png)

#### Acceptance test :
|  Case No | Case Name  |  Case Description |  Input | Expected result  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|   1 | เขียนรีวิวโดยข้อมูลครบถ้วน  | ให้ผู้ใช้กรอกรีวิวของตัวเองต่อ ที่พัก สถานที่ท่องเที่ยว หรือร้านอาหาร โดยกรอกข้อมูลอย่างครบถ้วน  | Rating(Integer): 5,<br/> Detail(String): ร้านนี้อร่อย,<br/>Reviewer(String): นายปิง | รีวิวถูกโพสต์ลง Database  |
|   2 |  เขียนรีวิวโดยข้อมูลไม่ครบถ้วน  | ให้ผู้ใช้กรอกรีวิวของตัวเองต่อ ที่พัก สถานที่ท่องเที่ยว หรือร้านอาหาร  โดยกรอกข้อมูลอย่างไม่ครบถ้วน  | Rating(Integer): 1,<br/>Detail(String):null,<br/>Reviewer(String): null |  ขึ้น Alert ให้กรอกข้อมูลให้ครบถ้วน |

### Technical 
#### Frontend<br/>
![](https://i.imgur.com/l0OV30z.png)

* การออกแบบ UI ด้วย Vue.js<br/>
* เขียนโค้ดด้วย Vue.js ซึ่งประกอบไปด้วย WriteReview.js, EditReview.js<br/>
* Test ว่าสามารถเรียกข้อมูลผ่าน REST API มาแสดงได้อย่างถูกต้องหรือไม่<br/>
* Deploy ระบบ<br/>

#### Backend<br/>
![](https://i.imgur.com/0sDqR0g.png)

* เขียน REST api สำหรับดึงข้อมูลจาก Database<br/>
* Test ระบบผ่าน Postman ว่าสามารถดึงข้อมูลมาได้อย่างถูกต้องหรือไม่<br/>
* Deploy ระบบ<br/>

#### Database:
* ดึง Comment ที่ต้องการมาแสดง<br/>
* เก็บข้อมูล Comment ที่สร้างมาใหม่ลง Database<br/>
