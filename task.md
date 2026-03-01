---

### 📄 3. `task.md` (Checklist การทำงาน)

```markdown
# 📋 Development Tasks

## 🎯 Phase 1: Database & Login (Foundation)
- [ ] ติดตั้งและคอนฟิก Docker (`docker-compose.yml`) + นำเข้า `init.sql`
- [ ] สร้างไฟล์เชื่อมต่อฐานข้อมูล `config/database.php` (ใช้ PDO + Try/Catch)
- [ ] ออกแบบหน้า UI Login ด้วย Tailwind CSS (เน้นสะอาดตา เข้าใจง่าย)
- [ ] เขียนสคริปต์ AJAX สำหรับส่งข้อมูล Login (`assets/js/auth.js`)
- [ ] เขียน Backend `controllers/auth_process.php` จัดการ Login และ Session
- [ ] ติดตั้ง jQuery Confirm เพื่อแสดงผล Alert (เช่น "เข้าสู่ระบบสำเร็จ" หรือ "รหัสผ่านไม่ถูกต้อง")
- [ ] ทำระบบ Logout และการทำ Route Protection เบื้องต้น

## 🎯 Phase 2: Equipment Management (CRUD สำหรับ Admin)
- [ ] สร้างหน้า UI ตารางแสดงรายการอุปกรณ์กีฬา
- [ ] ทำระบบเพิ่มอุปกรณ์ (Add Equipment) ผ่าน AJAX + SweetAlert/jQuery Confirm
- [ ] ทำระบบแก้ไข (Edit) และ ลบ (Delete แบบ Soft Delete หรือเปลี่ยน Status)
- [ ] อัปเดตจำนวน (Available Quantity) อัตโนมัติ

## 🎯 Phase 3: Borrow - Return System (Core Feature)
- [ ] สร้างหน้า UI สำหรับนักศึกษา/บุคลากร เลือกดูอุปกรณ์ที่ว่าง
- [ ] ทำระบบกด "ยืม" (Borrow) ตัดสต๊อก `available_qty` ทันทีผ่าน AJAX
- [ ] สร้างหน้า Dashboard Admin สำหรับดูคิวการยืม
- [ ] ทำระบบกด "คืน" (Return) อัปเดตสถานะและคืนสต๊อก `available_qty`

## 🎯 Phase 4: Dashboard & Polish
- [ ] สร้างหน้า Dashboard สรุปสถิติ (อุปกรณ์ยอดฮิต, อุปกรณ์ที่ค้างส่ง)
- [ ] ตรวจสอบ UI/UX (Responsive ด้วย Tailwind)
- [ ] Refactor โค้ดส่วนที่ซ้ำซ้อน และตรวจสอบการป้องกัน SQL Injection / XSS อีกครั้ง