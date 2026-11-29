# okayokay101.github.io

เว็บไซต์พอร์ตโฟลิโอส่วนตัวของ ธณาเทพ พรมที (`@OkayOkay101`) สำหรับรวมผลงานซอฟต์แวร์บน GitHub และคลิปวิดีโอบน YouTube เผยแพร่ผ่าน [GitHub Pages](https://okayokay101.github.io/)

[English](README.md) | [ภาษาไทย](README_TH.md)

## คุณสมบัติ

- **ดีไซน์โทน Paper/Ink อ่านง่าย:** ธีมสว่าง (`#FAF9F6` / `#0F172A`) ใช้ขนาดตัวอักษรหลัก `16px` และระยะห่างบรรทัด `1.7` เพื่อให้อ่านสบายตา
- **คลังผลงาน GitHub:** ดึงข้อมูลอัปเดตผ่าน [GitHub REST API](https://api.github.com/users/OkayOkay101/repos) พร้อมข้อมูลสำรองในตัว กรองตามหมวดหมู่ และค้นหาได้ทันที
- **ส่วนแสดงผลงาน YouTube:** แยกส่วนอิสระสำหรับช่อง [OkayOkay101-Dev](https://www.youtube.com/@OkayOkay101-Dev) พร้อมภาพปกและ Modal เล่นวิดีโอในหน้าเว็บ (`youtube-nocookie.com`)
- **การใช้งานและการเข้าถึง:** สลับภาษา TH/EN ได้ทันที ค้นหาด่วนด้วย `⌘K` / `Ctrl+K` รองรับเมนูมือถือ และโฟกัสด้วยคีย์บอร์ด

## เทคโนโลยีที่ใช้

- **ส่วนหน้าเว็บ:** Static HTML5 และ JavaScript (`index.html`)
- **สไตล์และไอคอน:** [Tailwind CSS](https://cdn.tailwindcss.com/3.4.17) (`3.4.17` ผ่าน CDN) และ [Lucide Icons](https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js) (`0.460.0` ผ่าน CDN)
- **ฟอนต์:** `Noto Sans Thai`, `Inter` และ `JetBrains Mono` จาก Google Fonts
- **โฮสติ้ง:** GitHub Pages

## โครงสร้างโปรเจกต์

| เส้นทาง | หน้าที่ |
|---|---|
| [index.html](index.html) | หน้าเว็บพอร์ตโฟลิโอหลัก (HTML, CSS และสคริปต์ในไฟล์เดียว) |
| [somedude.jpg](somedude.jpg) | รูปโปรไฟล์ |
| [favicon.ico](favicon.ico) | ไอคอนเว็บไซต์รูปแบบ ICO |
| [favicon.svg](favicon.svg) | ไอคอนเว็บไซต์รูปแบบ SVG |
| [LICENSE](LICENSE) | สัญญาอนุญาต MIT License |
| [.gitattributes](.gitattributes) | ค่ากำหนด Git attributes |

## การติดตั้งและใช้งาน

ไม่ต้องติดตั้งแพ็กเกจหรือสั่ง build สามารถเข้าชมได้ที่ [หน้าเว็บจริง](https://okayokay101.github.io/) หรือรันเซิร์ฟเวอร์จำลองบนเครื่องด้วยคำสั่ง:

```bash
python -m http.server 8000
```

จากนั้นเปิด [localhost:8000](http://localhost:8000/) ในเบราว์เซอร์

## สัญญาอนุญาต

เผยแพร่ภายใต้สัญญาอนุญาต [MIT License](LICENSE)
