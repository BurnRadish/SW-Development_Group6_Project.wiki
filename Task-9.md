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
* ### D5 Maintain Security Contexts
คือ การแยกการทำงานของแต่ละส่วนงานให้อยู่ต่างเครื่องกัน เช่น frontend กับ backend เป็นต้น เพื่อให้สามารถจัดการความปลอดภัยแยกกัน <br/>
ซึ่งช่วยลดความผิดพลาดได้ดีขึ้น
```
ทางกลุ่มเราได้ทำการแยกส่วนในการพัฒนาระหว่าง Frontend และ Backend รวมถึงการ Build Docker Image ก็มีการแยกส่วนออกจากกันด้วย
```
<img width="225" alt="image" src="https://user-images.githubusercontent.com/41195318/163679228-7eba799a-c804-4ce8-9b67-850d96275f85.png"><br/>
* ### D6 Protect Secrets<br/>
คือ การจัดการพวก secret ต่าง ๆ ให้ดีทั้ง password, token และ private key เป็นต้น
```
ทางกลุ่มเราได้มีการใช้ environment variables เข้ามาช่วยในการจัดการข้อมูลรหัสผ่าน และ token ต่างๆของตัวระบบ
```
<img width="241" alt="image" src="https://user-images.githubusercontent.com/41195318/163679319-16740436-c022-4d86-99fb-e465fea887b6.png"><br/>
* ### D7 Resource Protection<br/>
คือ การจัดการใช้งาน resource ของแต่ละ container ให้อยู่ในขอบเขตที่กำหนดเสมอ (limit resources) ทั้ง CPU, Memeory, Disk <br/>
และ Network เพื่อไม่ให้ไปกระทบต่อการทำงานของ container อื่น ๆ
* ### D8 Container Image Integrity and Origin<br/>
คือ การจัดการ Image ที่ปลอดภัย ว่าจะไม่ถูกเปลี่ยนแปลงตั้งแต่ต้นจนถึงการ deploy
* ### D9 Follow Immutable Paradigm<br/>
คือ container ส่วนใหญ่ไม่ต้องการเขียนข้อมูลหรือ mount ไปยัง file system ดังนั้นกำหนดให้ container ทำงานแบบ read-only <br/>
ช่วยทำให้มีความปลอดภัยมากขึ้น
* ### D10 Logging<br/>
คือ ทุก ๆ container, host และเครื่องมือในการ deploy ไม่ว่าจะเกิดเหตุการณ์ใด ๆ ก็ตามจะต้องถูกบันทึกไว้เสมอ เพื่อให้สามารถพิสูจน์การทำงานและตัวตนได้ 
<br/>โดย log ไม่ได้เขียนไว้ใน container แนะนำให้เก็บแบบ remote หรือพวก centralize log ไป


## สรุปเรื่องของ 12-factor
### 1.Codebase
Codebase คือ Version Control ที่ถูกแยกออกมาเป็น repository เดียวเพื่อปรับใช้ใน 1 แอปพลิเคชั่น โดยจะมีการสําเนา เพื่อปรับใช้ใน Instance ของ แอปพลิเคชั่นนั้นๆ ซึ่งพวกเรากลุ่ม 6 ได้มีการนำ Github มาใช้เพื่อเป็น Version Control สำหรับกลุ่ม
### 2.Dependencies
Dependencies คือ ทรัพยากรที่สําคัญต่อการพัฒนาโปรเจคต่างๆ ซึ่งจะมีลักษณะแบบที่เป็น require และ recommended โดยจะช่วยให้โปรเจคนั้นสามารถพัฒนาได้ง่ายเพราะมีทรัพยากรตามที่โปรเจคนั้นต้องการ
### 3.Config
Config คือการ คือการปรับสภาพแวดล้อมของตัวแอปพลิเคชั่น และ Library ต่างๆที่มายุ่งเกี่ยวกัน ให้เข้ากันหมายความว่าสามารถทํางานร่วมกันได้อย่างมีประสิทธิภาพ

## ข้อมูลของ stat จาก wiki และ code