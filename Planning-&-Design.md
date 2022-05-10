# โจทย์ [1] AIS https://www.ais.th/vaccinesforthais/
## Technical
## Frontend
1. Design UI ออกแบบหน้าตาของ UI ว่าแต่ละหน้าเป็นอย่างไรบ้าง
2. Develop จะใช้ NextJS และความรู้ Javascript, CSS ในการสร้างหน้า Pages และ Components โดยมีการดึงข้อมูลจาก Backend ผ่าน Axios
3. Test ทดสอบการทำงานจาก Acceptance Tests
4. Deploy การ Deploy จะใช้ Docker เป็นตัว Deploy

## Backend
1. Design API ออกแบบ API ในการจัดการข้อมูลการลงทะเบียนตามหลัก CRUD คือ Create, Read, Update, Delete และ มีการกำหนด Endpoint, รูปแบบการ Request โดยกำหนด API Method GET, POST, PUT, DELETE และรูปแบบการ Response ในรูปแบบของ JSON ของ API ในการทำ Request
2. Develop จะใช้ NodeJS ในการสร้างและการทำงานของ API
3. Test ทดสอบการ Request และ Response ของ API ว่าเป็นไปอย่างที่ออกแบบหรือไม่
4. Deploy การ Deploy จะใช้ Docker ให้ API ทำงาน


## Flow ลงทะเบียนรับวัคซีน
### User flow
<img src="https://cdn.discordapp.com/attachments/680435779767763019/973484411888750593/Screen_Shot_2565-05-10_at_14.18.05.png" alt="" width="750" />

1. `ผู้ใช้เข้าสู่หน้าแรก`
2. `ผู้ใช้กดปุ่มลงทะเบียนขอรับวัคซีน ระบบจะนำไปยังหน้ากรอกข้อมูล`
3. `ผู้ใช้กรอกข้อมูลส่วนตัวและกดยืนยัน ระบบจะนำไปยังหน้าผลการลงทะเบียน`
4. `ผู้ใช้สามารถดูรายละเอียดข้อมูลการขอรับวัคซีนได้`

### Task in Trello
https://trello.com/invite/b/pXu4N7oT/3dcc4996a1f2e237d8fd891b05b4a637/sw-dev-final
* กำหนด Task ที่ใช้ในแต่ละรอบเป็นงานเล็กๆ โดยมีการทำงานเป็นรอบ รอบละ 1 สัปดาห์


### Acceptance Test
| Case Name | Input ชื่อ | Input นามสกุล | Input เลขบัตร | Input เบอร์โทร | Expect Result |
| --- | --- | --- | --- | --- | --- |
| กรอกข้อมูถูกต้อง |  กฤษกร | อำนาจสถิตย์  | 11212121212  |  0633419999 | กรอกข้อมูลสำเร็จ ข้อมูลถูกเพิ่มในระบบ |
| กรอกข้อมูไม่ถูกต้อง  |  - |  - | aasdasd  | asdasd  | กรอกข้อมูลไม่ถูกต้องหรือกรอกข้อมูลไม่ครบ  |





