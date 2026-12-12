# Lab 5 — Anatomy of a Mobile App & Declarative UI

> เวลา ~50 นาที (ข้อ 1–4 ~40 นาที + ข้อ 5 เสริม ~10 นาที) · งานเดี่ยว · ส่งโฟลเดอร์ `lab05/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

**เตรียม:** Android Studio ที่ติดตั้งในบท 1 + โปรเจ็คใหม่แบบ **Empty Activity** (Compose) 1 อัน · ไม่ต้องมี Mac

## ข้อ 1 · หาไฟล์สำคัญในโปรเจ็ค Android

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สร้างโปรเจ็คใหม่ Empty Activity (หรือเปิดโปรเจ็คจากบท 1) สลับมุมมองเป็น **Project** (ไม่ใช่ Android)
2. หาไฟล์ให้เจอ 5 ไฟล์ แล้วจดว่าแต่ละไฟล์ทำหน้าที่อะไร (1 บรรทัด ใช้ตารางด้านล่างช่วย):
   - `settings.gradle.kts` · `app/build.gradle.kts` · `gradle/libs.versions.toml`
   - `app/src/main/AndroidManifest.xml` · `app/src/main/res/values/strings.xml`
3. ใน `app/build.gradle.kts` หาค่า `minSdk`, `targetSdk` และใน `libs.versions.toml` หาเวอร์ชัน AGP (บรรทัด `agp = "..."`)

โครงโปรเจ็ค Android (Empty Activity, มุมมอง Project):

```text
MyApp/
├── settings.gradle.kts          # โปรเจ็คนี้มี module อะไรบ้าง + โหลด library จากที่ไหน
├── build.gradle.kts             # ตั้งค่าระดับโปรเจ็ค (ประกาศ plugin)
├── gradle/
│   ├── libs.versions.toml       # รวมเวอร์ชัน library/plugin ไว้ที่เดียว (version catalog)
│   └── wrapper/gradle-wrapper.properties   # เวอร์ชัน Gradle ที่ใช้ build
└── app/                         # module ของแอป
    ├── build.gradle.kts         # minSdk, targetSdk, applicationId, dependencies ← แก้บ่อยสุด
    └── src/main/
        ├── AndroidManifest.xml  # "บัตรประชาชน" ของแอป: ชื่อ ไอคอน Activity permission
        ├── java/ (หรือ kotlin/) # โค้ด Kotlin เช่น MainActivity.kt
        └── res/                 # drawable/ mipmap/ values/(strings.xml, colors.xml, themes.xml)
```

| ไฟล์ | หน้าที่ (1 บรรทัด) | แก้เมื่อไร |
|---|---|---|
| `settings.gradle.kts` | บอก Gradle ว่ามี module อะไร (`include(":app")`) และ repository | เพิ่ม module |
| `gradle/libs.versions.toml` | version catalog: `[versions]` `[libraries]` `[plugins]` อ้างใน build ด้วย `libs.xxx` | อัปเดต/เพิ่ม library |
| `app/build.gradle.kts` | ตั้งค่า module แอป + `dependencies { }` | minSdk, เพิ่ม library, เปิดฟีเจอร์ |
| `AndroidManifest.xml` | ประกาศ Activity หลัก, permission, ชื่อ/ไอคอนแอป | ขอสิทธิ์กล้อง/เน็ต |
| `res/values/strings.xml` | ข้อความทั้งหมด (แปลภาษาได้) | เปลี่ยนชื่อแอป, ทำหลายภาษา |

**ผลลัพธ์ที่ต้องได้:** ส่วน `## 1. โครงโปรเจ็ค` ใน `lab05/README.md` มีตาราง 5 ไฟล์ + หน้าที่ · ค่า `minSdk`/`targetSdk`/เวอร์ชัน AGP · ภาพ `images/project-tree.png` (แคปแผง Project ที่เห็นไฟล์ครบ)

## ข้อ 2 · จับคู่ Android ↔ iOS

**เวลา:** ~5 นาที · **ทำ:** เดี่ยว

1. ตาราง Android ↔ iOS อยู่ในกล่องพับด้านล่าง ยังไม่ต้องเปิด (เท่ากับปิดคอลัมน์ iOS ไว้)
2. เขียนคู่ของแต่ละไฟล์ในข้อ 1 ฝั่ง iOS (เช่น `AndroidManifest.xml` ↔ ?) จากความจำก่อน แล้วค่อยเปิดตารางตรวจ
3. ทำเครื่องหมายข้อที่ตอบผิด

<details>
<summary>ตาราง Android ↔ iOS (เปิดหลังตอบเองแล้ว)</summary>

| หน้าที่ | Android | iOS (Xcode) |
|---|---|---|
| เครื่องมือ build / IDE | **Gradle** + Android Studio | Xcode build system + Xcode |
| จัดการ library | `dependencies { }` + `libs.versions.toml` (Maven) | **Swift Package Manager (SPM)** |
| ไฟล์ประกาศตัวแอป | `AndroidManifest.xml` | **`Info.plist`** |
| รหัสแอปที่ไม่ซ้ำ | `applicationId` (ใน `build.gradle.kts`) | Bundle Identifier |
| รูป / ไอคอน / สี | `res/drawable`, `res/mipmap`, `res/values/colors.xml` | `Assets.xcassets` (asset catalog) |
| ข้อความหลายภาษา | `res/values/strings.xml` | String Catalog / `Localizable` |
| จุดเริ่มของแอป | `MainActivity` (ประกาศใน Manifest) | struct ที่มี `@main` (`App`) |
| UI แบบ declarative | **Jetpack Compose** | **SwiftUI** |

</details>

**ผลลัพธ์ที่ต้องได้:** ส่วน `## 2. Android ↔ iOS` มีคู่ไฟล์ 5 คู่ + เครื่องหมาย ✅/❌ ว่าตอบเองถูกกี่ข้อ

## ข้อ 3 · ให้ AI สร้าง layout จากภาพร่าง แล้วชี้โครง

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. วาดภาพร่างหน้าจอ "การ์ดโปรไฟล์" บนกระดาษ (รูปวงกลม + ชื่อ + รหัสนิสิต + ปุ่ม 2 ปุ่มเรียงแนวนอน) ถ่ายรูปเก็บ
2. ส่งภาพ + prompt ด้านล่างให้ AI (Gemini ใน Android Studio หรือ agent จากบท 1) วางโค้ดลง `MainActivity.kt` แล้วกดดู **Preview** (หรือ Run)
3. บนภาพแคปหน้าจอ ตีกรอบ (ใช้โปรแกรมวาดอะไรก็ได้) ว่าส่วนไหนเป็น `Column` / `Row` / `Box` และเขียน `Modifier` ที่เห็นอย่างน้อย 2 ตัว (เช่น `padding`, `size`)

prompt สร้าง layout จากภาพร่าง:

```text
(แนบรูปภาพร่าง)
สร้างหน้าจอนี้ด้วย Jetpack Compose (Material 3) ใน MainActivity.kt
- โครง: Column ครอบทั้งการ์ด · Box สำหรับรูปโปรไฟล์ + จุดสถานะ · Row สำหรับปุ่ม 2 ปุ่ม
- ใส่ @Preview ให้ดูได้ใน Android Studio
- ใช้ข้อมูลสมมติ ไม่ต้องโหลดรูปจากเน็ต (ใช้ Icon แทนรูป)
- ใส่ comment บอกว่าแต่ละบล็อกคือ Column/Row/Box ส่วนไหนของภาพร่าง
ห้ามใช้ ConstraintLayout ห้ามใช้ XML
```

**ผลลัพธ์ที่ต้องได้:** `images/sketch.jpg` (ภาพร่าง) + `images/layout-marked.png` (ภาพแคปที่ตีกรอบ Column/Row/Box) + ส่วน `## 3. Layout` ใน README มี prompt ที่ใช้ + Modifier 2 ตัว

## ข้อ 4 · กดปุ่มแล้ว UI เปลี่ยนตาม state

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สั่ง AI ต่อจากข้อ 3 ด้วย prompt "state" ด้านล่าง (ปุ่ม "ติดตาม" กดแล้วเปลี่ยนเป็น "กำลังติดตาม" + ตัวนับผู้ติดตาม +1)
2. Run บน emulator แล้วกดปุ่ม แคปหน้าจอ **ก่อนกด** และ **หลังกด**
3. หาในโค้ดให้เจอบรรทัดที่มี `remember { mutableStateOf(...) }` แล้วเขียน 1 ประโยคว่า "state คือ ... เมื่อ state เปลี่ยน ... จึงเปลี่ยนตาม"

prompt เพิ่ม state:

```text
ต่อจากโค้ด Compose ข้างบน: เพิ่มปุ่ม "ติดตาม" ใต้ชื่อ
- เก็บ state 2 ค่า: following (Boolean), followers (Int เริ่ม 120)
- กดแล้ว: following สลับค่า, followers +1 หรือ -1 ตาม
- ข้อความปุ่ม: "ติดตาม" / "กำลังติดตาม" · แสดง "ผู้ติดตาม N คน"
ใช้ remember { mutableStateOf() } ยังไม่ต้องใช้ ViewModel
ใส่ comment ภาษาไทยสั้นๆ ที่บรรทัดที่เป็น state
```

> [!TIP]
> ตรวจโค้ด AI: ถ้าเห็น `var count = 0` ธรรมดาใน composable (ไม่มี `mutableStateOf`) กดแล้วจอจะไม่เปลี่ยน · ถ้าไม่มี `remember` ค่าจะรีเซ็ตทุกครั้งที่วาดใหม่

**ผลลัพธ์ที่ต้องได้:** `images/state-before.png` + `images/state-after.png` (ข้อความปุ่ม/ตัวนับต่างกัน) + ส่วน `## 4. UI = f(state)` ใน README มีบรรทัดโค้ดที่เก็บ state + ประโยคอธิบาย 1 ประโยค

## ข้อ 5 · (เสริม) layout เดียวกันใน SwiftUI บนเว็บ

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สั่ง AI แปลงโค้ด Compose ของข้อ 3 เป็น SwiftUI (ใช้ `VStack`/`HStack`/`ZStack`)
2. วางใน [Coddy SwiftUI playground](https://coddy.tech/playground/swiftui) แล้วกดรัน (เป็น SwiftUI จำลอง ไม่ใช่ของ Apple ดูหน้าตาคร่าวๆ พอ)
3. จดคู่ที่เจอ: `Column` ↔ ? · `Row` ↔ ? · `Box` ↔ ? · `Modifier.padding()` ↔ ?

**ผลลัพธ์ที่ต้องได้:** `images/swiftui.png` (ภาพผลรันใน playground) + ส่วน `## 5. SwiftUI` ใน README มีคู่ 4 คู่

## ส่ง · `lab05/` บน branch รหัสนิสิต

```text
lab05/
├── README.md              # ข้อ 1–5 + คำตอบคำถาม Trade-off ท้าย lab
├── code/
│   └── MainActivity.kt    # โค้ดจากข้อ 3–4 (คัดมาจากโปรเจ็ค)
└── images/
    ├── project-tree.png   # ข้อ 1
    ├── sketch.jpg         # ข้อ 3
    ├── layout-marked.png  # ข้อ 3
    ├── state-before.png   # ข้อ 4
    ├── state-after.png    # ข้อ 4
    └── swiftui.png        # ข้อ 5 (ถ้าทำ)
```

commit แล้ว push ตามขั้นใน [วิธีส่งงาน](../README.md#วิธีส่งงาน)

---

## คำถาม Trade-off (ส่งท้าย, ใส่ใน README)

> ถ้าทีมคุณ 4 คนต้องทำแอปตารางเรียนให้ใช้ได้ทั้ง Android และ iOS ภายใน 1 เทอม จะเลือก **native แยก 2 platform** (Compose + SwiftUI) หรือ **cross-platform** (Compose Multiplatform / Flutter / React Native)? ใช้วิธีคิด 4 ขั้นจากบท 4: ตัวเลือก → เกณฑ์ (เรียงแล้ว) → ได้/เสีย → เลือก + ยอมเสียอะไร
