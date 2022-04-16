## สิ่งที่เพิ่มขึ้นมานอกเหนือ Task 9
* [เพิ่ม Demo Video และ Reviews](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Demo-&-Reviews)
* [เพิ่ม Project structure](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Project-Structure)
* [เพิ่ม Testing strategies and Tools](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Testing-strategies-and-Tools)
* [เพิ่ม Versioning Services](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-8)

## New feature
* [Flow&Structure การเพิ่มรีวิวของสถานที่](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Flow-2)
* Test ที่เพิ่มจาก Feature ใหม่ : Component Test

### ระบบก่อนเพิ่ม Feature
	ในส่วนของระบบเดิมนั้นจะมีแค่แสดงรายละเอียดของสถานที่ที่ค้นหาเท่านั้น

### ระบบหลังเพิ่ม Feature
	หลังจากที่เพิ่ม feature ทำให้ระบบสามารถเพิ่ม comment ให้สถานที่นั้นๆได้ โดยจะเก็บข้อมูล comment เข้าสู่ฐานข้อมูล ฐานข้อมูลที่ใช้ก็คือ mongoDB 

## เทียบ Code ก่อนและหลังเพิ่ม Feature
### ของเดิม Wk6
** หมายเหตุ Stat จาก week 7 เพื่อนย้ายโฟลเดอร์ผิดทำให้ Line change กระโดด จึง git revert ข้อมูลกลับมายัง wk6 และใช้ในการทำมาจนถึงปัจจุบัน ** 

|No.|Name|Line Change (%)|No. of Commit (%)|
|----|----|----|----|
|1|kns44|9%|5%|
|2|IJerickoZ|28%| 23%|
|3|it62070180|5%| 11%|
|4|Supakorndev|13%| 8%|
|5|BurnRadish|37%| 45%|
|6|OverEarth12|8%| 8%|

### ของใหม่ Wk9
|No.|Name|Line Change (%)|No. of Commit (%)|
|----|----|----|----|
|1|kns44|15%|15%|
|2|IJerickoZ|21%| 27%|
|3|it62070180|10%| 10%|
|4|Supakorndev|16%| 6%|
|5|BurnRadish|27%| 34%|
|6|OverEarth12|11%| 8%|

## OWASP 
&emsp; OWASP Docker Top 10 เป็นแนวทางในการวางแผนและสร้าง container ด้วย Docker อย่างปลอดภัย การควบคุมความปลอดภัยจะมีตั้งแต่การควบคุมความปลอดภัยพื้นฐาน
<br/>ไปจนถึงการควบคุมขั้นสูง ขึ้นอยู่กับข้อกำหนดด้านความปลอดภัยของผู้ใช้

* ### D1 Secure User Mapping<br/>
คือ application ใน container ไม่ควร run ด้วย root
* ### D2 Patch Management Strategy<br/>
ไม่ว่าจะเป็นเครื่อง host, base image และเครื่องมือในการจัดการ container อะไรมักจะมี security bug เสมอ ดังนั้นจำเป็นต้องมีการจัดการเรื่อง<br/>
ของการทำ patching แบบปกติและฉุกเฉินไว้ด้วย
* ### D3 Network Separation and Firewalling<br/>
คือ การออกแบบ network ของระบบสำคัญมาก ๆ ทั้ง network ของเครื่องมือในการจัดการ ทั้ง network ของ container ต่าง ๆ <br/>
ว่า container ใดจะเข้าถึงได้จากภายในเท่านั้นหรือภายนอกเท่านั้น
* ### D4 Secure Defaults and Hardening<br/>
คือ การทำให้แน่ใจว่ามีเพียงสิ่งที่เราต้องการใช้งานเท่านั้นที่ถูกติดตั้งและทำงานอยู่ ไม่ว่าจะเป็นที่ host, container และเครื่องมือในการจัดการ
```
ทางกลุ่มเราได้ทำติดตั้งส่วนเสริมเท่าที่ใช้เท่านั้น และไม่ได้ติดตั้งอะไรเกินความจำเป็น
```
<img width="239" alt="image" src="https://user-images.githubusercontent.com/41195318/163679103-9ab956ea-0463-430e-bbc8-b793758032b9.png"><br/>
* ### D5 Maintain Security Contexts<br/>
คือ การแยกการทำงานของแต่ละส่วนงานให้อยู่ต่างเครื่องกัน เช่น frontend กับ backend เป็นต้น เพื่อให้สามารถจัดการความปลอดภัยแยกกัน <br/>
ซึ่งช่วยลดความผิดพลาดได้ดีขึ้น

## สรุปเรื่องของ 12-factor
## ข้อมูลของ stat จาก wiki และ code