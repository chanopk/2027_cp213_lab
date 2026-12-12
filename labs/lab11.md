# Lab 11 — Hardware Explorer + AI

เวลา ~55 นาที (4 ข้อ ข้อละ 10–15 นาที) · งานเดี่ยว · ส่งโฟลเดอร์ `lab11/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

ทุกข้อให้ AI (Gemini ใน Android Studio หรือ agent ที่ใช้ตั้งแต่บท 1) เขียนโค้ดได้ แต่ต้อง **รันจริงแล้วเก็บหลักฐาน** · ข้อ 1–3 รันบน **Emulator** ได้ · ข้อ 4 ขั้นที่ 3 เป็นส่วนเสริม (ต้องใช้เครื่องที่รองรับ on-device AI)

## ตั้งต้น

- โปรเจ็ค Compose เปล่า 1 ตัว (หรือแอปจากบทก่อน)
- ไฟล์ `google-services.json` ของวิชา อาจารย์เป็นคนแจกให้ (ใช้ในข้อ 4) · ห้าม commit ไฟล์นี้

## ข้อ 1 · Photo Picker: เลือกรูปแล้วแสดง โดยไม่ขอ permission

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สั่ง AI:
   ```text
   เพิ่มปุ่ม "เลือกรูป" ใช้ Photo Picker (ActivityResultContracts.PickVisualMedia, ImageOnly)
   เก็บ Uri ใน state แล้วแสดงรูปด้วย Coil AsyncImage ห้ามขอ storage permission
   ```
2. ตรวจโค้ด: `AndroidManifest.xml` ต้อง **ไม่มี** `READ_EXTERNAL_STORAGE` / `READ_MEDIA_IMAGES` · ถ้า AI ใส่มา ลบออกแล้วรันใหม่
3. ลากรูปจากคอมใส่ Emulator (drag & drop) → กด "เลือกรูป" → เลือก → รูปขึ้นบนจอ · ลองกดยกเลิกแล้วแอปต้องไม่ crash

**ผลลัพธ์ที่ต้องได้**

- screenshot หน้าจอ Photo Picker (`images/01-picker.png`) และรูปที่แสดงในแอป (`images/01-shown.png`)
- README ส่วน `## 1. Photo Picker` แปะบรรทัด `<uses-permission>` ทั้งหมดใน Manifest (หรือเขียนว่า "ไม่มี storage permission") + 1 ประโยคว่าทำไมไม่ต้องขอ

## ข้อ 2 · Permission ครบ 3 กรณี: อนุญาต / ปฏิเสธ / ปฏิเสธถาวร

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. คัดผัง flow ด้านล่างใส่ prompt แล้วสั่ง AI (ได้สิทธิ์แล้วแค่แสดงข้อความ "พร้อมใช้กล้อง" ก็พอ):
   ```text
   เพิ่มปุ่ม "เปิดกล้อง" ที่ขอ permission CAMERA ตามผังนี้
   ทุกกรณีต้องมีข้อความบนจอบอกสถานะ:
   อนุญาต / ปฏิเสธ (มีทางอื่นให้ทำ) / ปฏิเสธถาวร (บอกว่าเปิดได้ที่ Settings เมื่อผู้ใช้กดเอง)
   ```
   ผัง flow ขอ permission (ใช้เป็น spec ให้ AI):
   ```text
   ผู้ใช้กดใช้ฟีเจอร์ (เช่น "สแกน QR")
           │
           ▼
   [1] checkSelfPermission(CAMERA) ──── GRANTED ─────────────► ใช้ฟีเจอร์ได้เลย ✅
           │ DENIED
           ▼
   [2] shouldShowRequestPermissionRationale()?
           │ true  → แสดง UI อธิบาย "ใช้กล้องเพื่อสแกน QR เท่านั้น" [ตกลง] [ไม่ใช่ตอนนี้]
           │ false → (ครั้งแรก หรือ ปฏิเสธถาวรแล้ว) ไปขั้น 3
           ▼
   [3] launcher.launch(CAMERA) ── dialog ของระบบ
           │
           ├── อนุญาต (Granted) ──────────────────────────────► ใช้ฟีเจอร์ ✅
           │
           ├── ปฏิเสธ (Denied) ──► ลดความสามารถอย่างนุ่มนวล
           │                       เช่น "พิมพ์รหัสเองแทน" · แอปไม่พัง ไม่ถามรัว
           │
           └── ปฏิเสธถาวร (Deny เกิน 1 ครั้ง → ระบบไม่เด้ง dialog อีก)
                   ──► ทำงานแบบไม่มีฟีเจอร์นี้ · ถ้าผู้ใช้กดใช้ฟีเจอร์นี้เองอีก
                       บอกว่าเปิดได้ที่ Settings ของแอป (ห้ามตื๊อ/เด้งพาไปเอง)
   ```
2. รันแล้วทดสอบให้ครบ:
   - กด **Allow** → เห็นข้อความอนุญาต
   - ล้างสิทธิ์ (Settings › Apps › Permissions) → กด **Don't allow** → เห็นข้อความปฏิเสธ
   - กดปุ่มอีกครั้งแล้ว **Don't allow** อีก → ครั้งถัดไป dialog ไม่เด้ง แอปแสดงข้อความปฏิเสธถาวร
3. ตรวจโค้ด หา 3 จุดนี้:
   - บรรทัด `checkSelfPermission`
   - บรรทัด `shouldShowRequestPermissionRationale`
   - callback ที่มีทั้งทาง granted และ denied

**ผลลัพธ์ที่ต้องได้**

- screenshot 3 ภาพ (`images/02-granted.png`, `images/02-denied.png`, `images/02-permanent.png`)
- README ส่วน `## 2. Permission` ชี้ชื่อไฟล์ + บรรทัดของ 3 จุดในขั้น 3

> [!TIP]
> อยากรีเซ็ตสถานะปฏิเสธถาวรบน Emulator เพื่อทดสอบใหม่: Settings › Apps › แอปของเรา › Permissions หรือรัน `adb shell pm clear-permission-flags <package> <permission> user-set user-fixed`

## ข้อ 3 · อ่าน accelerometer ผ่าน ViewModel แล้วแสดงบนจอ

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง AI:
   ```text
   อ่าน accelerometer ด้วย callbackFlow (unregister ใน awaitClose, SENSOR_DELAY_UI)
   → ViewModel ถือ StateFlow ของค่า x, y, z
   → หน้าจอ Compose ใช้ collectAsStateWithLifecycle แสดงตัวเลข 2 ตำแหน่ง
   ถ้าเครื่องไม่มี sensor ให้แสดง "เครื่องนี้ไม่มี accelerometer"
   ```
   โครงที่ต้องได้ (sensor เป็นแค่ "แหล่งข้อมูล" อีกแหล่ง):
   ```text
   Sensor (hardware) ──callbackFlow──► Repository / SensorSource
                                           │ Flow<Accel>
                                           ▼
                                      ViewModel ── StateFlow<UiState> ──► Compose (collectAsStateWithLifecycle)
   ```
2. รันบน Emulator → เปิด **Extended controls › Virtual sensors** แล้วหมุน/เอียงเครื่อง → ตัวเลขบนจอต้องเปลี่ยน
3. ตรวจโค้ด: หน้าจอ **ไม่ได้** เรียก `registerListener` เอง · มี `unregisterListener` อยู่ใน `awaitClose`

**ผลลัพธ์ที่ต้องได้**

- screenshot ตัวเลขก่อน/หลังเอียงเครื่อง (`images/03-before.png`, `images/03-after.png`)
- README ส่วน `## 3. Sensor` บอกชื่อคลาส ViewModel + บรรทัดที่ unregister + 1 ประโยคว่าถ้าไม่ unregister จะเกิดอะไร

## ข้อ 4 · AI สรุปข้อความ 1 ครั้ง (Firebase AI Logic) · เสริม: on-device

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. ใส่ `google-services.json` ของวิชาที่อาจารย์แจก แล้วสั่ง AI (ชื่อ model ของ Gemini: ตามที่อาจารย์แจ้งในคาบ):
   ```text
   เพิ่มช่องพิมพ์ข้อความ + ปุ่ม "สรุป" เรียก Gemini ผ่าน Firebase AI Logic
   (Firebase.ai(backend = GenerativeBackend.googleAI())) ให้สรุปใน 2 บรรทัด แสดงผลใต้ปุ่ม
   มีสถานะ Loading และ Error ภาษาคนเมื่อไม่มีเน็ต
   ```
2. วางข้อความยาว ~1 ย่อหน้า (เช่น ประกาศของคณะ) → กดสรุป **1 ครั้ง** → ผลขึ้นบนจอ · เปิด Airplane mode แล้วกดอีกครั้ง → ต้องเห็นข้อความ error ไม่ crash
3. **(เสริม · เครื่องจริงที่อยู่ในรายชื่อ Device support เท่านั้น)** สั่ง AI ทำปุ่มที่ 2 ใช้ ML Kit GenAI Summarization: เรียก `checkFeatureStatus()` ก่อน ถ้าไม่รองรับให้แสดง "เครื่องนี้ไม่รองรับ on-device" แล้วใช้ปุ่ม cloud แทน (ข้อความภาษาอังกฤษ เพราะยังไม่รองรับไทย) · รายชื่อเครื่องดูที่ [ML Kit GenAI › Device support](https://developers.google.com/ml-kit/genai)

**ผลลัพธ์ที่ต้องได้**

- screenshot ผลสรุป (`images/04-summary.png`) และตอนออฟไลน์ (`images/04-offline.png`)
- README ส่วน `## 4. AI` แปะ prompt ที่แอปส่งให้ Gemini + เวลาที่รอผลโดยประมาณ (วินาที)
- ถ้าทำข้อเสริม: ผลของ `checkFeatureStatus()` บนเครื่องที่ลอง

## ส่งงาน · `lab11/` บน branch รหัสนิสิต

```text
lab11/
├── README.md     # ส่วน 1–4 + คำตอบคำถาม Trade-off ท้าย lab
└── images/       # screenshot ตามแต่ละข้อ
```

commit แล้ว push ตาม [วิธีส่งงาน](../README.md#วิธีส่งงาน)

> [!WARNING]
> **ห้าม commit** `google-services.json` หรือ key ใด ๆ (ใส่ไว้ใน `.gitignore`)

## คำถาม Trade-off (ตอบใน README)

ฟีเจอร์ "สรุปข้อความ" ในข้อ 4 ถ้าเป็นแอปจริงที่ผู้ใช้ส่วนใหญ่ใช้เครื่องราคากลาง ควรใช้ **on-device AI** หรือ **cloud AI (Firebase AI Logic)**? ชั่งอย่างน้อย 2 แกนจากตารางด้านล่าง (privacy / ความเร็ว / ค่าใช้จ่าย / รองรับกี่เครื่อง) และบอกว่าถ้าข้อความเป็นข้อมูลส่วนตัว คำตอบเปลี่ยนไหม

| แกน | on-device (Gemini Nano / Foundation Models) | cloud (Firebase AI Logic) |
|---|---|---|
| Privacy | ข้อมูลไม่ออกจากเครื่อง | ส่งข้อมูลไป server ต้องแจ้งผู้ใช้ |
| ความเร็ว | ไม่มี network delay แต่โมเดลเล็ก | ต้องรอเน็ต แต่โมเดลใหญ่ เก่งกว่า |
| ค่าใช้จ่าย | ฟรี (ใช้แบต/เครื่องผู้ใช้) | ฟรีถึงโควต้า แล้วจ่ายตามใช้ · ต้องกันการใช้ผิด (App Check) |
| รองรับกี่เครื่อง | เฉพาะรุ่นที่อยู่ในรายชื่อ · ภาษาไทยยังจำกัด | ทุกเครื่องที่มีเน็ต |
| ออฟไลน์ | ได้ | ไม่ได้ |
