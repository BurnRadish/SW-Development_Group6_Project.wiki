## Testing Tools
ในส่วนของเครื่องมือในการ testing นั้นกลุ่มเราได้นำ [Cypress](https://cypress.io/), [Jest](https://jestjs.io/), [Testing-Library](https://testing-library.com/) และ [Test Utils](https://github.com/vuejs/vue-test-utils) มาใช้งาน


## Testing Structure

#### Unit test
1. searchBar.vue
    * ทดสอบการกรอกข้อมูล keyword ลงในช่อง input 
    * ทดสอบการเลือกข้อมูลใน Combobox ว่ามีค่าถูกต้องหรือไม่
    * ทดสอบการกด Button
    * ตรวจสสอบ Url หลังการกดปุ่มว่ามีความถูกต้องหรือไม่ <br/>
#### SearchBar Result
![image](https://user-images.githubusercontent.com/41195318/158396187-ac0ddbad-0779-4313-95cd-fa4e92d2b38f.png)


#### Component test
1. searchBar.vue
    * มีการ Render Selection ออกมา
    * ใน Selection มีเมนูให้เลือก 3 ชนิด
    * มีการ Render ช่อง Input
    * มีการ Render Button
#### SearchBar Result
![image](https://user-images.githubusercontent.com/41195318/158395423-7bb6c612-8799-4e3e-addc-1b401d069e7c.png)