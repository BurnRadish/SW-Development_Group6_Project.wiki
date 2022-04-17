## สิ่งที่เพิ่มขึ้นมานอกเหนือ Task 9
* [เพิ่ม Demo Video และ Reviews](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Demo-&-Reviews)
* [เพิ่ม Project structure](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Project-Structure)
* [เพิ่ม Testing strategies and Tools](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Testing-strategies-and-Tools)
* [เพิ่ม Versioning Services](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-8)

## Update pipeline

#### Deploy ไปยังเครื่อง server ที่กำหนด
* Frontend - http://159.65.12.177:7777/
* Backend - http://159.223.45.216:2077/
## New feature
* [Flow&Structure การเพิ่มรีวิวของสถานที่](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Flow-2)

### ระบบก่อนเพิ่ม Feature
	ในส่วนของระบบเดิมนั้นจะมีแค่แสดงรายละเอียดของสถานที่ที่ค้นหาเท่านั้น

### ระบบหลังเพิ่ม Feature
	หลังจากที่เพิ่ม feature ทำให้ระบบสามารถเพิ่ม comment ให้สถานที่นั้นๆได้ โดยจะเก็บข้อมูล comment เข้าสู่ฐานข้อมูล ฐานข้อมูลที่ใช้ก็คือ mongoDB 
![image](https://user-images.githubusercontent.com/41195318/163719442-a809d3f5-e76e-4585-b9d6-980ecd3770b4.png)


### เทียบ Code ก่อนและหลังเพิ่ม Feature
ของเดิม Wk6<br/>
**\* หมายเหตุ Stat จาก week 7 เพื่อนย้ายโฟลเดอร์ผิดทำให้ Line change กระโดด จึง git revert ข้อมูลกลับมายัง wk6 และใช้ในการทำมาจนถึงปัจจุบัน** 

|No.|Name|Line Change (%)|No. of Commit (%)|
|----|----|----|----|
|1|kns44|9%|5%|
|2|IJerickoZ|28%| 23%|
|3|it62070180|5%| 11%|
|4|Supakorndev|13%| 8%|
|5|BurnRadish|37%| 45%|
|6|OverEarth12|8%| 8%|

ของใหม่ Wk9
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
ไปจนถึงการควบคุมขั้นสูง ขึ้นอยู่กับข้อกำหนดด้านความปลอดภัยของผู้ใช้

* ### D1 Secure User Mapping<br/>
คือ application ใน container ไม่ควร run ด้วย root
* ### D2 Patch Management Strategy<br/>
ไม่ว่าจะเป็นเครื่อง host, base image และเครื่องมือในการจัดการ container อะไรมักจะมี security bug เสมอ ดังนั้นจำเป็นต้องมีการจัดการเรื่อง
ของการทำ patching แบบปกติและฉุกเฉินไว้ด้วย
* ### D3 Network Separation and Firewalling<br/>
คือ การออกแบบ network ของระบบสำคัญมาก ๆ ทั้ง network ของเครื่องมือในการจัดการ ทั้ง network ของ container ต่าง ๆ
ว่า container ใดจะเข้าถึงได้จากภายในเท่านั้นหรือภายนอกเท่านั้น
* ### D4 Secure Defaults and Hardening<br/>
คือ การทำให้แน่ใจว่ามีเพียงสิ่งที่เราต้องการใช้งานเท่านั้นที่ถูกติดตั้งและทำงานอยู่ ไม่ว่าจะเป็นที่ host, container และเครื่องมือในการจัดการ
```
ทางกลุ่มเราได้ทำติดตั้งส่วนเสริมเท่าที่ใช้เท่านั้น และไม่ได้ติดตั้งอะไรเกินความจำเป็น
```
<img width="239" alt="image" src="https://user-images.githubusercontent.com/41195318/163679103-9ab956ea-0463-430e-bbc8-b793758032b9.png"><br/>
* ### D5 Maintain Security Contexts
คือ การแยกการทำงานของแต่ละส่วนงานให้อยู่ต่างเครื่องกัน เช่น frontend กับ backend เป็นต้น เพื่อให้สามารถจัดการความปลอดภัยแยกกันซึ่งช่วยลดความผิดพลาดได้ดีขึ้น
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
คือ การจัดการใช้งาน resource ของแต่ละ container ให้อยู่ในขอบเขตที่กำหนดเสมอ (limit resources) ทั้ง CPU, Memeory, Disk
และ Network เพื่อไม่ให้ไปกระทบต่อการทำงานของ container อื่น ๆ
* ### D8 Container Image Integrity and Origin<br/>
คือ การจัดการ Image ที่ปลอดภัย ว่าจะไม่ถูกเปลี่ยนแปลงตั้งแต่ต้นจนถึงการ deploy
* ### D9 Follow Immutable Paradigm<br/>
คือ container ส่วนใหญ่ไม่ต้องการเขียนข้อมูลหรือ mount ไปยัง file system ดังนั้นกำหนดให้ container ทำงานแบบ read-only 
ช่วยทำให้มีความปลอดภัยมากขึ้น
* ### D10 Logging<br/>
คือ ทุก ๆ container, host และเครื่องมือในการ deploy ไม่ว่าจะเกิดเหตุการณ์ใด ๆ ก็ตามจะต้องถูกบันทึกไว้เสมอ เพื่อให้สามารถพิสูจน์การทำงานและตัวตนได้ 
โดย log ไม่ได้เขียนไว้ใน container แนะนำให้เก็บแบบ remote หรือพวก centralize log ไป


## สรุปเรื่องของ 12-factor
### 1.Codebase
Codebase คือ Version Control ที่ถูกแยกออกมาเป็น repository เดียวเพื่อปรับใช้ใน 1 แอปพลิเคชั่น โดยจะมีการสําเนา เพื่อปรับใช้ใน Instance ของ แอปพลิเคชั่นนั้นๆ ซึ่งพวกเรากลุ่ม 6 ได้มีการนำ Github มาใช้เพื่อเป็น Version Control สำหรับกลุ่ม
### 2.Dependencies
Dependencies คือ ทรัพยากรที่สําคัญต่อการพัฒนาโปรเจคต่างๆ ซึ่งจะมีลักษณะแบบที่เป็น require และ recommended โดยจะช่วยให้โปรเจคนั้นสามารถพัฒนาได้ง่ายเพราะมีทรัพยากรตามที่โปรเจคนั้นต้องการ
### 3.Config
Config คือการ คือการปรับสภาพแวดล้อมของตัวแอปพลิเคชั่น และ Library ต่างๆที่มายุ่งเกี่ยวกัน ให้เข้ากันหมายความว่าสามารถทํางานร่วมกันได้อย่างมีประสิทธิภาพ
### 4.Backing services
Backing Service คือ Service หรือ งานใดๆ ที่มีการยุ่งเกี่ยวหรือติดต่อกับทาง Server เช่น Database ระบบควบคุม message ต่างๆ เช่น RabbitMQ โดยสิ่งที่แตกต่างกันคือ resource ที่แบ่งออกจากกันบริเวณ 	Application Layer
### 5.Build, release, run
Build/Release/Run คือขั้นตอนของการสร้างและส่งตัวแอปพลิเคชั่น โดยมีด้วยกัน 3 ขั้นตอนประกอบไปด้วย
Build Stage คือ การแปลง Source Code ของเราให้เป็นสภาพที่พร้อมจะทํางาน
The Release Stage คือ การนําสิ่งที่ได้จาก Build Stage ไปรวมกับการกัาหนดค่าปัจจุบันของเราเพื่อเตรียมไปใช้งาน
The Run Stage คือ  รันแอปในสภาพแวดล้อมการดำเนินการ โดยการเปิดใช้กระบวนการของแอปบางชุดเทียบกับรุ่นที่เลือก
### 6.Processes
รัน App ให้ทำงานแบบ Stateless Process 1 ตัวขึ้นไป
App นั้นทำงานใน Environment ในฐานะ process 1 ตัวขึ้นไป
โดยเคสทั่วไปแล้ว Code จะเป็น script แบบ stand alone และ Environment ในการ execute คือโน้ตบุ๊คของ Developer ที่มี language runtime ติดตั้งไว้แล้ว และ process จะถูกสั่งผ่าน command line แต่การใช้งานจริงของ App นั้นอาจใช้ process อีกหลายประเภท และหลาย process
### 7.Port binding
Port binding คือตัวที่ให้บริการหรือจําลองสภาพแวดล้อมในการพัฒนาแอปพลิเคชั่นต่างๆ เช่น HTTP ที่เรามักรู้จักกันดี และใช้กันผ่าน Software Server เช่น XAMPP
### 8.Concurrency
Concurrency คือ การที่โปรแกรมประมวลผล process มากกว่า 1 process ซึ่งมักจะใช้ Thread ในการควบคุมการทํางาน เช่น Java 
### 9.Disposability
Disposability เป็นกระบวนการที่ช่วยในการเปิดและปิดระบบการใช้งานโดยสิ่งนี้อำนวยความสะดวกในการปรับขนาดที่ยืดหยุ่นอย่างรวดเร็ว การปรับใช้โค้ดหรือการเปลี่ยนแปลงการกำหนดค่าอย่างรวดเร็ว และความสมบูรณ์ของการปรับใช้ในการผลิต
### 10.Dev/prod parity
Dev/prod parity คือ การทำให้ development, staging และ production ให้มีความใกล้เคียงกันที่สุด
### 11.Logs
Logs คือบันทึกที่ช่วยให้มองเห็นพฤติกรรมของแอปที่ทำงานอยู่ ในสภาพแวดล้อมที่ทำงานบนเซิร์ฟเวอร์ โดยทั่วไปจะถูกเขียนไปยังไฟล์บนดิสก์
### 12.Admin processes
ควรมีคำสั่งสำหรับ Admin/ Management ที่ใช้สำหรับการ develop หรือการ maintenance โดยเฉพาะและต้องไม่ยุ่งเกี่ยวกับกับ Process หลักของ App และ Process นี้จะต้องถูกทำลายหลังใช้งานเสร็จสิ้นเป็นการรัน process แบบครั้งเดียว

## การนำ 12-factor with docker ไปประยุกต์ใช้
### 1.Codebase
นำแนวคิดมาประยุกต์กับ Git โดยใช้เป็นต้นแบบทำ version control
### 2.Dependencies
มีการประกาศ package ต่างๆ ไว้ใน package.json โดยแบ่งเป็น 2 ส่วนหลักๆก็คือ ส่วน dependencies ปกติกับ dependencies สำหรับ dev เพื่อให้สะดวกต่อการนำไปพัฒนาต่อยอดกับทดสอบระบบ<br/>
<img width="233" alt="image" src="https://user-images.githubusercontent.com/41195318/163718743-3bad4f5d-e9ee-4767-b6c3-19d37e305b00.png">
### 4.Backing services
มีการใช้งานระบบภายนอกอย่างเช่น MongoDB Cloud<br/>
<img width="206" alt="image" src="https://user-images.githubusercontent.com/41195318/163718776-5baa7269-54cc-4b1b-9c03-60a9832234fc.png">
### 5.Build, release, run
มีการสร้าง Dockerfile และ Docker compose เพื่อใช้ในการ Build, release, run
### 7.Port binding
ในทางฝั่ง backend มีการกำหนดการทำงานของ port ด้วย express โดยให้ทำงานตาม port ที่กำหนดหรือ environment port<br/>
<img width="181" alt="image" src="https://user-images.githubusercontent.com/41195318/163718702-3f6b504a-1b9e-418a-8dde-55886438e71d.png">


## ข้อมูลของ stat จาก code

|No.|Name|Line Change (%)|No. of Commit (%)|
|----|----|----|----|
|1|kns44|15%|15%|
|2|IJerickoZ|21%| 28%|
|3|it62070180|10%| 10%|
|4|Supakorndev|16%| 6%|
|5|BurnRadish|27%| 35%|
|6|OverEarth12|11%| 8%|

## ข้อมูลของ stat จาก wiki

|No.|Name|Line Change (%)|No. of Commit (%)|
|----|----|----|----|
|1|kns44|15%|12%|
|2|IJerickoZ|22%| 28%|
|3|it62070180|14%| 17%|
|4|Supakorndev|17%| 11%|
|5|BurnRadish|17%| 20%|
|6|OverEarth12|15%| 11%|

## สรุปการ Build Jenkins

### Frontend
|    Date   | Build | Build success | Build fail |
|:---------:|:-----:|:-------------:|:----------:|
| 11/4/2022 - 17/4/2022 |   20  |       9       |     11     |


### Backend
|    Date   | Build | Build success | Build fail |
|:---------:|:-----:|:-------------:|:----------:|
| 11/4/2022 - 17/4/2022 |   7   |       2       |      5     |
