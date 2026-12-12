# Lab 6 — UI Components & Material 3

> เวลา ~55 นาที · งานเดี่ยว · ส่งโฟลเดอร์ `lab06/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

ใช้ AI agent สร้างโค้ดได้ แต่ต้องรันดูผลจริงใน emulator

**เตรียม:** โปรเจ็ค Compose ว่าง (Empty Activity) ที่รันได้ · ทุกข้อทำในโปรเจ็คเดียวกัน คนละไฟล์

## ข้อ 1 · แตกหน้าจอจริงเป็นรายการ component

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. เปิดแอปที่ใช้ทุกวัน 1 แอป (LINE, Grab, แอปธนาคาร ...) แคปหน้าจอ 1 หน้า
2. วงแล้วเขียนชื่อ component ตาม catalog ด้านล่างให้ได้อย่างน้อย 6 ตัว (เช่น `TopAppBar`, `Card`, `FilterChip`, `NavigationBar`)
3. ถ้าเป็นแอป iOS เขียนชื่อฝั่ง SwiftUI คู่กันด้วย (ชื่อฝั่ง SwiftUI ดูสไลด์บท 6)

Component catalog (Compose Material 3) แบ่งตามหมวด:

| หมวด | Component | ใช้เมื่อไร |
|---|---|---|
| Input | `Button` / `FilledTonalButton` / `OutlinedButton` / `TextButton` | การกระทำ · ปุ่มหลัก 1 ตัวต่อหน้าจอใช้ `Button` ตัวรองใช้ tonal/outlined/text |
| Input | `TextField` / `OutlinedTextField` | กรอกข้อความ |
| Input | `Checkbox` | เลือกได้หลายข้อในรายการ ยืนยันตอนกดบันทึก |
| Input | `Switch` | เปิด/ปิด มีผลทันที (เช่น โหมดมืด) |
| Input | `Slider` / `RangeSlider` | เลือกค่าในช่วง (เสียง, ราคา) |
| Input | `DatePicker`, `TimePicker`, `DropdownMenu` / `ExposedDropdownMenuBox` | เลือกวัน/เวลา/ตัวเลือกจากรายการ |
| Display | `Text` | ข้อความทุกชนิด |
| Display | `Image` / `AsyncImage` | รูปจากเครื่อง / จากเน็ต |
| Display | `Icon` / `IconButton` | สัญลักษณ์ · ปุ่มเล็กไม่มีข้อความ |
| Display | `Card` / `ElevatedCard` / `OutlinedCard` | กลุ่มข้อมูลของสิ่งเดียว เช่น สินค้า 1 ชิ้น |
| Display | `AssistChip`, `FilterChip`, `InputChip`, `SuggestionChip` | ตัวกรอง, แท็ก, คำแนะนำ |
| Display | `Badge` / `BadgedBox` | ตัวเลขแจ้งเตือนบนไอคอน |
| Feedback | `AlertDialog` | ต้องให้ผู้ใช้ตัดสินใจก่อนไปต่อ เช่น ยืนยันลบ |
| Feedback | `Snackbar` (ผ่าน `SnackbarHost` ใน `Scaffold`) | แจ้งผลสั้นๆ ไม่ขัดจังหวะ + action เดียว เช่น "ลบแล้ว [เลิกทำ]" |
| Feedback | `ModalBottomSheet` | ตัวเลือก/รายละเอียดเพิ่มเติมโดยไม่ออกจากหน้าเดิม เช่น เมนูแชร์ |
| Feedback | `CircularProgressIndicator`, `LinearProgressIndicator` | กำลังทำงาน |
| Feedback | Skeleton (ไม่มีใน M3 ทำเอง) | โหลดรายการ ให้เห็นโครงก่อนข้อมูลมา |
| Navigation | `TopAppBar` | ชื่อหน้า + back + action 1–3 ตัว |
| Navigation | `NavigationBar` (Bottom Nav) | เมนูหลัก 3–5 ปลายทาง สำคัญเท่ากัน |
| Navigation | `PrimaryTabRow` / `SecondaryTabRow` + `Tab` | แบ่งข้อมูลหมวดเดียวกัน ในหน้าเดียว |
| Navigation | `FloatingActionButton` / `ExtendedFloatingActionButton` | การกระทำหลักอันเดียวของหน้า เช่น "เขียนโพสต์" |
| Navigation | `ModalNavigationDrawer` | เมนูรอง/ตั้งค่า เมื่อปลายทางเยอะเกิน 5 |
| Navigation | `NavigationRail` / `WideNavigationRail` | แทน Bottom Nav บนจอใหญ่/แท็บเล็ต |

ดูตัวอย่างจริงพร้อมโค้ด: [composables.com · Material 3 Expressive](https://composables.com/material-3-expressive) · รายชื่อทั้งหมด: [androidx.compose.material3 reference](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary)

**ผลลัพธ์ที่ต้องได้:** รูปหน้าจอที่มีป้ายชื่อ component ≥ 6 ตัว + ตารางสั้น ชื่อ → หมวด (Input/Display/Feedback/Navigation)

## ข้อ 2 · ให้ AI สร้าง component 1 ตัวครบทุก state

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง agent:

   ```text
   สร้าง composable `LoginButton` ด้วย M3 `Button` มี state: enabled, disabled, loading (แสดง `CircularProgressIndicator` แทนข้อความและกดไม่ได้)
   ใช้สีจาก `MaterialTheme.colorScheme` เท่านั้น ห้ามฝังค่าสี · ทำ `@Preview` แยกทุก state
   ```

2. เปิด Preview ใน Android Studio ดูว่าครบ 3 state จริง · ถ้า AI ฝังสี (`Color(0xFF...)`) ให้สั่งแก้
3. เพิ่มอีก 1 ตัว: `OutlinedTextField` ช่องอีเมลที่มี state error + `supportingText` (แบบ `rememberTextFieldState`)

ตัวอย่างช่องอีเมลแบบ `rememberTextFieldState` (ใช้เทียบกับโค้ดที่ AI เขียน):

```kotlin
val email = rememberTextFieldState()
var showError by remember { mutableStateOf(false) }

OutlinedTextField(
    state = email,
    label = { Text("อีเมล") },
    isError = showError,
    supportingText = { if (showError) Text("รูปแบบอีเมลไม่ถูกต้อง") },
)
```

**ผลลัพธ์ที่ต้องได้:** ภาพ Preview ปุ่ม 3 state + ช่องอีเมลแบบปกติและแบบ error · โค้ดไม่มีค่าสีฝัง

## ข้อ 3 · เปลี่ยนธีมด้วย Material Theme Builder

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. เปิด [Material Theme Builder](https://m3.material.io/theme-builder) เลือกสีหลัก 1 สี (สีคณะ/สีที่ชอบ)
2. Export เป็น Jetpack Compose → เอา `Color.kt` / `Theme.kt` ไปแทนของเดิมในโปรเจ็ค (หรือให้ agent ช่วยรวม)
3. ปิด `dynamicColor` แล้วรันดู component จากข้อ 2 ทั้งโหมดสว่างและโหมดมืด

**ผลลัพธ์ที่ต้องได้:** ภาพหน้าจอก่อน/หลังเปลี่ยนธีม + ภาพโหมดมืด · ปุ่มและช่องกรอกเปลี่ยนสีตามธีมโดยไม่ต้องแก้โค้ด component

## ข้อ 4 · Snackbar หลังกดปุ่ม + Bottom Sheet

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง agent ทำหน้าจอที่มี `Scaffold` + `SnackbarHost`: กดปุ่ม "ลบรายการ" → แสดง Snackbar "ลบแล้ว" พร้อม action "เลิกทำ" · กด "เลิกทำ" แล้วรายการกลับมา
2. เพิ่ม FAB ที่กดแล้วเปิด `ModalBottomSheet` มีตัวเลือก 3 อย่าง · ปัดลงแล้ว sheet ปิด
3. ตรวจในโค้ดให้เจอว่า `showSnackbar` ถูกเรียกใน coroutine (`scope.launch`)

> [!TIP]
> `showSnackbar` เป็น `suspend` จึงต้องเรียกใน coroutine (`scope.launch`) · ถ้า AI ลืมจะได้ error ตอน build

**ผลลัพธ์ที่ต้องได้:** วิดีโอสั้น/GIF หรือภาพ 3 ภาพ (กดลบ → Snackbar → เลิกทำ) + ภาพ Bottom Sheet เปิดอยู่

## ส่ง · `lab06/` บน branch รหัสนิสิต

```text
lab06/
├── README.md        # ตารางข้อ 1, prompt ที่ใช้ข้อ 2–4, สิ่งที่สั่งแก้, คำตอบ trade-off
├── images/          # ภาพ/วิดีโอของทุกข้อ
└── src/             # ไฟล์ .kt ของ component (LoginButton, Theme, หน้าจอข้อ 4)
```

commit แล้ว push ตามขั้นใน [วิธีส่งงาน](../README.md#วิธีส่งงาน)

---

## คำถาม Trade-off (ส่งท้าย, ใส่ใน README)

> ถ้าแบรนด์ของแอปต้องการปุ่มหน้าตาไม่เหมือน M3 เลย จะ **ปรับ theme ของ M3** หรือ **ทำ custom component** เอง? จาก lab วันนี้ สิ่งที่ M3 ให้มาฟรี (state, dark mode, ธีม) มีอะไรบ้างที่ถ้าทำเองต้องเสียเวลาเพิ่ม?
