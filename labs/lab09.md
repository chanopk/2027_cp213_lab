# Lab 9 — App Architecture

> เวลา ~45 นาที · งานเดี่ยว · ส่งโฟลเดอร์ `lab09/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

lab นี้ทำกับ **1 หน้าจอ** เท่านั้น · refactor ทั้งแอปเป็น MVI + Repository ไม่อยู่ใน lab นี้

**แอปตั้งต้น:** แอปจากบทก่อนหน้าของตัวเอง เลือก **1 หน้าจอ** ที่มีรายการข้อมูล (เช่น รายการโน้ต / รายจ่าย / ตารางเรียน) · ถ้าไม่มี ใช้แอปตัวอย่างหน้าจอเดียวที่อาจารย์เตรียมให้

> [!WARNING]
> ก่อนเริ่ม: commit สถานะปัจจุบันไว้ก่อน (ถ้า AI แก้พังจะย้อนได้)

## ข้อ 1 · แยก State กับ Intent ของหน้าจอ

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. เปิดไฟล์หน้าจอที่เลือก จดว่าหน้าจอนี้ต้องวาดอะไรบ้าง (รายการ, กำลังโหลด, error ...) และผู้ใช้ทำอะไรได้บ้าง (กดเพิ่ม, ลบ, รีเฟรช ...)
2. ดูตัวอย่างด้านล่าง แล้วเขียน `data class <ชื่อ>State` และ `sealed interface <ชื่อ>Intent` ของหน้าจอนี้ลงใน README (ยังไม่ต้องใส่ในโค้ด)
3. ชี้ในโค้ดเดิมว่าตอนนี้ state ถูกแก้ที่ไหนบ้าง (กี่จุด)

ตัวอย่าง MVI ของหน้ารายการโน้ต (State, Intent, ViewModel, View):

```kotlin
// State: ทุกอย่างที่หน้าจอต้องวาด อยู่ในก้อนเดียว
data class NoteListState(
    val isLoading: Boolean = false,
    val notes: List<Note> = emptyList(),
    val error: String? = null,
)

// Intent: สิ่งที่ผู้ใช้ทำได้บนหน้าจอนี้
sealed interface NoteListIntent {
    data object Load : NoteListIntent
    data class Add(val text: String) : NoteListIntent
    data class Delete(val id: Long) : NoteListIntent
}

// ViewModel: รับ Intent → เปลี่ยน State (ที่เดียวที่แก้ state ได้)
class NoteListViewModel(private val repo: NoteRepository) : ViewModel() {
    private val _state = MutableStateFlow(NoteListState())
    val state: StateFlow<NoteListState> = _state.asStateFlow()

    fun onIntent(intent: NoteListIntent) {
        when (intent) {
            NoteListIntent.Load -> load()
            is NoteListIntent.Add -> viewModelScope.launch { repo.add(intent.text) }
            is NoteListIntent.Delete -> viewModelScope.launch { repo.delete(intent.id) }
        }
    }
    private fun load() { /* repo.observeNotes() → _state.update { it.copy(notes = ...) } */ }
}

// View: วาดจาก State อย่างเดียว ส่ง Intent กลับ
@Composable
fun NoteListScreen(vm: NoteListViewModel) {
    val state by vm.state.collectAsStateWithLifecycle()
    NoteList(state = state, onAdd = { vm.onIntent(NoteListIntent.Add(it)) })
}
```

**ผลลัพธ์ที่ต้องได้:** ส่วน `## 1. State / Intent` ใน `lab09/README.md` มีโค้ด State + Intent ของหน้าจอ และรายการจุดที่โค้ดเดิมแก้ state

## ข้อ 2 · สั่ง AI แยก Repository ออกจาก 1 หน้าจอ

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. คัด prompt ด้านล่าง **เฉพาะขั้น 1** (แยก `Repository` interface + Impl ไว้ใน `data/`) ปรับชื่อให้ตรงแอปตัวเอง แล้วส่งให้ AI (Gemini ใน Android Studio / agent ที่ใช้ในบท 1)
2. อ่าน diff ก่อนรับ: AI แก้ไฟล์อะไรบ้าง · เพิ่ม library ไหม
3. รันแอป ทดสอบว่า**ทำงานเหมือนเดิม**: เพิ่ม / ลบ / แสดงรายการ ได้ครบ
4. commit ด้วยข้อความ `lab09: extract repository`

prompt สั่ง AI refactor (ข้อนี้ใช้เฉพาะขั้น 1 พร้อมบรรทัดข้อห้ามและบรรทัดตอบกลับ):

```text
นี่คือไฟล์ NoteScreen.kt ที่ UI, การเก็บข้อมูล และ logic อยู่รวมกัน
ช่วย refactor ทีละขั้น โดย **พฤติกรรมของแอปต้องเหมือนเดิมทุกอย่าง**:
1. แยก interface NoteRepository + NoteRepositoryImpl ไว้ใน package data/
   (ตอนนี้เก็บใน memory ไปก่อน ยังไม่ต้องมี Room)
2. สร้าง NoteListViewModel แบบ MVI: NoteListState (data class) + NoteListIntent (sealed interface)
   ViewModel รับ NoteRepository ทาง constructor
3. Composable อ่านแค่ State และส่ง Intent ห้ามเรียก Repository ตรง
ข้อห้าม: ห้ามเพิ่ม library ใหม่ ห้ามแก้ไฟล์อื่นนอกจากที่บอก
ตอบกลับ: รายการไฟล์ที่สร้าง/แก้ + อธิบาย data flow สั้นๆ 3 บรรทัด
```

**ผลลัพธ์ที่ต้องได้:** แอปรันได้และทำงานเหมือนเดิม · หน้าจอเรียกข้อมูลผ่าน interface `...Repository` (ไม่เก็บ list เอง) · ส่วน `## 2. Repository` ใน README มี prompt ที่ใช้ + รายชื่อไฟล์ที่ AI สร้าง/แก้ + screenshot แอปหลัง refactor (`images/after-repo.png`)

## ข้อ 3 · ให้ AI จัดไฟล์เป็น package ตาม layer

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. สั่ง AI: "ย้ายไฟล์ของหน้าจอนี้เข้า package `ui/`, `domain/`, `data/` ตามตาราง Clean Architecture (ไม่ต้อง refactor ทั้งแอป ห้ามเปลี่ยน logic แค่ย้ายไฟล์และแก้ import)"
2. ตรวจตามกฎในตารางด้านล่าง: ไฟล์ใน `ui/` ต้องไม่ import อะไรจาก `data.` ตรงๆ · `domain/` ไม่มี `import android.`
3. รันแอปอีกครั้ง แล้ว commit `lab09: package by layer`

ตาราง Clean Architecture 3 layer:

| Layer | มีอะไร | รู้จักใคร | ห้าม |
|---|---|---|---|
| **UI** (presentation) | Composable, ViewModel, State, Intent | domain | เรียก API / DB ตรง |
| **domain** | model (`Note`), use case (`AddNoteUseCase`), interface ของ Repository | ไม่รู้จักใคร (Kotlin ล้วน) | import `android.*` |
| **data** | `NoteRepositoryImpl`, Room DAO, Retrofit API, DTO | domain (implement interface) | รู้จัก Composable |

กฎทิศ dependency: ลูกศร import ชี้**เข้าหา domain** เสมอ · data และ UI เปลี่ยนได้ domain ไม่ต้องแก้

**ผลลัพธ์ที่ต้องได้:** โครงโฟลเดอร์มี `ui/`, `domain/`, `data/` ของหน้าจอนี้ · แอปยังรันได้ · ส่วน `## 3. Package` ใน README มี tree ของโฟลเดอร์ (คัดจาก Project view) + ผลตรวจกฎ import 2 ข้อ (ผ่าน/ไม่ผ่าน ถ้าไม่ผ่านเขียนว่าแก้อย่างไร)

## ข้อ 4 · วาดแผนภาพ data flow

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. เลือก 1 การกระทำ เช่น "กดเพิ่มโน้ต"
2. วาดแผนภาพว่าข้อมูลไหลผ่านอะไรบ้าง: View → Intent → ViewModel → Repository → (ที่เก็บข้อมูล) → กลับมาเป็น State → View · ใช้ mermaid, ASCII หรือวาดมือถ่ายรูปก็ได้ (ดูตัวอย่างด้านล่าง)
3. เขียน 1 บรรทัดว่า **Single Source of Truth** ของรายการในแอปนี้อยู่ที่ไหน

ตัวอย่างแผนภาพแบบ mermaid:

```mermaid
flowchart LR
    subgraph UI["UI layer"]
        V["View (Composable)"] -- "Intent" --> VM["ViewModel"]
        VM -- "State" --> V
    end
    subgraph Domain["domain layer"]
        UC["Use case"]
        RI["NoteRepository (interface)"]
    end
    subgraph Data["data layer"]
        IMPL["NoteRepositoryImpl"]
        DB[("Room DB = SSOT")]
        API["Remote API"]
    end
    VM --> UC --> RI
    IMPL -. "implements" .-> RI
    IMPL --> DB
    IMPL --> API
    DB -- "Flow" --> IMPL
```

ตัวอย่างแผนภาพแบบ ASCII:

```text
[View] --Intent--> [ViewModel] --> [UseCase] --> [Repository interface]
   ^                    |                               ^ implements
   +------State---------+                     [RepositoryImpl] --> Room (SSOT)
                                                               --> API
   ← ข้อมูลไหลกลับเป็น Flow: Room → Repository → ViewModel → State → View
```

**ผลลัพธ์ที่ต้องได้:** ส่วน `## 4. Data flow` ใน README มีแผนภาพครบทุกขั้นตั้งแต่ View จนกลับมาที่ View (หรือ `images/flow.png`) + บรรทัด SSOT

## ส่ง · `lab09/` บน branch รหัสนิสิต

```text
lab09/
├── README.md        # ข้อ 1–4 + คำตอบคำถาม Trade-off ท้าย lab
└── images/          # after-repo.png, (ถ้ามี) flow.png
```

โค้ดแอปที่ refactor แล้ว commit ไว้ใน repo แอปของตัวเอง แล้วใส่ลิงก์ commit ใน README · push ตามขั้นใน [วิธีส่งงาน](../README.md#วิธีส่งงาน)

---

## คำถาม Trade-off (ส่งท้าย, ใส่ใน README)

> หลังแยก Repository และ package แล้ว จำนวนไฟล์เพิ่มจากเท่าไรเป็นเท่าไร? สำหรับแอปขนาดนี้ คุ้มไหม ถ้าแอปนี้ต้องให้เพื่อนอีก 4 คนช่วยทำต่อ คำตอบเปลี่ยนไหม? (ดูตารางด้านล่าง)

แอปขนาดไหนควรใช้ layer แค่ไหน:

| ขนาดงาน | ตัวอย่าง | โครงที่พอดี | ข้ามอะไรได้ |
|---|---|---|---|
| ทดลอง / หน้าจอเดียว | prototype, lab สั้น | Composable + ViewModel + State | Repository, use case, DI, module |
| แอปเล็ก 2–5 หน้าจอ คนเดียว | แอปจดรายจ่าย | MVI + **Repository** + SSOT · package แยก `ui/` `data/` | use case, DI framework (สร้างเองใน `Application` ได้) |
| แอปกลาง ทีม 3–6 คน | โปรเจ็คกลุ่ม | + **DI** (Hilt หรือ Koin) · use case เฉพาะ logic ที่ใช้ซ้ำ · package ตาม feature | แยก Gradle module |
| แอปใหญ่ หลายทีม | **Super App 40 คน** | **Clean Architecture** เต็ม (UI / domain / data) + **feature module** + `core` กลาง + CI | (ไม่มี) |
