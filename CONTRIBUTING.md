# 🤝 Contribution Guidelines

เพื่อให้โค้ดของเราเป็นระเบียบและง่ายต่อการดูแลรักษา โปรดปฏิบัติตามกฎกติกาเหล่านี้ก่อนทำการ Commit หรือสร้างไฟล์ใหม่

## 📝 Naming Conventions (การตั้งชื่อ)

* **Database (Table & Column):** ใช้ `snake_case` ทั้งหมด (เช่น `borrow_records`, `user_id`)
* **PHP Variables & Functions:** ใช้ `camelCase` (เช่น `$getUserData`, `$availableQty`) ยกเว้นชื่อ Class ให้ใช้ `PascalCase`
* **HTML/CSS IDs & Classes:** ใช้ `kebab-case` (เช่น `btn-submit`, `login-form`)
* **JavaScript Variables & Functions:** ใช้ `camelCase` (เช่น `handleLogin()`, `equipmentId`)

## 🚦 Git Commit Messages (รูปแบบการ Commit)

ใช้มาตรฐาน Conventional Commits เพื่อง่ายต่อการอ่านประวัติการทำงาน โดยใช้รูปแบบ:
`<type>: <description>`

**Types ที่อนุญาตให้ใช้:**
* `feat:` เพิ่มฟีเจอร์ใหม่ (เช่น `feat: add login ajax process`)
* `fix:` แก้ไขบั๊ก (เช่น `fix: resolve PDO connection error`)
* `ui:` ปรับปรุงหน้าจอหรือ Tailwind CSS (เช่น `ui: update login form layout`)
* `docs:` แก้ไขหรือเพิ่มเอกสาร (เช่น `docs: update readme with docker command`)
* `refactor:` ปรับปรุงโค้ดโดยไม่เปลี่ยนการทำงาน (เช่น `refactor: clean up auth controller`)

**ตัวอย่างการ Commit:**
`git commit -m "feat: implement jQuery Confirm for login alerts"`