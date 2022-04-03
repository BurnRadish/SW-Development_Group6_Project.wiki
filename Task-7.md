## Design Pipeline (Updated)
### Frontend
#### 1. Pull code
- ทำการ pull code มาจากโปรเจคโดยใช้ checkout SCM
#### 2. Download dependency
ทำการติดตั้ง dependency สำหรับฝั่ง backend
#### 3.ทำการสร้าง environment ไฟล์
    - สร้างไฟล์ .env
    - สร้างไฟล์ cypress.env.json
#### 4.กำหนดค่าในไฟล์ .env
    - กำหนดค่าตัวแปร VUE_API_KEY = “ลิงค์ tat api key” ภายในไฟล์ .env
#### 5.ทำ Unit Test Report
- สร้าง unit report บน Jenkins pipeline ที่ได้จาก unit test
#### 6.ทำ Unit Test Code Coverage Report
- สร้าง Unit Test Code Coverage Report
#### 7.ทำ Component Test Report
- สร้าง component test report บน Jenkins pipeline ที่ได้จาก component test
#### 8.ทำ Component Test Code Coverage Report
- สร้าง Component Test Code Coverage Report
#### 7. ทำการ deploy
- deploy โดยใช้ vercel
#### 8. Notification
- ได้รับ e-mail แจ้งเตือนว่า deploy สำเร็จแล้วจาก vercel

### แปลง Design ลงไฟล์ Jenkins ในส่วน Frontend

pipeline {

    agent any
    
    environment {
         VUE_API_KEY = "API TAT KEY"    
    }
    stages {
        stage('Pull code') {
            steps {
                checkout scm
            }
        }
        stage('Download dependency') {
            steps {
                dir("sdte-tnku"){
                    dir("frontend"){
                        sh 'npm install'   
                    }   
                }
            }
        }
        stage('create cypress.env.json'){
