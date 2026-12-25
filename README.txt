หมุนลุ้นกรูมมิ่งฟรี v3 (ต่อฐานข้อมูลกลาง Firebase โปรเจกต์ groming-game) — เวอร์ชันกันโกง

ไฟล์ในโฟลเดอร์นี้อัปโหลดไปด้วยกันทั้งหมด (index.html, register.html, js/, core/, lang/, icons/, art/, manifest.webmanifest)
- index.html     หน้าเกมสำหรับเครื่องหน้าร้าน
- register.html  หน้าลงทะเบียนพนักงาน (ทำ QR ชี้มาที่หน้านี้ ใส่ ?b=1 ถึง ?b=9 ท้ายลิงก์ (ตามลำดับรายชื่อ PDPK, CTEV, RLKB, CMHC, TMBK, ICSM, CSRC, SV33, CHAN)เพื่อเลือกสาขาให้อัตโนมัติ)
- firestore.rules กฎฐานข้อมูล ต้องวางใน Firebase > Firestore Database > Rules แล้วกด Publish พร้อมกับตอนอัปหน้าเว็บใหม่

ตั้งค่าใน Firebase (ทำครั้งเดียว)
1. Authentication > Sign-in method: เปิด Email/Password (Anonymous เปิดไว้เหมือนเดิม ใช้กับหน้าลงทะเบียน)
2. Authentication > Users > Add user: สร้างบัญชีสาขา 8 บัญชี (บวกบัญชีทดสอบ PDPK) กับผู้จัดการ 1 บัญชี ตั้งรหัสผ่านเอง
3. Firestore Database > Data: สร้างคอลเลกชัน roles แล้วเพิ่มเอกสารให้ทุกบัญชี
   - Document ID = User UID ของบัญชีนั้น (คัดลอกจากหน้า Users)
   - บัญชีสาขา: role = branch, branch = รหัสสาขา 4 ตัว: PDPK (ทดสอบ), CTEV, RLKB, CMHC, TMBK, ICSM, CSRC, SV33, CHAN
   - บัญชีผู้จัดการ: role = manager, branch = (ว่าง), name = ผู้จัดการ
   ทุกช่องเป็นชนิด string

ใช้งาน
- เครื่องหน้าร้านลงชื่อด้วยบัญชีสาขาครั้งเดียว เครื่องจะล็อกเป็นสาขานั้น
- ผู้จัดการไม่มี PIN ในโค้ดแล้ว ใช้อีเมล + รหัสผ่านผู้จัดการ เพื่ออนุมัติพนักงาน ลบพนักงาน และยืนยันใบเสร็จแทน
- พนักงานลงทะเบียนเองผ่าน QR แล้วรอผู้จัดการอนุมัติ อนุมัติแล้วใช้ PIN ได้ทุกเครื่อง

ตั้งค่าใน index.html (ส่วน CONFIG): branches, prizes (รหัส EAN-13 จริง), couponDays (ไม่เกิน 31 วันตามกฎ), art, managerEmail
ถ้าเปลี่ยนชื่อสาขา ต้องแก้ทั้ง index.html, register.html และ firestore.rules ให้ตรงกัน
