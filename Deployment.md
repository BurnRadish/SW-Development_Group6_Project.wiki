# Deployment
- [ตัวอย่าง deploy](https://sw-development-group6-project.vercel.app/)

# [Vercel](https://vercel.com/)
![](https://mms.businesswire.com/media/20211123005573/en/929867/23/vercel-logo-freelogovectors.net.jpg)

Vercel คือ Cloud Platform ที่ให้บริการทำ Static Hosting Website ต่างๆ และสามารถทำ Serverless Functions บน Cloud รวมทั้งยังสามารถ Integrate และสร้าง Workflow ผ่าน GitHub เพื่อทำ Automated Deployment
#### เหตุผลที่เลือก
เพราะในการ deploy โปรเจคที่ framework มีลักษณะเป็น single page เมื่อทำการทดสอบบนเครื่องมักจะถูกจัดการโดย Router ทั้งหมด แต่เมื่อ deploy ขึ้น webhost ไป webhost ไม่สามารถรู้ได้ว่า endpoint ของเราคืออะไร ทำให้ประสบกับปัญหา Page not found เมื่อพยายามรีโหลดไปยังหน้าอื่นๆที่ไม่ใช่หน้าหลัก ทำให้เราต้องเข้าไป config เส้นทางด้วยตัวเองทำให้เสียเวลา และยุ่งยาก แต่ใน vercel จะไม่พบปัญหานี้ทำให้ง่ายต่อการ deploy และยัง auto detect repo update ตามการอัปเดตบน git ช่วยให้ประหยัดเวลาไม่ต้องคอยมา deploy ใหม่ด้วยตนเองอีกครั้งเมื่อมีการอัปเดต repo

#### ขั้นตอนในการ Deploy
1. เข้าเว็บ Vercel.com และทำการ login บัญชี git
2. เมื่อล็อกอินมาแล้วให้กด new project 
3. หลังจากนั้น repository ในบัญชี git ของเราจะแสดงขึ้นมาเพื่อให้เราเลือก repo ที่จะ deploy ขึ้น web host หลังจากเลือกแล้วกด import
4. ทำการตั้งชื่อ project และเลือก FRAMEWORK PRESET (โดยปกติจะ Auto detect มาให้แล้ว)
5. กด deploy และรอจนเสร็จ
