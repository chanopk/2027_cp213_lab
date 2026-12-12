# CP213 Mobile Programming · Lab (2/2569)

repo นี้ใช้ **ส่งงาน Lab ทุกคาบ** ของวิชา CP213 และเป็นที่รวมลิงก์สไลด์กับโจทย์ Lab ทุกบท

- เรียนวันศุกร์ 13:30–16:30 · อาคาร 19 ห้อง 19-1901 · เริ่ม 8 ม.ค. 2570
- งานทีม (Super App) ทำใน repo แยก ไม่ได้ส่งที่นี่

## เริ่มที่นี่

อ่าน [สไลด์บท 0 · แนะนำรายวิชา](https://claude.ai/artifact/3N5M6i5FnokDbNPAJFFimP)

## สไลด์และโจทย์ Lab

| บท | หัวข้อ | สไลด์ | โจทย์ Lab |
|---|---|---|---|
| 0 | แนะนำรายวิชา | [เปิด](https://claude.ai/artifact/3N5M6i5FnokDbNPAJFFimP) | |
| 1 | Mobile Dev, AI Agent & Git | [เปิด](https://claude.ai/artifact/Q7ducqbGzYb4aCzq4CVkPE) | [lab01](labs/lab01.md) |
| 2 | SDLC: Waterfall → Agile → AI-DLC | [เปิด](https://claude.ai/artifact/GgEne7fcjzanjZuwCDLhw5) | [lab02](labs/lab02.md) |
| 3 | Kotlin Quick Tour & UX/UI Design | [เปิด](https://claude.ai/artifact/GomnS8EqmepNH5WwPv5Xpb) | [lab03](labs/lab03.md) |
| 4 | Trade-off Thinking | [เปิด](https://claude.ai/artifact/Sqa17Lo7vRAT66u5knMA2d) | [lab04](labs/lab04.md) |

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

- ห้าม commit บน `main` หรือ branch ของคนอื่น
- ห้ามลบ branch ของตัวเอง ประวัติการส่งงานอยู่ในนั้น
- ถ้าในแท็บ Changes เห็น `build/`, `.gradle/` หรือ `local.properties` ให้หยุดแล้วแจ้งอาจารย์ (`.gitignore` ควรกันไว้ให้แล้ว)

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
