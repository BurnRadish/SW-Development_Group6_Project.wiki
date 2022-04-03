- [Design pipeline (updated)](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-7#design-pipeline-updated)
- [สรุป build Jenkins](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-7#%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B%E0%B8%81%E0%B8%B2%E0%B8%A3-build-jenkins)
- [สรุปการสร้าง Docker](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-7#%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87-dockerfile)
- [Link docker hub](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-7#dockerhub-link)
- [สรุป Best practices](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-7#%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B%E0%B9%80%E0%B8%AD%E0%B8%81%E0%B8%AA%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%A3%E0%B8%B7%E0%B9%88%E0%B8%AD%E0%B8%87-best-practices-for-writing-dockerfiles)
- [สรุป Line change](https://github.com/BurnRadish/SW-Development_Group6_Project/wiki/Task-7#%E0%B8%AA%E0%B8%A3%E0%B8%B8%E0%B8%9B-line-change-%E0%B9%81%E0%B8%A5%E0%B8%B0-%E0%B8%88%E0%B8%B3%E0%B8%99%E0%B8%A7%E0%B8%99-commit-%E0%B8%82%E0%B8%AD%E0%B8%87-wiki)

## Design Pipeline (Updated)
### Frontend
#### 1. Pull code
- ทำการ pull code มาจากโปรเจคโดยใช้ checkout SCM
#### 2. Download dependency
- ทำการติดตั้ง dependency สำหรับฝั่ง backend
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
```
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
            steps{
                echo 'create cypress.env.json'
            }
        }
        stage('add token cypress.env.json'){
            steps{
                echo 'add token in cypress.env.json'
            }
        }
        stage("Unit Test Report"){
            steps {
                dir("sdte-tnku"){
                    dir("frontend"){
                        sh "npm run test:unit-report"
                    }
                }
            }
        }
        stage("Create Unit Test Code Coverage Report"){
            steps {
                clover(cloverReportDir: 'stde-tnku/frontend/coverage', cloverReportFileName: 'clover.xml',
                healthyTarget: [methodCoverage: 70, conditionalCoverage: 80, statementCoverage: 80],
                unhealthyTarget: [methodCoverage: 0, conditionalCoverage: 0, statementCoverage: 0],
                failingTarget: [methodCoverage: 0, conditionalCoverage: 0, statementCoverage: 0])
                publishHTML([
                    allowMissing: false, 
                    alwaysLinkToLastBuild: false, 
                    keepAll: false, 
                    reportDir: 'sdte-tnku/frontend/coverage/lcov-report', 
                    reportFiles: 'index.html', 
                    reportName: 'Unit Test Code Coverage report',
                ])
            }
        }
        stage('Component Test Report') {
            steps {
                dir("sdte-tnku"){
                    dir("frontend"){
                        sh 'npm install cypress'
                        sh 'npm run test:component-report'
                    }
                }
            }
        }
        stage("Create Component Test Coverage Report"){
            steps {
                publishHTML([
                    allowMissing: false, 
                    alwaysLinkToLastBuild: false,
                   keepAll: false, 
                    reportDir: './sdte-tnku/frontend/cypress/reports/mochareports/', 
                    reportFiles: 'report.html', 
                    reportName: 'Component Test Code Coverage report', 
                    reportTitles: ''
                ])
            }
        }
        stage('Deploy system') {
            steps {
                echo 'Deploy system with vercel'
            }
        }
        stage('Notification') {
            steps {
                echo 'Waiting for notification via vercel'
            }
        }
    }
}
```
### Backend
#### 1. Pull code
- ทำการ pull code มาจากโปรเจคโดยใช้ checkout SCM
#### 2. Download dependency
- ทำการติดตั้ง dependency สำหรับฝั่ง backend
#### 3. ทำ Unit test
- ใช้คำสั่ง test => npm run test
#### 4. สร้าง Unit test report
- สร้าง unit report บน Jenkins pipeline ที่ได้จาก unit test
#### 5. ทำ coverage report
- ทำการรัน coverage test โดย => npm run test:coverage
#### 6. สร้าง Coverage report
- สร้าง coverage report บน Jenkins pipeline ที่ได้จาก coverage report
#### 7. ทำการ deploy
- deploy โดยใช้ vercel
#### 8. Notification
- ได้รับ e-mail แจ้งเตือนว่า deploy สำเร็จแล้วจาก vercel

### แปลง Design ลงไฟล์ Jenkins ใน Backend
```
pipeline {

    agent any
    
    stages {
        stage('Pull code') {
            steps {
                checkout scm

            }
        }
        stage('Download dependency') {
            steps {
                dir("sdte-tnku"){
                    dir("backend"){
                        sh 'npm install'   
                    }   
                }
            }
        }
        stage("Run unit test"){
            steps {
                dir("sdte-tnku"){
                    dir("backend"){
                        sh 'npm run test'   
                    }
                }
            }
        }
        stage("Create unit test report"){
            steps {
                publishHTML([
                    allowMissing: false, 
                    alwaysLinkToLastBuild: false, 
                    keepAll: false, 
                    reportDir: './sdte-tnku/backend/mochawesome-report', 
                    reportFiles: 'mochawesome.html', 
                    reportName: 'Unit test report', 
                    reportTitles: ''
                ])
            }
        }
        stage("Create coverage test"){
            steps {
                dir("sdte-tnku"){
                    dir("backend"){
                        sh 'npm run test:coverage'   
                    }
                }
            }
        }
        stage("Create coverage report"){
            steps {
                publishHTML([
                    allowMissing: false, 
                    alwaysLinkToLastBuild: false, 
                    keepAll: false, 
                    reportDir: './sdte-tnku/backend/coverage', 
                    reportFiles: 'index.html', 
                    reportName: 'Coverage report', 
                    reportTitles: ''
                ])
            }
        }
        stage("Deploy"){
            steps {
                echo "Waiting for vercel to deploy"
            }
        }
        stage("Notification"){
            steps {
                echo 'Waiting for email notification'
            }
        }
    }
}
```

## สรุปการ Build Jenkins
### Frontend
|    Date   | Build | Build success | Build fail |
|:---------:|:-----:|:-------------:|:----------:|
| 1/4/2022 |   7   |       2       |      5     |
| 2/4/2022 |   7   |       2       |      5     |
### Backend
|    Date   | Build | Build success | Build fail |
|:---------:|:-----:|:-------------:|:----------:|
| 30/3/2022 |   7   |       5       |      2     |

## สรุปการสร้าง Dockerfile
### Frontend

![image](https://user-images.githubusercontent.com/41195318/161385447-cf3ebb6b-158d-4d44-9680-e0e5d10e11f0.png)
* Line#1: กำหนดสภาพแวดล้อมให้ใช้เป็น node เวอร์ชั่น 16.14
* Line#3: สั่งให้ติดตั้ง package http-server
* Line#5: กำหนด Working Directory ให้กับ Docker ที่ Path /app
* Line#7: Copies file ไฟล์ที่ขึ้นต้นด้วย package และทลงท้ายด้วย .json มาที่ Docker Path /app
* Line#9: สั่งให้ติดตั้ง package ตามไฟล์ที่คัดลอกมา
* Line#11: Copy source code ทั้งหมดไปที่ Docker Path /app
* Line#13: สั่ง Build Source Code
* Line#15: กำหนด port ไว้ที่ 8080
* Line#17: สั่งรัน website
```docker build -t frontend .```
```docker run -dp 8080:8080 frontend```
	
### Backend 
![image](https://i.imgur.com/5R5revR.png)

* Line#1: กำหนดสภาพแวดล้อมให้ใช้เป็น node เวอร์ชั่นล่าสุด
* Line#3: กำหนด Working Directory ให้กับ Docker ที่ Path /sdte-tnku-backend
* Line#5: Copies file ไฟล์ที่ขึ้นต้นด้วย package และทลงท้ายด้วย .json มาที่ Docker Path /sdte-tnku-backend
* Line#7: สั่งให้ติดตั้ง package ตามไฟล์ที่คัดลอกมา
* Line#9: Copy source code ทั้งหมดไปที่ Docker Path /server
* Line#11: กำหนด port ไว้ที่ 3000
* Line#13: รัน server ด้วยโดย node ชื่อไฟล์เป็น index.js
```docker build -t backend .```
```docker run -d -p 3000:3000 backend```

### Dockerhub Link
#### Frontend
https://hub.docker.com/r/ijerickoz/team-6-fronend-1.0
#### Backend
https://hub.docker.com/repository/docker/siwakorn62070180/team-6-backend

## สรุปเอกสารเรื่อง Best practices for writing Dockerfiles
1. สร้าง Container ชั่วคราวไว้
2. ทำความเข้าใจกับ Build Context
3. สร้าง Pipe ให้กับ Dockerfile ผ่าน stdin 
   - สร้าง image โดยไม่มีระบุ build context เช่น ```docker build -t myimage:latest -```
   - สร้าง image โดยระบุ build context อยู่ภายในเครื่อง เช่น ```docker build -t myimage:latest -f- .```
   - สร้าง image โดยระบุ build context ระยะไกล เช่น ```docker build -t myimage:latest -f- https://github.com/docker-library/hello-world.git```
4. เมื่อจะแยกไฟล์ที่ไม่ต้องการออกจากการ Build ให้ใช้ .dockerignore ในการ ignore ไฟล์ที่ไม่ต้องการไป
5. ใช้ multi-stage builds เพราะจะทำให้ขนาดของ Image เล็กลงอย่างมาก
6. ไม่ติดตั้ง package ที่ไม่จำเป็น
7. ควรแยก Container ออกให้แต่ละ Container รับผิดชอบในแต่ละ 1 Process
8. พยายามลด layers ให้ได้มากที่สุด เพื่อให้ได้ performance ที่ดี
9. เรียงบรรทัดของ argument ตามตัวอักษร เพื่อช่วยหลีกเลี่ยงการมี package ซ้ำและทำให้ List อัพเดตได้ง่ายขึ้น อีกทั้งยังทำให้อ่านได้ง่ายขึ้นด้วย และหลังแต่ละ argument เว้น spacebar และใส่ backslash (/) ก็ช่วยได้ด้วยเช่นกัน
10. เมื่อจะ build image หลัง Docker ตรวจสอบ instructions ที่เราป้อนเข้าไปแล้ว จะทำการหา image ที่เก็บไว้ใน cache ที่สามารถนำมาใช้กับ image ใหม่ได้

### สรุป Best practices ที่ทีมใช้ <br/>
1. สร้าง Container ชั่วคราว(Create ephemeral containers) ตัว Container สามารถหยุดและทำลาย แล้วสามารถ Re-build ใหม่ได้<br/>
2. ทำความเข้าใจใน build context (Understand build context) ในการรันคำสั่ง ```docker build -t <tag name> .``` <<< ได้ใช้ ```.``` เข้ามาเพื่อระบุว่าให้รัน docker build ที่ path เดียวกันกับ Dockerfile<br/>
3. ไม่ติดตั้ง package ที่ไม่จำเป็น(Don’t install unnecessary packages) 
4. แยก Container(Decouple applications) มีการแยก Container กันระหว่าง frontend และ backend

### สรุป Line change และ จำนวน commit ของ WIKI
|No.|Name|Line Change (%)|No. of Commit (%)|
|----|----|----|----|
|1|kns44|16%| 13%|
|2|IJerickoZ|16%| 23%|
|3|it62070180|16%| 20%|
|4|Supakorndev|18%| 12%|
|5|BurnRadish|17%| 20%|
|6|OverEarth12|16%| 12%|

### สรุป Line change และ จำนวน commit ของ Code
|No.|Name|Line Change (%)|No. of Commit (%)|
|----|----|----|----|
|1|kns44|66%|47%|
|2|IJerickoZ|6%| 9%|
|3|it62070180|4%| 6%|
|4|Supakorndev|6%| 4%|
|5|BurnRadish|13%| 29%|
|6|OverEarth12|5%| 5%|

     