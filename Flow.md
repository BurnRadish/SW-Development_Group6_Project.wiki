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
#### Backend 
![](https://i.imgur.com/1coSZCZ.png) <br/>
* ออกแบบ UI ด้วย vue.js
* เขียนโค้ดด้วย Vue.js
* Test API โดยการส่ง Request และตรวจสอบผลลัพธ์ 
     * Tour API -> API สำหรับดึงข้อมูลสถานที่
     * Map -> API สำหรับแสดงผลลัพธ์แผนที่
* ทดสอบการทำงาน
* Deploy ระบบ
