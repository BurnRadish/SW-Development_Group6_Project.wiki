## Flow : รีวิวสถานที่
#### User flow :
![](https://i.imgur.com/Z3ua2Vl.png)
1. กรอกข้อมูลต่างๆเกี่ยวกับผู้รีวิว
	2. กรอกรายละเอียดของการรีวิวต่างๆ ได้แก่ rating, review detail
#### UI  Flow :
![](https://i.imgur.com/k7NL0HR.png)
1. ผู้ใช้ทำการกดไปที่รายละเอียดสถานที่ที่ต้องการจะรีวิว
	2. ผู้ใช้ทำการกรอกข้อมูลการรีวิวต่างๆโดยกดไปที่ช่องรีวิวสถานที่

#### Acceptance test :
|  Case No | Case Name  |  Case Description |  Input | Expected result  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
|   1 | เขียนรีวิวโดยข้อมูลครบถ้วน  | ให้ผู้ใช้กรอกรีวิวของตัวเองต่อ ที่พัก สถานที่ท่องเที่ยว หรือร้านอาหาร โดยกรอกข้อมูลอย่างครบถ้วน  | <table>  <thead>  <tr>  <th>Rating</th>  <th>Review Detail</th>  <th>Reviewer’s name</th>  </tr>  </thead>  <tbody>  <tr>  <td>5</td>  <td>“ร้านนี้อร่อยมาก”</td>  <td>“นายสมชาย”</td>  </tr>      </tbody>  </table> | รีวิวถูกโพสต์ลง Database  |
|   2 |  เขียนรีวิวโดยข้อมูลไม่ครบถ้วน  | ให้ผู้ใช้กรอกรีวิวของตัวเองต่อ ที่พัก สถานที่ท่องเที่ยว หรือร้านอาหาร  โดยกรอกข้อมูลอย่างไม่ครบถ้วน  | <table> <thead>  <tr>  <th>Rating</th>  <th>Review Detail</th>  <th>Reviewer’s name</th>  </tr>  </thead>  <tbody>  <tr>  <td>1</td>  <td>“”</td>  <td>“”</td>  </tr>    </tbody>  </table> |  ขึ้น Alert ให้กรอกข้อมูลให้ครบถ้วน |

### Technical 
#### Frontend<br/>
![](https://i.imgur.com/jnhB1Od.png)

* การออกแบบ UI <br/>
* เขียนโค้ดด้วย Vue.js ซึ่งประกอบไปด้วย WriteReview.js, EditReview.js<br/>
* Test ว่าสามารถเรียกข้อมูลผ่าน REST API มาแสดงได้อย่างถูกต้องหรือไม่<br/>
* Deploy ระบบ<br/>


#### Backend<br/>
![](https://i.imgur.com/7Gjujsa.png)
