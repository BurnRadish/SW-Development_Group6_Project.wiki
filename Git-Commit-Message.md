## Git commit

### การแก้ไข้ข้อมูล Document
ใช้สำหรับจัดการ commit ที่เกี่ยวกับ document

**ใช้รูปแบบ** <br/>
`- docs : [description]` <br/>

**ประกอบไปด้วย** <br/>
`- description : คำอธิบายของการ commit`

**ตัวอย่าง** <br/>
`- docs : แก้ไขข้อมูลหัวข้อที่ 2`

### การอัพเดทแก้ไขบัค
ใช้สำหรับจัดการ commit เกี่ยวกับการแก้ไขบัค
**ใช้รูปแบบ** <br/>
`- fix : [description]`

**ประกอบไปด้วย** <br/>
`- description : คำอธิบายของการ commit`

**ตัวอย่าง** <br/>
`- fix : แก้ไขการแสดงผลข้อมูลที่เกินมา ในหน้า Main.js`

### การจัดการเกี่ยวกับ feature
ใช้สำหรับจัดการ commit เกี่ยวกับ feature
**ใช้รูปแบบ**<br/>
`- feat : [feature name] : [type] : [description]`

**ประกอบไปด้วย**<br/>
```
- feature name : ชื่อ feature
- type :  ประเภท add, edit, delete
- description : คำอธิบายของการ commit
```

**ตัวอย่างการใช้งาน**<br/>
```
- feat : Find Restaurant : [edit] : แก้ไขฟังก์ชั่นการค้นหาโดยใช้ form input
- feat : Find Hotel : [edit] : แก้ไขฟังก์ชั่นการค้นหาโดยใช้ form input
- feat : Find Landmark : [edit] : แก้ไขฟังก์ชั่นการค้นหาโดยใช้ form input
- feat : Review : [add] : เพิ่มข้อความและกล่องคอมเมนต์
- feat : Review : [edit] : แก้ไขข้อความในกล่องคอมเมนต์
- feat : Review : [delete] : ลบกล่องคอมเมนต์
```



### การจัดการ System
ใช้สำหรับกรณีที่มีการอัปเดต package, plugin ต่างๆที่ใช้ใน project <br/>

**ใช้รูปแบบ** <br/>
`- System : [description]`

**ประกอบไปด้วย** <br/>
`- description : คำอธิบายของการ commit`<br/>

**ตัวอย่าง** <br/>
`- System : เพิ่ม package Bootstrap Icon สำหรับเรียกใช้งาน icon ของ bootstrap`

### การจัดการ Test

**ใช้รูปแบบ** <br/>
`- Test : [type] :[description]`
