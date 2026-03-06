# Unlock TaxManager

> สร้างหนังสือรับรองการหักภาษี ณ ที่จ่าย (ใบ 50 ทวิ) ออนไลน์ — ฟรี ไม่ต้องติดตั้ง ทำงานบนเบราว์เซอร์

## Features

- **Live Preview** — กรอกข้อมูลฝั่งซ้าย เห็นใบ 50 ทวิ อัปเดตทันทีฝั่งขวา
- **ฟอร์มตามแบบราชการ** — รูปแบบตรงตามกรมสรรพากร พร้อม Tax ID แบบช่องตัวเลข, Checkbox ภ.ง.ด., ตารางเงินได้ 6 ประเภท
- **บันทึกบริษัทผู้จ่ายเงิน** — เก็บข้อมูลบริษัท (ชื่อ, เลขภาษี, ที่อยู่, ชื่อผู้ลงนาม, ตราปั๊ม) ใน localStorage โหลดใช้ซ้ำได้
- **ตราปั๊มบริษัท** — อัปโหลดรูปตราปั๊ม แสดงในใบ 50 ทวิ ติดไปใน PDF
- **คำนวณภาษีอัตโนมัติ** — เลือกประเภทเงินได้ → อัตราภาษีเปลี่ยนอัตโนมัติ → คำนวณภาษีหัก + ยอดสุทธิ
- **แปลงตัวเลขเป็นตัวอักษรไทย** — เช่น "หนึ่งร้อยเก้าสิบแปดบาทเจ็ดสิบสองสตางค์"
- **วันที่ พ.ศ.** — แปลง ค.ศ. เป็น พ.ศ. อัตโนมัติ
- **Print / Save PDF** — ใช้ระบบ Print ของเบราว์เซอร์ ได้ PDF คุณภาพสูง (vector text)
- **ทำงานออฟไลน์** — ไม่ส่งข้อมูลออกจากเครื่อง

## Demo

เปิดใช้งานได้ทันที: **[Unlock TaxManager](https://aiunlocked.github.io/tax-w/)**

## Installation

### วิธีที่ 1: เปิดไฟล์ตรง (แนะนำ)

ไม่ต้องติดตั้งอะไร แค่ดาวน์โหลดและเปิดในเบราว์เซอร์:

```bash
git clone https://github.com/aiunlocked/tax-w.git
cd tax-w
open index.html
```

### วิธีที่ 2: ใช้ Local Server (ถ้าต้องการ)

```bash
# Python
python3 -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

แล้วเปิด `http://localhost:8000`

### วิธีที่ 3: GitHub Pages

Fork repo นี้ แล้วเปิด GitHub Pages จาก branch `main` จะได้ URL สำหรับใช้งานออนไลน์

## Usage

1. **กรอกข้อมูลผู้จ่ายเงิน** — ชื่อ, เลขภาษี, สาขา, ที่อยู่ (กด 🔖 เพื่อบันทึกไว้ใช้ซ้ำ)
2. **กรอกข้อมูลผู้รับเงิน** — ชื่อ, เลขภาษี, ประเภท, ที่อยู่
3. **กรอกรายละเอียดการจ่าย** — ภ.ง.ด., วันที่, ประเภทเงินได้, จำนวนเงิน
4. **อัปโหลดตราปั๊ม** (ถ้ามี) — PNG โปร่งใสแนะนำ
5. **ตรวจสอบ Preview** ทางขวา
6. **กด Print / Save PDF**

อ่านคู่มือฉบับเต็มได้ที่หน้า [คู่มือใช้งาน](guide.html)

## Tech Stack

- HTML + Tailwind CSS (CDN)
- Vanilla JavaScript
- Google Fonts: Inter, Sarabun
- ไม่มี build step, ไม่มี dependencies, ไม่มี backend

## Credits

สร้างโดย **AI Unlocked**

- 🌐 เว็บไซต์: [aiunlockinnovations.com](https://www.aiunlockinnovations.com/)
- 📚 คอร์สออนไลน์: [aiunlock.co](https://aiunlock.co/)
- 📘 เพจ Facebook: [AI Unlocked VIP](https://www.facebook.com/aiunlockedvip)
- 📺 ช่อง YouTube สอน AI: [AIUnlocked168](https://www.youtube.com/@AIUnlocked168)

## License

MIT
