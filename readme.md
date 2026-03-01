# 🏀 Sports Borrowing System (ระบบยืม-คืนอุปกรณ์กีฬา)

ระบบจัดการการยืมและคืนอุปกรณ์กีฬาสำหรับบุคลากรและนักศึกษา ออกแบบมาให้ใช้งานง่าย รวดเร็ว และไม่ซับซ้อน (User-Friendly) ขับเคลื่อนด้วยระบบหลังบ้านที่ปลอดภัยและระบบหน้าบ้านที่ตอบสนองไว

## 🛠 Tech Stack
* **Frontend:** HTML5, Tailwind CSS, JavaScript (jQuery, AJAX)
* **UI Components:** jQuery Confirm (สำหรับ Alert และ Dialog)
* **Backend:** PHP 8.x (PDO สำหรับป้องกัน SQL Injection)
* **Database:** MySQL 8.x
* **Infrastructure:** Docker & Docker Compose

## 🚀 วิธีการติดตั้งและรันโปรเจกต์ (Docker)

1. Clone โปรเจกต์นี้ลงในเครื่องของคุณ
2. เปิด Terminal แล้วเข้าไปที่โฟลเดอร์ของโปรเจกต์
3. รันคำสั่งต่อไปนี้เพื่อสร้างและเริ่มทำงาน Container:
   ```bash
   docker-compose up -d --build