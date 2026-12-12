# Lab 10 — Data, Network & Offline-first

เวลา ~50 นาที (4 ข้อ ข้อละ 10–15 นาที) · งานเดี่ยว · ส่งโฟลเดอร์ `lab10/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

ทุกข้อให้ AI (Gemini ใน Android Studio หรือ agent ที่ใช้ตั้งแต่บท 1) เขียนโค้ดได้ แต่ต้อง **รันจริงแล้วเก็บหลักฐาน** · ไม่ต้องสร้าง Firebase project เอง

## ตั้งต้น

- โปรเจ็ค Compose เปล่า 1 ตัว (หรือแอปจากบทก่อน)
- API สาธารณะที่ไม่ต้องใช้ key เช่น [PokeAPI](https://pokeapi.co/) หรือ API ตัวอื่นตามที่อาจารย์แจ้งในคาบ
- เวอร์ชันของ Room ที่ใช้ใน lab: ตามที่อาจารย์แจ้งในคาบ

## ข้อ 1 · DataStore: ค่าตั้งค่าไม่หายเมื่อปิดแอป

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สั่ง AI:
   ```text
   เพิ่ม Preferences DataStore เก็บค่า darkMode: Boolean และ nickname: String
   มีหน้าตั้งค่าที่มี Switch + TextField อ่านค่าเป็น Flow แล้ว collectAsState ใน Compose
   ```
2. ตรวจโค้ดที่ได้: ต้องเป็น `DataStore<Preferences>` (ไม่ใช่ `SharedPreferences`) และเขียนค่าด้วย `edit { }`
3. รันแอป → เปิด dark mode + พิมพ์ชื่อเล่น → **Force stop** (Settings › Apps) หรือปัดแอปทิ้ง → เปิดใหม่

**ผลลัพธ์ที่ต้องได้**

- screenshot ก่อนปิด/หลังเปิดใหม่ (`images/01-before.png`, `images/01-after.png`) ค่าทั้ง 2 ยังอยู่
- README ส่วน `## 1. DataStore` ชี้บรรทัดที่อ่านค่า (Flow) และบรรทัดที่เขียนค่า (`edit`)

> [!TIP]
> ถ้าเห็น `getSharedPreferences(...)` หรือ `.apply()` ในโค้ดที่ AI ให้มา แปลว่าเป็นแบบเก่า ให้สั่ง AI เปลี่ยนเป็น DataStore

## ข้อ 2 · ดึง API ด้วย Retrofit แล้ว cache ลง Room

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง AI ด้วย prompt offline-first นี้: Retrofit ดึงรายการ 20 ชิ้น → บันทึกลง Room → หน้าจอ **อ่านจาก Room ผ่าน Flow เท่านั้น** (ไม่อ่านจาก API ตรง)
   ```text
   สร้าง feature รายการ Pokemon แบบ offline-first ด้วย Kotlin + Compose
   - Retrofit ดึง https://pokeapi.co/api/v2/pokemon?limit=20
   - Room เก็บ (id, name, updatedAt) เป็น single source of truth
   - Repository: observeItems() คืน Flow จาก Room, refresh() ดึง API แล้ว upsert ลง Room
   - ViewModel ใช้ StateFlow · UI อ่านจาก ViewModel เท่านั้น ห้ามเรียก API จาก UI
   - สถานะ: Loading / Empty / Error (ออฟไลน์ แสดงข้อมูลเก่า + เวลาอัปเดตล่าสุด + ปุ่มลองใหม่) / Success
   ```
   ถ้าอาจารย์ให้ใช้ API ตัวอื่น เปลี่ยน URL และชื่อข้อมูลใน prompt ให้ตรง
2. ตรวจโค้ด หา 3 ส่วนนี้ให้เจอ:
   - `@Entity` + `@Dao` (Room)
   - `interface` ที่มี `@GET` (Retrofit)
   - Repository ที่ "ดึง API แล้ว insert ลง Room"
3. รันแอปตอนมีเน็ต ให้รายการขึ้นครบ

**ผลลัพธ์ที่ต้องได้**

- screenshot รายการ (`images/02-online.png`)
- README ส่วน `## 2. Room + Retrofit` บอกชื่อไฟล์/คลาสของ 3 ส่วนข้างบน + 1 ประโยคว่า "หน้าจออ่านข้อมูลจากไหน"

> [!TIP]
> AI มักให้ UI รอผล API ตรง ๆ แล้วค่อยแสดง ซึ่งผิดหลัก single source of truth ถ้าเจอให้สั่งแก้ให้หน้าจออ่านจาก Room

## ข้อ 3 · ปิดเน็ตแล้วแอปยังใช้ได้

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. เปิด **Airplane mode** บน emulator/เครื่อง → ปิดแอปแล้วเปิดใหม่
2. ต้องยังเห็นรายการเดิม (จาก Room) · ถ้าไม่เห็น ให้ AI แก้จนเห็น
3. สั่ง AI เพิ่ม: ตอน refresh ไม่สำเร็จ แสดงข้อความภาษาคน เช่น "ออฟไลน์ · แสดงข้อมูลล่าสุดเมื่อ 10:42" + ปุ่ม "ลองใหม่" (ไม่ crash ไม่ขึ้นจอว่าง)
4. ปิด Airplane mode → กด "ลองใหม่" → ข้อมูลอัปเดต

**ผลลัพธ์ที่ต้องได้**

- screenshot ตอนออฟไลน์ที่ยังเห็นรายการ + ข้อความออฟไลน์ (`images/03-offline.png`) และหลังกดลองใหม่ (`images/03-back-online.png`)
- README ส่วน `## 3. Offline` ตอบ 1 บรรทัดว่าข้อมูลที่เห็นตอนออฟไลน์ "เก่า" ได้นานแค่ไหนก่อนจะเป็นปัญหาสำหรับแอปนี้

## ข้อ 4 · ปุ่มส่งที่กดซ้ำแล้วไม่เกิดรายการซ้ำ (Idempotency)

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. เพิ่มปุ่ม "บันทึกรายการโปรด" (หรือ "ส่งความเห็น") ที่ insert ลงตารางใน Room
2. ทดลองก่อนแก้: **กดรัว 5 ครั้ง** → นับว่าได้กี่แถว (เปิดดูใน App Inspection › Database Inspector ของ Android Studio)
3. สั่ง AI แก้ด้วย 2 ชั้น:
   - ฝั่ง UI: ปิดปุ่มระหว่างกำลังส่ง (`enabled = !isSending`)
   - ฝั่งข้อมูล: สร้าง **id ฝั่ง client** (UUID) ครั้งเดียวต่อ "การกดส่ง 1 เรื่อง" เป็น primary key + `OnConflictStrategy.IGNORE` (หรือ `REPLACE`) → ยิงซ้ำด้วย id เดิมแล้วไม่เพิ่มแถว
4. กดรัว 5 ครั้งอีกรอบ → นับใหม่

แนวคิดเบื้องหลัง (idempotency key): client สร้าง id ไม่ซ้ำ **ครั้งเดียวต่อ 1 การกระทำ** แล้วส่ง id เดิมไปทุกครั้งที่ retry · server เห็น id เดิมก็คืนผลเดิม ไม่สร้างรายการใหม่

**ผลลัพธ์ที่ต้องได้**

- screenshot Database Inspector ก่อนแก้ (> 1 แถว ถ้าเกิดซ้ำ) และหลังแก้ (1 แถว) (`images/04-before.png`, `images/04-after.png`)
- README ส่วน `## 4. Idempotency` อธิบาย 1–2 บรรทัดว่าถ้าส่งขึ้น server จริง id เดียวกันนี้ช่วยอะไรเมื่อเน็ตหลุดแล้ว retry

## เสริม (ไม่บังคับ) · เรียก Gemini ผ่าน Firebase AI Logic

ใช้ Firebase project ของอาจารย์ · ไฟล์ `google-services.json` อาจารย์เป็นคนแจกให้ นิสิตไม่ต้องสร้าง project เอง · ชื่อ model ของ Gemini ที่ใช้: ตามที่อาจารย์แจ้งในคาบ

- ให้ AI เพิ่มปุ่ม "สรุปด้วย AI" ที่ส่งรายการจากข้อ 2 ไปให้ Gemini ผ่าน Firebase AI Logic แล้วแสดงผล 3 บรรทัด
- ลองกดตอนออฟไลน์ → แอปต้องบอกว่า "ต้องใช้เน็ต" ไม่ crash · ใส่ผลลง README ส่วน `## เสริม`

## ส่งงาน · `lab10/` บน branch รหัสนิสิต

```text
lab10/
├── README.md        # ส่วน 1–4 (+ เสริม) + คำตอบคำถาม Trade-off ท้าย lab + prompt หลักที่ใช้
└── images/          # 01-before/after, 02-online, 03-offline, 03-back-online, 04-before/after
```

- โค้ดแอปอยู่ในโปรเจ็คตามปกติ
- commit แล้ว push ตาม [วิธีส่งงาน](../README.md#วิธีส่งงาน)

> [!WARNING]
> ห้าม commit API key และไฟล์ `google-services.json` ที่อาจารย์แจก (ใส่ไว้ใน `.gitignore`)

## คำถาม Trade-off (ตอบใน README)

1. แอปของ lab นี้ ควรให้ความสำคัญกับ **ข้อมูลสดใหม่** หรือ **เร็วและใช้ได้แม้ไม่มีเน็ต** มากกว่ากัน เพราะอะไร
2. ข้อมูล 1 อย่างในแอป Super App ของ squad ตัวเอง ควรเก็บ **local** หรือ **remote** (หรือทั้งคู่) ตอบพร้อมเกณฑ์ 1 ข้อ
