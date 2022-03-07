## Testing Tools
ในส่วนของเครื่องมือในการ testing นั้นกลุ่มเราได้นำ [Jest](https://jestjs.io/), [Testing-Library](https://testing-library.com/) และ [Test Utils](https://github.com/vuejs/vue-test-utils) มาใช้งาน

#### ขั้นตอนในการ run test

```sh
cd tests

npm run test
```

## Testing Structure

#### Integration test
1. searchBar.vue
    * ทดสอบการกรอกข้อมูล keyword ลงในช่อง input 
    * ทดสอบการเลือกข้อมูลใน Combobox ว่ามีค่าถูกต้องหรือไม่
    * ทดสอบการกด Button
    * ตรวจสสอบ Url หลังการกดปุ่มว่ามีความถูกต้องหรือไม่ <br/>

#### Component test
1. searchBar.vue
    * มีการ Render Selection ออกมา
    * ใน Selection มีเมนูให้เลือก 3 ชนิด
    * มีการ Render ช่อง Input
    * มีการ Render Button