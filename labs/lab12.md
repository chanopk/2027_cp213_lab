# Lab 12 — พร้อม release

เวลา ~50 นาที (4 ข้อ ข้อละ 10–15 นาที) · งานเดี่ยว · ส่งโฟลเดอร์ `lab12/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

ทุกข้อให้ AI (Gemini ใน Android Studio หรือ agent ที่ใช้ตั้งแต่บท 1) ช่วยได้ แต่ต้อง **รันจริงแล้วเก็บหลักฐาน** · ทุกข้อทำบน Emulator / เครื่องตัวเองได้

## ตั้งต้น

โปรเจ็ค Lab 12 ที่อาจารย์แจก ซึ่งมี

- `PriceCalculator` / ViewModel ตัวเล็ก 1 ตัว
- workflow `.github/workflows/android-ci.yml` ที่รันผ่านแล้ว
- API key ปลอมที่ **hardcode ไว้ในโค้ดโดยตั้งใจ**

หรือใช้แอปจากบทก่อนของตัวเองก็ได้

## ข้อ 1 · ย้าย API key ไป `local.properties`

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. หา key ที่ hardcode ในโค้ด (ค้นคำว่า `API_KEY` หรือ `key`)
2. สั่ง AI:
   ```text
   ย้ายค่า API key นี้ไปไว้ใน local.properties ชื่อ WEATHER_API_KEY
   แล้วให้โค้ดอ่านผ่าน BuildConfig.WEATHER_API_KEY
   (ใช้ Secrets Gradle Plugin หรือ buildConfigField) ห้ามเหลือค่า key ในไฟล์ .kt
   ```
3. Sync Gradle → รันแอป → ทำงานได้เหมือนเดิม · ตรวจ `git status` ว่า `local.properties` **ไม่** ขึ้นเป็นไฟล์ที่จะ commit

**ผลลัพธ์ที่ต้องได้**

README ส่วน `## 1. Secret` แปะ

1. บรรทัดโค้ดที่อ่าน `BuildConfig.WEATHER_API_KEY`
2. ผล `git status` ที่ไม่มี `local.properties`
3. 1 ประโยคว่าทำไม key นี้ยัง "ไม่ปลอดภัย 100%" แม้ไม่อยู่ใน git

> [!WARNING]
> ค่า key จริงต้อง **ไม่อยู่** ใน `lab12/` (ทั้งใน README และ screenshot)

## ข้อ 2 · ให้ AI เขียน unit test แล้วพิสูจน์ว่ามันจับบั๊กได้

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. คลิกขวาที่คลาส `PriceCalculator` (หรือคลาส logic ของตัวเอง) › **AI › Generate Unit Tests** (หรือสั่งใน Agent) ให้ได้อย่างน้อย 3 test ใน `src/test` (กรณีปกติ + ขอบ เช่น ติดลบ, 0, 100%)
2. รัน test (ปุ่ม Run ข้าง class) → **เขียวทั้งหมด**
3. **แกล้งทำโค้ดพัง 1 จุด** (เช่น เปลี่ยน `-` เป็น `+`) แล้วรันใหม่ → ต้องมีอย่างน้อย 1 test **แดง** → คืนโค้ดเดิม

**ผลลัพธ์ที่ต้องได้**

- screenshot ผล test เขียว (`images/02-green.png`) และแดงตอนแกล้งพัง (`images/02-red.png`)
- README ส่วน `## 2. Unit test` บอกชื่อ test ทุกตัว + 1 บรรทัดต่อตัวว่า "ถ้าโค้ดผิดแบบไหน test นี้จะแดง" · ถ้ามี test ที่ไม่มีวันแดง ให้ชี้ออกมา

## ข้อ 3 · รัน lint แล้วแก้ 1 ข้อ

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. รัน `./gradlew lint` (Windows: `gradlew lint`) หรือ Code › Inspect Code
2. เปิด `app/build/reports/lint-results-debug.html` → แคปหน้าสรุป
3. เลือก warning 1 ข้อ (เช่น รูปไม่มี `contentDescription`, hardcoded text) ให้ AI อธิบายว่าทำไมเตือน แล้วแก้ (**ห้ามแก้ด้วย `@SuppressLint`**) → รัน lint ใหม่ จำนวน warning ต้องลดลง

**ผลลัพธ์ที่ต้องได้**

- screenshot รายงาน lint ก่อนแก้ (`images/03-lint-before.png`) และหลังแก้ (`images/03-lint-after.png`)
- README ส่วน `## 3. Lint` บอกชื่อ issue (id ของ lint), สาเหตุ 1 ประโยค, และไฟล์/บรรทัดที่แก้

## ข้อ 4 · build APK debug และให้ CI เขียว

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. Build › Build App Bundle(s) / APK(s) › **Build APK(s)** → หาไฟล์ `app-debug.apk` (`app/build/outputs/apk/debug/`) → ติดตั้งบน Emulator (ลากไฟล์ใส่) แล้วเปิดได้
2. ใช้ workflow `android-ci.yml` ที่อาจารย์เตรียม **ไม่ต้องเขียนเอง**: ใส่ `WEATHER_API_KEY` เป็น secret ที่ GitHub › Settings › Secrets and variables › Actions (ใส่ที่ repo ไหน และขั้นตอนละเอียด: ตามที่อาจารย์แจ้งในคาบ)
3. push งานข้อ 1–3 ขึ้น branch รหัสนิสิต → เปิดแท็บ **Actions** → รอจน job **เขียว** (ถ้าแดง เปิด log ดูขั้นที่ล้ม แปะให้ AI ช่วย แล้ว push ใหม่)

**ผลลัพธ์ที่ต้องได้**

- screenshot แอปที่ติดตั้งจาก APK (`images/04-apk.png`) และหน้า Actions ที่เขียว (`images/04-ci-green.png`)
- README ส่วน `## 4. Build + CI` แปะลิงก์ run ของ GitHub Actions + บอกว่า workflow รันคำสั่ง gradle อะไรบ้าง (อ่านจากไฟล์ yml)
- ถ้าเคยแดง: บอกขั้นที่ล้มและสาเหตุ

> [!TIP]
> อ่านไฟล์ yml ให้ออก 4 ส่วน: **on** (เมื่อไหร่รัน) · **runs-on** (เครื่องอะไร) · **steps** (ทำอะไรตามลำดับ) · **artifact** (เก็บผลไว้ดาวน์โหลด) · secret ของ CI ใส่ที่หน้า Settings ของ repo เท่านั้น ไม่ใส่ในไฟล์ yml

## ส่งงาน · `lab12/` บน branch รหัสนิสิต

```text
lab12/
├── README.md     # ส่วน 1–4 + คำตอบคำถาม Trade-off ท้าย lab
└── images/       # screenshot ตามแต่ละข้อ
```

commit แล้ว push ตาม [วิธีส่งงาน](../README.md#วิธีส่งงาน)

> [!WARNING]
> **ห้าม commit** `local.properties`, `google-services.json`, keystore หรือ key ใด ๆ

## คำถาม Trade-off (ตอบใน README)

เหลือ 1 สัปดาห์ก่อน demo Super App และ squad ของคุณเขียน test ได้แค่ **3 ตัว** จะเลือก test อะไร (ชั้นไหนของ test pyramid, ส่วนไหนของแอป) เพราะอะไร? และถ้า AI เขียน test ให้ได้ไม่จำกัด อะไรคือต้นทุนที่ยังเหลืออยู่?

test pyramid (ย่อ) ไว้ใช้ตอบ:

| ชั้น | ตัวอย่างในแอปเรา | รันที่ | เร็ว / เปราะ | ทำเมื่อไหร่ |
|---|---|---|---|---|
| 1. **unit test** (small) | ฟังก์ชันคำนวณราคา, validate ฟอร์ม, ViewModel เปลี่ยน state ถูกไหม | local (`src/test`) | เร็วมาก · ไม่เปราะ | **เริ่มที่นี่** · logic ที่ผิดแล้วเสียเงิน/ข้อมูล |
| 2. **screenshot test** | หน้าจอ 4 สถานะ (Loading/Empty/Error/Success) หน้าตาไม่เพี้ยน | local หรือ Preview | เร็ว · เปราะเมื่อแก้ UI ตั้งใจ (ต้องอัปเดตภาพ) | หน้าจอหลักที่ไม่อยากให้พังโดยไม่รู้ตัว |
| 3. **integration** (medium) | Repository + Room จริง, Navigation | local / instrumented | กลาง | ส่วนที่หลายชิ้นต่อกัน |
| 4. **UI / end-to-end** (big) | "ล็อกอิน → เพิ่มของ → จ่ายเงิน" | emulator / เครื่องจริง | ช้า · เปราะ | flow สำคัญที่สุด 1–3 เส้นเท่านั้น |

หลักเลือก: test ที่ **ถูก + เร็ว + จับบั๊กแพง** ก่อน → ชั้นล่างเยอะ ชั้นบนน้อย · บั๊กที่เคยเจอแล้ว เขียน test กันไว้ 1 ตัว
