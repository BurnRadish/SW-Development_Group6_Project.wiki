#### UI  Flow :
![](https://i.imgur.com/1AqIxzT.png)

#### Acceptance test :
|  Case No | Case Name  |  Case Description |  Input | Expected result  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|   1 | เขียนรีวิวโดยข้อมูลครบถ้วน  | ให้ผู้ใช้กรอกรีวิวของตัวเองต่อ ที่พัก สถานที่ท่องเที่ยว หรือร้านอาหาร โดยกรอกข้อมูลอย่างครบถ้วน  | Rating(Integer): 5,<br/> Detail(String): ร้านนี้อร่อย,<br/>Reviewer(String): นายปิง | รีวิวถูกโพสต์ลง Database  |
|   2 |  เขียนรีวิวโดยข้อมูลไม่ครบถ้วน  | ให้ผู้ใช้กรอกรีวิวของตัวเองต่อ ที่พัก สถานที่ท่องเที่ยว หรือร้านอาหาร  โดยกรอกข้อมูลอย่างไม่ครบถ้วน  | Rating(Integer): 1,<br/>Detail(String):null,<br/>Reviewer(String): null |  ขึ้น Alert ให้กรอกข้อมูลให้ครบถ้วน |

### Technical 
#### Frontend<br/>
![](https://i.imgur.com/jnhB1Od.png)

* การออกแบบ UI <br/>
* เขียนโค้ดด้วย Vue.js ซึ่งประกอบไปด้วย WriteReview.js, EditReview.js<br/>
* Test ว่าสามารถเรียกข้อมูลผ่าน REST API มาแสดงได้อย่างถูกต้องหรือไม่<br/>
* Deploy ระบบ<br/>

#### Backend<br/>
![](https://i.imgur.com/7Gjujsa.png)
* ออกแบบ api
* สร้าง router
* เขียน REST api สำหรับดึงข้อมูลจาก Database<br/>
* Test ระบบผ่าน Postman ว่าสามารถดึงข้อมูลมาได้อย่างถูกต้องหรือไม่<br/>
* Deploy ระบบ<br/>

#### Database:
* ดึง Comment ที่ต้องการมาแสดง<br/>
* เก็บข้อมูล Comment ที่สร้างมาใหม่ลง Database<br/>
