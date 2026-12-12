# Lab 1 — ติดตั้งเครื่องมือ ทดลองใช้ AI agent และส่งงานด้วย Git

**เวลา:** ในคาบ 13:40–16:00 ทำสลับกับบรรยาย · **ทำ:** เดี่ยว · **ส่ง:** โฟลเดอร์ `lab01/` บน branch รหัสนิสิตใน repo Lab · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

บทนี้มี 2 lab ต่อกัน

| Lab | ทำอะไร | ส่งอะไร |
|---|---|---|
| **Lab 1** | ติดตั้ง ตรวจสอบ และทดลองใช้ Android Studio + Android CLI + Android skills | ภาพหน้าจอ + ผลคำสั่งตาม Checkpoint A–D |
| **Lab 2** | Git: ส่ง Lab ผ่าน branch ของตัวเองด้วย GitHub Desktop | commit งาน Lab 1 บน branch `<รหัสนิสิต>` |

**ลำดับในคาบ (เวลาโดยประมาณ)**

| เวลา | ลงมือทำ |
|---|---|
| 13:40–14:15 | Lab 1 ส่วน A: เปิด Android Studio ให้ Setup Wizard โหลด SDK ค้างไว้ → สร้าง `HelloCP213` → สร้าง emulator → Run |
| 14:15–14:35 | Lab 1 ส่วน A ข้อ 6: ลองถาม Gemini ใน Android Studio |
| 14:35–15:00 | Lab 1 ส่วน B + C: ติดตั้ง Android CLI → ลองคำสั่ง → Android skills |
| 15:05–15:25 | Lab 1 ส่วน D: สั่ง agent สร้าง CounterCP213 |
| 15:25–15:35 | คำถาม Trade-off |
| 15:35–16:00 | Lab 2 ส่วน A–C: GitHub Desktop → clone → branch รหัสนิสิต → commit `lab01/` → push |

> [!TIP]
> งานที่รอนาน (ดาวน์โหลด SDK, Gradle sync, emulator boot) ให้รันค้างไว้ระหว่างฟังบรรยาย

---

## การบ้านก่อนคาบ 1 (บังคับ ไม่งั้นทำไม่ทันในคาบ)

- โน้ตบุ๊ก RAM 8 GB ขึ้นไป (แนะนำ 16 GB) พื้นที่ว่าง 20 GB+
- **ดาวน์โหลดและติดตั้ง Android Studio ให้เสร็จ** (ไฟล์ใหญ่ เน็ตห้องอาจช้า) ถ้าทำได้ให้ผ่าน Setup Wizard โหลด SDK มาก่อนเลย
- บัญชี Google (ใช้กับ Gemini ใน Android Studio) และบัญชี GitHub (ส่ง username ให้อาจารย์ก่อนคาบ เพื่อเชิญเข้า repo Lab)
- ติดตั้ง [GitHub Desktop](https://desktop.github.com/download/)

---

## Lab 1 · ติดตั้ง ตรวจสอบ และทดลองใช้ Android Studio + Android CLI + Android skills

### ส่วน A · Android Studio

1. ติดตั้ง Android Studio จาก [developer.android.com/studio](https://developer.android.com/studio) ใช้ค่าเริ่มต้นทุกขั้น (มี [codelab ทีละขั้น](https://developer.android.com/codelabs/basic-android-kotlin-compose-install-android-studio))
2. เปิดครั้งแรก ให้ Setup Wizard ดาวน์โหลด SDK จนเสร็จ (Windows ถ้ามีแจ้งเตือน adb.exe ให้กด Allow)
3. สร้างโปรเจ็ค **Empty Activity** ชื่อ `HelloCP213` · Minimum SDK ตามค่าเริ่มต้น
4. สร้าง emulator: **Tools › Device Manager › Create virtual device** เลือก Phone
5. กด Run ให้แอปขึ้น "Hello Android!" บน emulator
6. เปิดแผง **Gemini** แล้ว login · ลองถาม 1 คำถามเกี่ยวกับโค้ดในไฟล์ `MainActivity.kt` เช่น "อธิบายไฟล์นี้ทีละส่วน"

✅ **Checkpoint A:** ภาพหน้าจอแอปรันบน emulator + ภาพหน้าจอคำตอบจาก Gemini

### ส่วน B · Android CLI

1. ดาวน์โหลดและติดตั้ง Android CLI จาก [developer.android.com/tools/agents](https://developer.android.com/tools/agents) (เลือกตามระบบปฏิบัติการ)
2. ตรวจว่าติดตั้งแล้ว เปิด terminal ใหม่แล้วรัน:

   ```bash
   android -V        # เห็นเลขเวอร์ชัน = ติดตั้งสำเร็จ
   android update    # อัปเดตเป็นล่าสุด
   android info      # ดูว่าใช้ SDK ตัวไหน (ควรเป็นตัวเดียวกับที่ Android Studio ติดตั้ง)
   ```

   - macOS/Linux เช็คได้อีกทางด้วย `which android`
   - ถ้า `android info` ชี้ SDK ไม่ถูกตัว ใช้ `--sdk=<path>` หรือใส่ไว้ในไฟล์ `.androidrc`
3. ตั้งค่าให้ agent ใช้ได้:

   ```bash
   android init
   ```

4. ลองใช้งานด้วยมือก่อน (ยังไม่ใช้ agent):

   ```bash
   android create --list                                  # ดู template ที่มี
   android create --name="HelloCLI" --output=./hello-cli  # สร้างโปรเจ็ค
   android emulator list                                  # มี emulator จากส่วน A ไหม
   cd hello-cli
   android run :app                                       # build + รันบน emulator
   android docs search "What is Jetpack Compose?"         # ค้นเอกสารทางการ
   ```

✅ **Checkpoint B:** ผลของ `android -V` และ `android info` + ภาพแอป HelloCLI บน emulator

### ส่วน C · Android skills

1. ดู skill ที่มี:

   ```bash
   android skills list
   ```

2. เลือก skill มา 1 ตัว ติดตั้ง แล้วเขียนสั้นๆ ว่า skill นั้นทำอะไร:

   ```bash
   android skills add <skill-name>
   ```

3. เปิดไฟล์ `SKILL.md` ของ skill นั้นอ่านดู → ตอบ: agent จะใช้ skill นี้ **เมื่อไหร่** (ดูจาก `description`)

✅ **Checkpoint C:** รายชื่อ skill ที่ติดตั้ง + คำตอบ 2–3 บรรทัด

### ส่วน D · ทดลองสั่ง agent

ใช้ agent ตัวไหนก็ได้ (Agent Mode ใน Android Studio / Gemini CLI / Claude Code / Codex / Antigravity)

1. ถ้าใช้ agent ภายนอก ติดตั้ง plugin Android CLI ตาม [หน้า agent plugins](https://developer.android.com/tools/agents/android-cli/agent-plugins) หรือใช้ skill จาก `android init`
2. สั่ง agent (ปรับคำได้):

   ```text
   สร้างแอป Android ด้วย Jetpack Compose ชื่อ CounterCP213 มีตัวเลขตรงกลางและปุ่ม + กับ − ห้ามติดลบ แล้ว build และรันบน emulator ให้ดู
   ```

3. สังเกตและจด:
   - agent วางแผนว่าอะไร ใช้คำสั่ง `android` อะไรบ้าง
   - มีตรงไหนที่ agent ถามหรือขออนุญาตเรา
   - ผลที่ได้ตรงกับที่สั่งไหม (ลองกด − ตอนเป็น 0)
4. สั่งแก้ 1 ครั้ง เช่น "เปลี่ยนสีปุ่มตามธีม และเพิ่มปุ่ม reset"

✅ **Checkpoint D:** ภาพแอป CounterCP213 + ตอบ 3 ข้อ:

1. agent ทำอะไรเองได้บ้าง โดยที่เราไม่ต้องทำ
2. เราต้องตรวจหรือแก้อะไรเอง
3. ถ้าไม่มี agent ส่วนไหนจะยากที่สุดสำหรับเรา

### ปัญหาที่น่าจะเจอ

| อาการ | สาเหตุที่เป็นไปได้ | แก้ |
|---|---|---|
| `android: command not found` | ยังไม่อยู่ใน PATH | เปิด terminal ใหม่ / เช็คขั้นตอนติดตั้ง |
| Emulator ช้ามาก / เปิดไม่ขึ้น | RAM น้อย, ไม่ได้เปิด virtualization ใน BIOS | ใช้เครื่องจริงผ่าน USB debugging แทน |
| `android info` เห็น SDK คนละตัว | มี SDK หลายชุดในเครื่อง | ใช้ `--sdk=` หรือ `.androidrc` |
| Gradle sync นาน | ครั้งแรกต้องโหลดเยอะ | รอ / ใช้เน็ตที่เร็วกว่า |

---

## คำถาม Trade-off (ส่งท้ายคาบ)

ตอบสั้นๆ 3–5 บรรทัด ใส่ไว้ใน `lab01/README.md`

> ในยุคที่มี AI ให้ใช้ **การให้ AI เขียนโปรแกรมให้** กับ **การเขียนโปรแกรมเอง** แต่ละแบบ **ได้อะไร และเสียอะไร** สำหรับคนที่กำลังเรียน?
> แล้วเราจะใช้ AI ในวิชานี้แบบไหน ให้ "เข้าใจมากขึ้น" ไม่ใช่ "คิดน้อยลง"?

---

## Lab 2 · Git: ส่ง Lab ผ่าน branch ของตัวเอง (GitHub Desktop)

**เวลา:** 15:35–16:00 ทำไปพร้อมบรรยาย Part 3 · ส่วน D ทำเป็นการบ้านได้ · **ทำ:** เดี่ยว · **ส่ง:** commit งาน Lab 1 บน branch `<รหัสนิสิต>` ใน repo Lab

### กติกาของ repo Lab

- วิชานี้ใช้ **2 repo แยกกัน:** repo **Lab** (ส่งงาน lab ทุกคาบ) กับ repo **Super App** (ทำงานทีม ใช้ PR + review)
- อาจารย์สร้าง repo Lab แล้ว **เชิญนิสิตทุกคนเป็น collaborator**
- ทุกคนใช้ **GitHub Desktop**
- **1 คน = 1 branch ตั้งชื่อเป็นรหัสนิสิต** ส่งทุก lab บน branch ตัวเอง ไม่ต้องรวมเข้า `main` ไม่มีโฟลเดอร์รวมของทุกคน
- history ของ branch (commit/push) ใช้ช่วยตรวจการเข้าเรียนด้วย

### โครง repo Lab

```text
repo Lab
main                  ← อาจารย์ดูแล: README (วิธีส่ง), .gitignore, โจทย์ lab
├── 6501234567        ← branch ของนิสิตแต่ละคน (แตกจาก main)
│   ├── lab01/
│   │   ├── README.md   # คำตอบ checkpoint
│   │   ├── images/     # ภาพหน้าจอ
│   │   └── HelloCLI/   # โปรเจ็คจาก lab (ถ้ามี)
│   ├── lab02/
│   └── ...
├── 6501234568
└── ...
```

- **ข้อดี:** ไม่มี conflict เลย (ต่างคนต่าง branch) · ตรวจงานรายคนง่าย (เลือก branch ดู) · history ต่อคนชัด
- **ไม่ได้ฝึก:** PR, review, conflict → ไปฝึกใน repo Super App แทน (ดูสไลด์บท 1 เรื่อง Pull Request และ Merge conflict)

### ส่วน A · ตั้งค่า (ครั้งแรกครั้งเดียว)

1. สมัคร GitHub (ถ้ายังไม่มี) แล้วส่ง **username + รหัสนิสิต** ให้อาจารย์ตามช่องทางที่อาจารย์แจ้ง
2. รับคำเชิญ: เข้าอีเมล หรือ github.com → แจ้งเตือน → **Accept invitation** (คำเชิญหมดอายุใน 7 วัน)
3. ดาวน์โหลดและติดตั้ง [GitHub Desktop](https://desktop.github.com/download/) → **Sign in to GitHub.com**
4. ตั้งชื่อ/อีเมลให้ commit: GitHub Desktop จะถามตอนเปิดครั้งแรก (Configure Git) ใช้ชื่อจริงหรือชื่อที่อาจารย์จำได้

✅ **Checkpoint A:** เห็น repo Lab ในรายการ repo ของ GitHub Desktop

### ส่วน B · Clone + สร้าง branch ของตัวเอง

1. **File › Clone repository** → เลือก repo Lab → เลือกที่เก็บในเครื่อง → **Clone**
2. แถบด้านบน **Current branch** → **New branch** → ชื่อ = **รหัสนิสิต** (ตัวเลขล้วน) → Based on: **main** → **Create branch**
3. กด **Publish branch** (ส่ง branch ขึ้น GitHub)

> [!WARNING]
> ตรวจทุกครั้งก่อน commit ว่า **Current branch = รหัสตัวเอง** (ห้าม commit บน `main` หรือ branch คนอื่น)

✅ **Checkpoint B:** branch ชื่อรหัสนิสิตอยู่บน GitHub

### ส่วน C · ส่งงาน Lab 1

1. **Repository › Show in Explorer/Finder** → สร้างโฟลเดอร์ `lab01/` ใส่:
   - `README.md` คำตอบ checkpoint A–D ของ Lab 1 + คำตอบ Trade-off
   - `images/` ภาพหน้าจอ
   - (ถ้ามี) โปรเจ็ค `HelloCLI/`, `CounterCP213/`
2. กลับมา GitHub Desktop → แท็บ **Changes** ดูรายการไฟล์
   - ต้องไม่มี `build/`, `.gradle/`, `local.properties` (`.gitignore` ใน main กันไว้ให้แล้ว ถ้าเห็นให้แจ้งอาจารย์)
3. commit **อย่างน้อย 2 ครั้ง** ให้ฝึก commit เล็กและทำเรื่องเดียว
   - เลือกเฉพาะ `README.md` → Summary: `lab01: answers` → **Commit to <รหัสนิสิต>**
   - เลือกที่เหลือ → Summary: `lab01: screenshots and projects` → Commit
4. กด **Push origin**
5. เปิดดูบน GitHub: เปลี่ยน branch เป็นรหัสตัวเอง → เห็นโฟลเดอร์ `lab01/` และ commit ของตัวเอง

✅ **Checkpoint C:** บน GitHub branch ของตัวเองมี `lab01/` และ commit ≥ 2

### ส่วน D · ลองย้อนดู history

1. แท็บ **History** ใน GitHub Desktop → คลิกแต่ละ commit ดูว่าเปลี่ยนอะไร (นี่คือ `git diff`)
2. แก้ `README.md` เพิ่ม 1 บรรทัด → ดูใน Changes ว่าเห็นเป็นสีเขียว → commit → push
3. ลองกด **Revert changes in commit** กับ commit ล่าสุด แล้วสังเกตว่า Git สร้าง commit ใหม่ที่ย้อนของเดิม (ไม่ได้ลบประวัติ) → push

✅ **Checkpoint D:** History มี commit แก้ไขและ commit revert

### รอบถัดไป (ทุก lab)

1. เปิด GitHub Desktop → ตรวจ **Current branch = รหัสตัวเอง**
2. **Fetch origin** (ถ้ามี Pull ก็กด เผื่อแก้จากอีกเครื่อง)
3. สร้างโฟลเดอร์ `labNN/` → ทำงาน → commit → **Push** ภายในเวลาคาบ
4. ถ้าอาจารย์อัปเดตโจทย์ใน main แล้วอยากได้มา: **Branch › Update from main** (ไม่จำเป็นทุกครั้ง)

### คำถามท้าย Lab 2

ตอบใน `lab01/README.md`

1. ถ้าวันหนึ่งไฟล์งานหาย/พัง Git ช่วยเราได้ยังไง
2. ทำไม repo Lab ใช้ "1 คน 1 branch" ได้ แต่ Super App ใช้แบบนี้ไม่ได้
