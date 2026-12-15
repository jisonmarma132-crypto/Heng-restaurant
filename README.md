# Heng Khaotom Ratchaphruek — V2

เว็บไซต์ต้นแบบร้านอาหาร HTML / CSS / JavaScript พร้อมภาพประกอบ AI 52 รายการ

## เปิดทดสอบ
เปิด `index.html` หรือเปิด Terminal ในโฟลเดอร์นี้แล้วใช้ `python -m http.server 8000` และเปิด http://localhost:8000

## GitHub Pages
สร้าง repository ชื่อ `heng-restaurant` จากนั้นนำไฟล์และโฟลเดอร์ทั้งหมดในโปรเจกต์นี้ไปไว้ที่ root ของ repository

```sh
git init
git add .
git commit -m "Initial Heng restaurant website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/heng-restaurant.git
git push -u origin main
```

Settings → Pages → Deploy from a branch → main → /(root) → Save

## โครงสร้าง
- `index.html`: หน้าร้านและ Admin demo
- `css/style.css`: ดีไซน์
- `js/menu-data.js`: รายการอาหารและราคา
- `js/app.js`: ค้นหา ตะกร้า ออเดอร์ทดลอง และ Admin demo
- `assets/food/`: รูปแยก 52 รายการ

## ก่อนใช้งานจริง
- ยืนยันข้อมูลร้าน เวลาเปิดปิด พิกัด Facebook ชื่ออาหาร ราคา ขนาด และรูป AI กับเจ้าของร้าน
- รูปอาหารสร้างด้วย AI ไม่ใช่ภาพถ่ายจริง ต้องคงคำชี้แจงไว้
- Admin และออเดอร์เป็น demo เท่านั้น ไม่มี authentication และใช้ localStorage ไม่ใช่ฐานข้อมูลกลาง ห้ามใช้รับข้อมูลลูกค้าจริง
- GitHub Pages รัน Spring Boot/MySQL ไม่ได้ ขั้นต่อไปต้องมี API, database, authentication และ hosting แยกต่างหาก
