Werewolf Online — ชุดเริ่มต้น Firebase

โปรเจกต์ Firebase: werewolf-online-72116
Region: asia-southeast1

ไฟล์:
- public/index.html: หน้าเว็บเกมต้นแบบ
- functions/index.js: Cloud Functions สำหรับสร้างห้อง/เข้าห้อง/แจกบทบาท/ดูบทบาท/เปลี่ยนช่วงเกม/โหวต/ปรับสถานะผู้เล่น
- database.rules.json: ปิดการอ่านและเขียนฐานข้อมูลจาก client ทั้งหมด เพื่อให้ข้อมูลลับผ่าน Functions เท่านั้น
- firebase.json และ .firebaserc: ตั้งค่า deploy

ข้อควรทราบสำคัญ:
1) ยังไม่ได้ deploy หรือทดสอบบนโปรเจกต์ Firebase จริง
2) Cloud Functions ต้อง deploy ด้วย Firebase CLI และโดยทั่วไปต้องเปลี่ยนโปรเจกต์เป็นแพ็กเกจ Blaze พร้อมผูกบัญชีเรียกเก็บเงิน แม้มีโควต้าฟรีก็ตาม ควรตรวจสอบค่าใช้จ่ายก่อนเปิดใช้
3) ก่อนใช้เล่นจริง ควรเพิ่ม App Check, จำกัดการเรียกซ้ำ/ป้องกัน brute-force รหัส GM, การนับคะแนน/ตัดสินผลโหวต และการซิงก์สถานะหน้าจอแบบ realtime
4) รหัส GM ถูกเก็บเป็น salted scrypt hash ฝั่ง server; ผู้เล่นอ่าน privateRoles ไม่ได้เพราะ Rules ปิดทั้งหมดและอ่านผ่าน callable function เท่านั้น
5) ห้ามเปลี่ยน database.rules.json เป็น read/write true

ขั้นตอน deploy (ต้องใช้คอมพิวเตอร์หรือ Cloud Shell):
- ติดตั้ง Node.js 20 และ Firebase CLI
- firebase login
- cd werewolf_firebase
- firebase use werewolf-online-72116
- firebase deploy --only functions,database,hosting

หมายเหตุ: ไฟล์นี้เป็น starter scaffold สำหรับทำงานต่อ ไม่ใช่ระบบ production ที่รับรองความปลอดภัยครบถ้วน
