# คิวงาน (QueueWork) — Web App / PWA สำหรับ GitHub Pages

โฟลเดอร์นี้เตรียมไฟล์ครบสำหรับนำขึ้น **GitHub Pages** และติดตั้งเป็นแอปบนหน้าจอโฮมของ **iPhone**

## ไฟล์ในชุดนี้
- `index.html` — ตัวแอปหลัก (ครบทุกฟีเจอร์: ปฏิทิน, รายการทั้งหมด, สรุปบัทเจต, เวลา 24 ชม., เตือนเวลาชน, ตั้งค่า, โหมดมืด/สว่าง, ซ่อนบัทเจต, ส่งออก `.ics` / CSV / JSON)
- `manifest.json` — ข้อมูลชื่อและไอคอนแอปสำหรับติดตั้งบนมือถือ
- `sw.js` — Service Worker ช่วยจำหน้าแอปไว้เปิดใช้งานได้เร็วขึ้น
- `icon-192.png`, `icon-512.png` — ไอคอนแอป

## วิธีนำขึ้น GitHub Pages (ไม่กี่นาที)
1. เข้า [github.com](https://github.com) → กด **New repository** ตั้งชื่อเช่น `queuework` → เลือก **Public** → กด **Create repository**
2. กด **uploading an existing file** แล้วลากไฟล์ทั้ง 5 ไฟล์ (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) ขึ้นไป → กด **Commit changes**
3. ไปที่แท็บ **Settings** → เมนูซ้ายเลือก **Pages**
4. ตรง **Branch** เลือก `main` และ `/ (root)` → กด **Save**
5. รอประมาณ 1–2 นาที จะได้ลิงก์แอป เช่น `https://ชื่อผู้ใช้ของคุณ.github.io/queuework/`

## วิธีติดตั้งเป็นแอปบน iPhone
1. เปิดลิงก์ GitHub Pages ด้วย **Safari** บน iPhone
2. กดปุ่ม **แชร์ (Share)** ด้านล่าง
3. เลือก **เพิ่มไปยังหน้าจอโฮม (Add to Home Screen)** → กด **เพิ่ม (Add)**
4. เปิดใช้งานจากไอคอน **คิวงาน** บนหน้าจอได้เลย (เต็มจอ ไม่มีแถบ Safari)

> หมายเหตุ: ข้อมูลถูกเก็บใน `localStorage` ของเครื่องนั้นๆ หากต้องการย้ายเครื่องระหว่างคอมกับ iPhone ให้ใช้เมนู **ตั้งค่า → สำรอง JSON / นำเข้า JSON**
