# Word Quest

เกมทายคำศัพท์ภาษาอังกฤษจากภาพ สำหรับนักเรียน ป.4–ป.6 (ไฟล์เดียว: `index.html` ไม่ต้องติดตั้งอะไร)

## วิธีเปิดบน GitHub Pages
1. เข้า github.com แล้วสร้าง repository ใหม่ ชื่อ `word-quest` (Public)
2. กด **Add file → Upload files** แล้วลากไฟล์ `index.html`, `README.md`, `.nojekyll` ใส่ จากนั้นกด **Commit changes**
3. ไปที่ **Settings → Pages** เลือก **Source: Deploy from a branch**, Branch: `main`, Folder: `/ (root)` แล้วกด Save
4. รอประมาณ 1–2 นาที เว็บจะอยู่ที่ `https://<ชื่อผู้ใช้>.github.io/word-quest/`

## วิธีเพิ่มคำศัพท์
เปิด `index.html` หาตัวแปร `RAW` เพิ่มหมวดใหม่ในรูปแบบ
`id:["ชื่อไทย","ชื่ออังกฤษ","emoji","English=ไทย=emoji|..."]` โดยต้องมี 20 คำต่อหมวด (ระบบตรวจให้อัตโนมัติ)

## วิธีเปลี่ยนเป็นภาพจริง
ตอนนี้ใช้ Emoji เป็นภาพทายคำ ถ้ามีไฟล์ภาพ ให้แก้ฟิลด์ `img` ของคำศัพท์ให้ชี้ไปที่ไฟล์ใน `images/<หมวด>/`
