---

### 📄 2. `architecture.md` (โครงสร้างระบบและ Database)

```markdown
# 🏗 System Architecture



## 📁 โครงสร้างไฟล์ (Directory Structure)
```text
/
├── assets/
│   ├── css/          # Tailwind CSS (Custom)
│   ├── js/           # สคริปต์ jQuery และ AJAX (แบ่งตามโมดูล เช่น auth.js, equipment.js)
│   └── images/
├── config/
│   └── database.php  # ไฟล์เชื่อมต่อ DB (PHP PDO)
├── controllers/      # โฟลเดอร์รับ Request จาก AJAX และส่งกลับเป็น JSON
│   ├── auth_process.php
│   └── equipment_process.php
├── includes/         # ไฟล์ Component ที่ใช้ซ้ำ (Header, Footer, Sidebar)
├── pages/            # หน้า UI ต่างๆ
│   ├── login.php
│   └── dashboard.php
├── database/
│   └── init.sql      # ไฟล์ SQL สำหรับสร้างตารางเบื้องต้น
├── docker-compose.yml
└── index.php         # Entry Point