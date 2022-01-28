## Git commit

### การแก้ไข้ข้อมูล Document

**ใช้รูปแบบ** <br/>
- docs : [description]

**ประกอบไปด้วย** <br/>
- description : คำอธิบายของการ commit

**ตัวอย่าง** <br/>
- docs : แก้ไขข้อมูลหัวข้อที่ 2

#### การอัพเดทแก้ไขบัค
**ใช้รูปแบบ** <br/>
- fix : [description]

**ประกอบไปด้วย** <br/>
- description : คำอธิบายของการ commit

**ตัวอย่าง**
- fix : แก้ไขการแสดงผลข้อมูลที่เกินมา ในหน้า Main.js<br/>

### การจัดการเกี่ยวกับ feature
**ใช้รูปแบบ**<br/>
- feat : [feature name] : [type] : [description]

**ประกอบไปด้วย**<br/>
- feature name : ชื่อ feature <br/>
- type :  ประเภท add, edit, delete<br/>
- description : คำอธิบายของการ commit<br/>

**ตัวอย่างการใช้งาน**<br/>
- feat : Find Restaurant : [edit] : แก้ไขฟังก์ชั่นการค้นหาโดยใช้ form input<br/>
- feat : Find Hotel : [edit] : แก้ไขฟังก์ชั่นการค้นหาโดยใช้ form input<br/>
- feat : Find Landmark : [edit] : แก้ไขฟังก์ชั่นการค้นหาโดยใช้ form input<br/>
- feat : Review : [add] : เพิ่มข้อความและกล่องคอมเมนต์<br/>
- feat : Review : [edit] : แก้ไขข้อความในกล่องคอมเมนต์<br/>
- feat : Review : [delete] : ลบกล่องคอมเมนต์<br/>

### เทคนิดที่เลือก : Mainline Branch Strategy
**การทำงานของ Mainline Branch Strategy**<br/>
* เป็นเทคนิคการทำงานบน Branch เดียว นั้นก็คือการจัดการทุกอย่างจะถูกไว้ที่เดียว<br/>

**ทำไมถึงเลือกเทคนิคนี้?**<br/>
* เพราะเป็นวิธีที่เรียบง่ายและมีประสิทธิภาพสําหรับทีมที่ไม่ใหญ่มาก ซึ่งเหมาะสมสําหรับทีมพัฒนาที่อยู่ในปัจจุบันนี้<br/>

**การแตก Branch**<br/>
* เนื่องจากเป็นงานขนาดเล็ก ทางทีมเลยให้แตก Branch ตามงานที่ได้รับมอบหมายหรือก็คือ 1 Branch 1 feature<br/>