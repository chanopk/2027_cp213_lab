# Lab 8 — Lifecycle & Navigation 3

> เวลา ~45 นาที · งานเดี่ยว · ส่งโฟลเดอร์ `lab08/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

ใช้ AI เขียนโค้ดได้ทุกข้อ (Gemini ใน Android Studio / agent ที่ใช้ในบท 1) · สิ่งที่ส่งคือ **หลักฐานว่ารันแล้วเห็นผล** ไม่ใช่ตัวโค้ดอย่างเดียว

**เตรียม:** โปรเจ็ค Compose ว่าง 1 โปรเจ็ค (Empty Activity) ชื่อ `Lab08` · emulator ที่หมุนจอได้ (แนะนำแบบ Resizable หรือ Tablet)

## ข้อ 1 · ให้ AI ใส่ log lifecycle แล้วแคป Logcat

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สั่ง AI: "ใส่ `Log.d("LC", ...)` ใน `MainActivity` ทุก callback: onCreate (พิมพ์ว่า savedInstanceState เป็น null ไหม), onStart, onResume, onPause, onStop, onDestroy (พิมพ์ `isFinishing`)" แล้วเทียบกับโค้ดตัวอย่างด้านล่าง
2. รันแอป เปิด Logcat กรอง `tag:LC` แล้วทำตามลำดับ: เปิดแอป → กด Home → กลับเข้าแอป → **หมุนจอ** → กด back ออกจากแอป
3. แคป Logcat 1 ภาพที่เห็นครบทุกขั้น แล้วเขียนใต้ภาพว่าตอนหมุนจอมี callback อะไรบ้าง และ `isFinishing` ตอนหมุนจอกับตอนกด back ต่างกันยังไง

โค้ดตัวอย่างสำหรับเทียบ:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d("LC", "onCreate  saved=${savedInstanceState != null}")
        setContent { App() }
    }
    override fun onStart()   { super.onStart();   Log.d("LC", "onStart") }
    override fun onResume()  { super.onResume();  Log.d("LC", "onResume") }
    override fun onPause()   { super.onPause();   Log.d("LC", "onPause") }
    override fun onStop()    { super.onStop();    Log.d("LC", "onStop") }
    override fun onDestroy() { super.onDestroy(); Log.d("LC", "onDestroy finishing=$isFinishing") }
}
```

**ผลลัพธ์ที่ต้องได้:** `lab08/images/logcat-lifecycle.png` เห็น log ครบ 5 ขั้น + ส่วน `## 1. Lifecycle` ใน `lab08/README.md` มีลำดับ callback ตอนหมุนจอ และคำอธิบาย `isFinishing` 2 กรณี

## ข้อ 2 · หมุนจอเทียบ `remember` กับ `rememberSaveable`

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สั่ง AI: "ทำหน้าจอมีตัวนับ 2 ตัว ตัว A ใช้ `remember`, ตัว B ใช้ `rememberSaveable` แต่ละตัวมีปุ่ม +1 และ `TextField` 1 ช่องที่เก็บด้วย `remember`"
2. กดตัวนับทั้งสองให้เป็น 5 และพิมพ์ข้อความในช่อง → แคปภาพ **ก่อน**
3. หมุนจอ → แคปภาพ **หลัง** · (เสริม) กด Home แล้ว Terminate Application ใน Android Studio แล้วเปิดกลับ ดูว่าตัว B ยังอยู่ไหม
4. เติมตารางสั้นๆ: ตัว A / ตัว B / ช่องข้อความ หลังหมุนจอเหลือค่าเท่าไร ตรงกับตารางด้านล่างไหม

ตาราง state แบบไหนหายเมื่อไร:

| เก็บไว้ที่ | หมุนจอ / resize (config change) | process death (ระบบฆ่าแอปตอนอยู่ background) | ออกจากหน้า (กด back / pop) | ผู้ใช้ปัดปิดแอป / `finish()` |
|---|---|---|---|---|
| ตัวแปรธรรมดาใน composable | ❌ หาย (หายตั้งแต่ recompose) | ❌ | ❌ | ❌ |
| `remember` | ❌ หาย | ❌ หาย | ❌ หาย | ❌ หาย |
| `rememberSaveable` | ✅ อยู่ | ✅ อยู่ | ❌ หาย | ❌ หาย |
| ViewModel (ไม่ใช้ SavedStateHandle) | ✅ อยู่ | ❌ หาย | ❌ หาย (ถ้าผูกกับ entry ของหน้านั้น) | ❌ หาย |
| ViewModel + `SavedStateHandle` | ✅ อยู่ | ✅ อยู่ | ❌ หาย | ❌ หาย |
| บันทึกลงเครื่อง (Room / DataStore) | ✅ อยู่ | ✅ อยู่ | ✅ อยู่ | ✅ อยู่ |

**ผลลัพธ์ที่ต้องได้:** `lab08/images/rotate-before.png` + `rotate-after.png` + ส่วน `## 2. remember vs rememberSaveable` มีตารางค่าหลังหมุนจอ 3 แถว และ 1 บรรทัดว่าจะแก้ช่องข้อความให้ไม่หายด้วยอะไร

## ข้อ 3 · ให้ AI ทำแอป 2 หน้าด้วย Navigation 3

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง AI: "ใช้ Navigation 3 (`androidx.navigation3`) ทำแอป 2 หน้า: หน้า List แสดงรายการ 5 อัน กดแล้วไปหน้า Detail ที่แสดง id ของรายการที่กด · key เป็น `@Serializable` ที่ implement `NavKey` · ใช้ `rememberNavBackStack` และ `NavDisplay` · Activity เดียว"
2. ตรวจโค้ดที่ได้ (ติ๊กใน README):
   - [ ] มี Activity เดียว ไม่มี `startActivity`
   - [ ] เปิดหน้า Detail ด้วย `backStack.add(...)` และ back ด้วย `removeLastOrNull()`
   - [ ] เวอร์ชัน `navigation3` ใน Gradle ตรงกับ [release notes](https://developer.android.com/jetpack/androidx/releases/navigation3) (ใช้รุ่น stable ล่าสุดบนหน้านั้น) · ถ้า AI ใส่เวอร์ชันเก่า/ไม่มีจริง ให้แก้แล้วจดไว้
3. รัน: List → กดรายการที่ 3 → ไปหน้า Detail → **หมุนจอ** (ยังอยู่หน้า Detail id 3 ไหม) → กด back กลับหน้า List

artifact ที่ควรเห็นใน Gradle: `androidx.navigation3:navigation3-runtime`, `androidx.navigation3:navigation3-ui` · ViewModel ต่อหน้า (ใช้ในข้อ 4): `androidx.lifecycle:lifecycle-viewmodel-navigation3`

**ผลลัพธ์ที่ต้องได้:** โค้ดแอปใน `lab08/app/` (หรือลิงก์ commit) + `lab08/images/nav3-detail-rotated.png` (หน้า Detail หลังหมุนจอ) + ส่วน `## 3. Navigation 3` มี checklist 3 ข้อ และ 1 บรรทัดว่า back stack ตอนอยู่หน้า Detail มีอะไรบ้าง

## ข้อ 4 · ViewModel ต่อหน้า: อยู่เมื่อไร หายเมื่อไร

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. ต่อจากข้อ 3 สั่ง AI: "เพิ่ม `DetailViewModel` ที่มีตัวนับ และ log ใน `init` กับ `onCleared()` · ใส่ `entryDecorators` เป็น `rememberSaveableStateHolderNavEntryDecorator()` และ `rememberViewModelStoreNavEntryDecorator()` ใน `NavDisplay`"
2. เปิดหน้า Detail → กดตัวนับเป็น 3 → หมุนจอ (ตัวนับยังเป็น 3 ไหม, มี `onCleared` ไหม) → กด back (มี `onCleared` ไหม) → เปิด Detail ใหม่ (ตัวนับเริ่มที่เท่าไร)
3. แคป Logcat ที่เห็น `init` / `onCleared`

**ผลลัพธ์ที่ต้องได้:** `lab08/images/logcat-viewmodel.png` + ส่วน `## 4. ViewModel ต่อหน้า` ตอบ 3 คำถามในขั้น 2 และอธิบาย 1–2 บรรทัดว่าทำไมกด back แล้ว ViewModel ถูก clear (ดูสไลด์บท 8 เรื่อง lifecycle ของแต่ละหน้าใน Navigation 3)

## ส่ง · `lab08/` บน branch รหัสนิสิต

```text
lab08/
├── README.md        # ข้อ 1–4 + คำตอบคำถาม Trade-off ท้าย lab
├── app/             # (หรือลิงก์ commit) แอป Nav3 จากข้อ 3–4
└── images/          # logcat-lifecycle.png, rotate-before.png, rotate-after.png, nav3-detail-rotated.png, logcat-viewmodel.png
```

commit แล้ว push ตามขั้นใน [วิธีส่งงาน](../README.md#วิธีส่งงาน)

---

## คำถาม Trade-off (ส่งท้าย, ใส่ใน README)

> แอปจดรายจ่าย: (1) ข้อความที่กำลังพิมพ์ในช่อง "รายการ" (2) รายการรายจ่ายของวันนี้ที่โหลดมาแสดง (3) ตัวเลือกหมวดที่ผู้ใช้กรองไว้ แต่ละอย่างควรเก็บใน UI (`rememberSaveable`) / ViewModel / บันทึกลงเครื่อง? เลือกแล้วยอมเสียอะไร (ดูตารางด้านล่าง)

| เก็บที่ | ได้ | เสีย | เหมาะกับ |
|---|---|---|---|
| ใน UI (`remember` / `rememberSaveable`) | ง่าย อยู่ใกล้ที่ใช้ ไม่ต้องสร้าง class | ทดสอบยาก · logic ปนกับ UI · `rememberSaveable` ใส่ของใหญ่ไม่ได้ | animation, เปิด/ปิด dropdown, ข้อความที่กำลังพิมพ์ |
| ViewModel (+ `SavedStateHandle`) | รอด config change · แยก logic ออกจาก UI · ทดสอบได้ | โค้ดมากขึ้น · ไม่รอด process death ถ้าไม่ใช้ SavedStateHandle · หายเมื่อออกจากหน้า | ข้อมูลที่โหลดมา, สถานะ Loading/Error, ฟอร์มหลายช่อง |
| บันทึกลงเครื่อง (Room / DataStore) | อยู่ถาวร รอดทุกกรณี · ใช้ข้ามหน้า / ข้ามวันได้ | ช้ากว่า (I/O) · ต้องคิดเรื่อง schema / migration · ต้องจัดการลบเอง | ตะกร้าสินค้า, ฉบับร่าง, ค่าตั้งค่า, ข้อมูล offline |
