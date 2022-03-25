## Testing Tools
ในส่วนของเครื่องมือในการ testing นั้นกลุ่มเราได้นำ [Cypress](https://cypress.io/), [Jest](https://jestjs.io/), [Testing-Library](https://testing-library.com/) และ [Test Utils](https://github.com/vuejs/vue-test-utils) มาใช้งาน


## Testing Structure

### Unit test
1. searchBar.vue
    * ทดสอบการกรอกข้อมูล keyword ลงในช่อง input 
    * ทดสอบการเลือกข้อมูลใน Combobox ว่ามีค่าถูกต้องหรือไม่
    * ทดสอบการกด Button
    * ตรวจสสอบ Url หลังการกดปุ่มว่ามีความถูกต้องหรือไม่ <br/>

### คำสั่ง test
```
cd frontend
npm run test:unit
```

#### SearchBar Result
![image](https://user-images.githubusercontent.com/41195318/158396187-ac0ddbad-0779-4313-95cd-fa4e92d2b38f.png)

### 2.backendApi
ทดสอบการทำงาน get ของทาง server backend
ทดสอบผลลัพธ์ status กรณีไม่พบข้อมูลที่หา

### คำสั่ง test
```
cd backend
npm run test
```
### backendApi Result
![Imgur](https://i.imgur.com/EPRwu1Q.png)

### Component test

#### คำสั่ง การรัน Test โดย Cypress

```
cd frontend
npx cypress run
```

1. searchBar.vue
    * มีการ Render Selection ออกมา
    * ใน Selection มีเมนูให้เลือก 3 ชนิด
    * มีการ Render ช่อง Input
    * มีการ Render Button
#### SearchBar Result
![image](https://user-images.githubusercontent.com/41195318/158395423-7bb6c612-8799-4e3e-addc-1b401d069e7c.png)

2. Result.vue & Detail.vue
    * มีการเช็คว่า ในหน้ามี Render หน้าถูกต้อง
    * มีข้อมูล card ไปหน้าต่อไป
    * หน้า Render มาถูกต้อง
### Resultpage : Result 
![image](https://i.imgur.com/s94DGTV.png)
### Detailpage : Result 
![image](https://i.imgur.com/5LHzUcb.png)

3. CardComponentTest&ReviewBox
   * มีการตรวจเช็คCard.vue ว่า Render ถูกต้อง
   * มีการ Review ในหน้า detail ว่า render ถูกต้อง
### CardComponentTest: Result 
![image](https://i.imgur.com/7grio5E.png)
### DetailpageReviewBox : Result 
![image](https://i.imgur.com/O3M8awZ.png)
## E2E Test Result
![image](https://user-images.githubusercontent.com/41195318/158390309-efc6b580-2778-4898-94b8-68722047c591.png)
![](https://i.imgur.com/Ictxxh6.gif)
## API Test
1. ค้นหา `restaurant (/restaurant/{place_id})` ด้วย place_id ที่ถูกต้อง
    - Status เท่ากับ 200
    - ค่าที่ได้รับกลับมาเป็น Object
2. ค้นหา `accommodation(/accommodation/{place_id})` ด้วย place_id ที่ถูกต้อง
    - Status เท่ากับ 200
    - ค่าที่ได้รับกลับมาเป็น Object
3. ค้นหา `attraction(/attraction/{place_id})` ด้วย place_id ที่ถูกต้อง
    - Status เท่ากับ 200
    - ค่าที่ได้รับกลับมาเป็น Object
4. ค้นหา `restaurant (/restaurant/{place_id})` ด้วย place_id ที่ไม่ถูกต้อง 
    - Status เท่ากับ 404
5. ค้นหา `accommodation(/accommodation/{place_id})` ด้วย place_id ที่ไม่ถูกต้อง
    - Status เท่ากับ 404
6. ค้นหา `attraction(/attraction/{place_id})` ด้วย place_id ที่ไม่ถูกต้อง
    - Status เท่ากับ 404
### API Test Result
![image](https://user-images.githubusercontent.com/41195318/158398291-36fae7c1-a9b4-498c-84a7-82e2aeee0098.png)
## Code Coverage
### Frontend
![image](https://user-images.githubusercontent.com/41195318/158393848-f2cd3fc2-2245-4087-bc4f-34249dd35955.png)
