## Design pipeline
### Front end pipeline design
1. ทำการ clone project จาก github
    - ทำการ clone จาก branch ‘master’ จาก project ‘https://github.com/BurnRadish/SW-Development_Group6_Project.git’
2. ติดตั้ง dependency สำหรับ frontend
    - ทำการติดตั้ง dependency สำหรับโปรเจค โดยใช้คำสั่ง “npm install” ใน folder ของ sdte-tnku
3.ทำการสร้าง environment ไฟล์
    - สร้างไฟล์ .env
    - สร้างไฟล์ cypress.env.json
4.กำหนดค่าในไฟล์ .env
    - กำหนดค่าตัวแปร VUE_API_KEY = “ลิงค์ tat api key” ภายในไฟล์ .env
5.กำหนดค่าในไฟล์ cypress.env.json
    - กำหนดค่าตัวแปร token = “ลิงค์ tat api key” ภายในไฟล์ cypress.env.json
6. ทำการทดสอบ Unit Test
    - ทำการทดสอบ Unit Testing โดยใช้คำสั่ง “npm run test:unit”
8. ทำการเก็บผลลัพธ์การทดสอบ Unit Test
    - เก็บผลลัพธ์การทดสอบจาก Console Log
9. ทำการทดสอบ Component Test และ E2E Test
    - ทำการทดสอบ Component Testing และ E2E โดยใช้ Cypress โดยรันคำสั่ง npx cypress run
10. ทำการเก็บผลลัพธ์การทดสอบจากการทำ Component Test และ E2E Test
    - เก็บผลลัพธ์ในรูปแบบไฟล์วิดีโอและ Log
11. Deploy ระบบ
    - ทำการ Deploy ระบบด้วย vercel
12. แจ้งเตือน Notification
    - Vercel ทำการแจ้งเตือนผ่าน E-mail ว่า deploy สำเร็จแล้ว
### Back end pipeline design
1. ทำการ clone project จาก github
    - ทำการ clone จาก branch ‘master’ จาก project ‘https://github.com/BurnRadish/SW-Development_Group6_Project.git’
2. ติดตั้ง dependency สำหรับ backend
    - ทำการติดตั้ง dependency สำหรับ backend โดยการใช้คำสั่ง “cd backend” เพื่อไป folder ของ backend แล้วทำการใช้คำสั่ง “npm install”
3. ทำการสร้าง environment ไฟล์
    - ทำการสร้างไฟล์ .env
4. ทำการตั้งค่า environment ไฟล์
    - ทำการกำหนดค่าตัวแปร mongoDB = “ลิงค์ cloud database” ภายในไฟล์ .env
5. ทำการรัน server
    - ใช้คำสั่ง “npm start” ใน folder “backend”
6. ทำการทดสอบ Unit test
    - ทดสอบโดยการใช้คำสั่ง “npm run test”
7. ทำการเก็บผลลัพธ์การทดสอบ Unit Test
    - เก็บผลลัพธ์การทดสอบจาก Console Log
8. Deploy ระบบ
    - ทำการ Deploy ระบบด้วย vercel
9. แจ้งเตือน Notification
    - Vercel ทำการแจ้งเตือนผ่าน E-mail ว่า deploy สำเร็จแล้ว
