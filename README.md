# CP213 Mobile Programming · Lab (2/2569)

repo นี้ใช้ **ส่งงาน Lab ทุกคาบ** ของวิชา CP213 และเป็นที่รวมลิงก์สไลด์กับโจทย์ Lab ทุกบท

- เรียนวันศุกร์ 13:30–16:30 · อาคาร 19 ห้อง 19-1901 · เริ่ม 8 ม.ค. 2570
- งานทีม (Super App) ทำใน repo แยก ไม่ได้ส่งที่นี่

## เริ่มที่นี่

1. อ่าน [สไลด์บท 0 · แนะนำรายวิชา](https://claude.ai/artifact/3N5M6i5FnokDbNPAJFFimP)
2. ทำ [การบ้านก่อนคาบ 1](labs/lab01.md) ให้เสร็จ (ติดตั้ง Android Studio ใช้เวลานาน)
3. ส่ง **username GitHub + รหัสนิสิต** ให้อาจารย์ แล้วกดรับคำเชิญเข้า repo นี้ (คำเชิญหมดอายุใน 7 วัน)

## สไลด์และโจทย์ Lab

| บท | หัวข้อ | สไลด์ | โจทย์ Lab |
|---|---|---|---|
| 0 | แนะนำรายวิชา | [เปิด](https://claude.ai/artifact/3N5M6i5FnokDbNPAJFFimP) | |
| 1 | Mobile Dev, AI Agent & Git | [เปิด](https://claude.ai/artifact/Q7ducqbGzYb4aCzq4CVkPE) | [lab01](labs/lab01.md) |
| 2 | SDLC: Waterfall → Agile → AI-DLC | [เปิด](https://claude.ai/artifact/GgEne7fcjzanjZuwCDLhw5) | [lab02](labs/lab02.md) |
| 3 | Kotlin Quick Tour & UX/UI Design | [เปิด](https://claude.ai/artifact/GomnS8EqmepNH5WwPv5Xpb) | [lab03](labs/lab03.md) |
| 4 | Trade-off Thinking | [เปิด](https://claude.ai/artifact/Sqa17Lo7vRAT66u5knMA2d) | [lab04](labs/lab04.md) |
| 5 | Anatomy of a Mobile App & Declarative UI | [เปิด](https://claude.ai/artifact/8zWXUrYYiaWQs7Ygyn4EiE) | [lab05](labs/lab05.md) |
| 6 | UI Components & Material 3 | [เปิด](https://claude.ai/artifact/EDiVDvvVoQcGue2MtcZAUp) | [lab06](labs/lab06.md) |
| 7 | Lists, Screen Patterns & Pagination | [เปิด](https://claude.ai/artifact/Tobai2J6ZibaSXYH2cBjQw) | [lab07](labs/lab07.md) |
| 8 | Lifecycle & Navigation 3 | [เปิด](https://claude.ai/artifact/4jXdVvKqxzULoCjtFH1jaD) | [lab08](labs/lab08.md) |
| 9 | App Architecture | [เปิด](https://claude.ai/artifact/JZesvyfBgjP9PQ5DHnomzV) | [lab09](labs/lab09.md) |
| 10 | Data, Network & Offline-first | [เปิด](https://claude.ai/artifact/H6XWVBV7mwgc5dW4X2uVYN) | [lab10](labs/lab10.md) |
| 11 | Permission, I/O, Sensors & On-device AI | [เปิด](https://claude.ai/artifact/UxgUQurbTvpAkwKBBtYJVs) | [lab11](labs/lab11.md) |
| 12 | Debug, Test, Security & Deploy | [เปิด](https://claude.ai/artifact/LDd8gYDySJeTnz3SQtXKUn) | [lab12](labs/lab12.md) |
| 13 | Future Trend & Recap | [เปิด](https://claude.ai/artifact/DaMxCQuWp7Uaiw4G5tKFjH) | [lab13](labs/lab13.md) |

หนึ่งบทอาจใช้มากกว่าหนึ่งคาบ อาจารย์จะบอกในคาบว่าวันนี้ทำ Lab ไหน

## วิธีส่งงาน

กติกามีข้อเดียว: **1 คน = 1 branch ตั้งชื่อเป็นรหัสนิสิต** ส่งทุก Lab บน branch ของตัวเอง ไม่ต้องรวมเข้า `main`

```text
main                  ← อาจารย์ดูแล: README, .gitignore, โจทย์ใน labs/
├── 6501234567        ← branch ของนิสิต (แตกจาก main)
│   ├── lab01/
│   │   ├── README.md   # คำตอบ
│   │   ├── images/     # ภาพหน้าจอ
│   │   └── ...         # โค้ดหรือโปรเจ็ค ตามที่โจทย์บอก
│   ├── lab02/
│   └── ...
└── 6501234568
```

### ครั้งแรก (ทำครั้งเดียว)

1. ติดตั้ง [GitHub Desktop](https://desktop.github.com/download/) แล้ว **Sign in to GitHub.com**
2. **File › Clone repository** เลือก repo นี้ แล้วกด **Clone**
3. แถบ **Current branch › New branch** ตั้งชื่อเป็น **รหัสนิสิต** (ตัวเลขล้วน) · Based on: **main** · **Create branch**
4. กด **Publish branch**

ขั้นตอนละเอียดพร้อม checkpoint อยู่ใน [lab01](labs/lab01.md) ส่วน Lab 2

### ทุก Lab

1. เปิด GitHub Desktop ตรวจว่า **Current branch = รหัสตัวเอง**
2. กด **Fetch origin** (ถ้ามีปุ่ม Pull ให้กดด้วย)
3. สร้างโฟลเดอร์ `labNN/` (เช่น `lab03/`) ใส่ไฟล์ตามที่โจทย์กำหนด
4. ดูแท็บ **Changes** ว่ามีแต่ไฟล์ที่ตั้งใจส่ง
5. เขียน Summary เช่น `lab03: answers` แล้วกด **Commit**
6. กด **Push origin** ภายในเวลาคาบ
7. เปิด GitHub เปลี่ยน branch เป็นรหัสตัวเอง ดูว่างานขึ้นแล้ว

ถ้าอาจารย์แก้โจทย์ใน `main` แล้วอยากได้ฉบับใหม่: **Branch › Update from main**

## ข้อห้าม

- ห้าม commit บน `main` หรือ branch ของคนอื่น (`main` ถูกล็อกไว้ push ไม่ได้)
- ห้ามลบ branch ของตัวเอง ประวัติการส่งงานอยู่ในนั้น
- ห้ามส่ง key, password, token, `google-services.json`, `local.properties`, ไฟล์ keystore ขึ้น repo
- ถ้าในแท็บ Changes เห็น `build/`, `.gradle/` หรือ `local.properties` ให้หยุดแล้วแจ้งอาจารย์ (`.gitignore` ควรกันไว้ให้แล้ว)

> [!WARNING]
> key ที่หลุดขึ้น GitHub แล้ว ลบ commit ทิ้งก็ยังอยู่ในประวัติ ต้องยกเลิก key นั้นทันทีแล้วแจ้งอาจารย์

## ใช้ AI ใน Lab

วิชานี้ให้ใช้ AI ช่วยเขียนโค้ดได้เต็มที่ สิ่งที่ตรวจคือ **คุณอธิบายงานของตัวเองได้** ทุก Lab จึงมีส่วนที่ต้องตอบเอง เช่น ชี้บรรทัดโค้ด อธิบายเหตุผล หรือตอบคำถาม Trade-off

- รันให้เห็นผลจริงก่อนส่ง ภาพหน้าจอต้องมาจากเครื่องตัวเอง
- เก็บ prompt ที่ใช้ไว้ใน `README.md` เมื่อโจทย์ขอ
- อ่านโค้ดที่ AI เขียนก่อน commit ทุกครั้ง

## คะแนนของวิชา

| ส่วน | คะแนน |
|---|---|
| สอบกลางภาค | 25 |
| สอบปลายภาค | 25 |
| กิจกรรมในชั้นเรียน (รวม Lab ใน repo นี้) | 10 |
| โครงงานกลุ่ม (1–3 คน) | 30 |
| โครงงานส่วนรวม (Super App) | 10 |
