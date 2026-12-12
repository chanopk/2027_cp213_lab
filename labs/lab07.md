# Lab 7 — Lists, Screen Patterns & Pagination

> เวลา ~55 นาที · งานเดี่ยว · ส่งโฟลเดอร์ `lab07/` บน branch รหัสนิสิต · [วิธีส่งงาน](../README.md#วิธีส่งงาน)

**API ที่ใช้:** [PokeAPI](https://pokeapi.co/docs/v2) · ฟรี ไม่ต้องสมัคร

> [!WARNING]
> อย่ารันแอปแบบยิง request วนไม่หยุด (fair use ของ PokeAPI ขอให้ไม่ยิงถี่)

**สิ่งที่ต้องมีก่อนเริ่ม:** โปรเจ็ค Compose เปล่า 1 โปรเจ็ค + agent ที่ใช้ในบท 1 (Android CLI / Gemini Agent Mode) + emulator ที่ต่อเน็ตได้

## ข้อ 1 · ให้ AI สร้าง list จาก PokeAPI

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง agent แบบสั้นก่อน: `ทำหน้า list Pokemon จาก PokeAPI ด้วย Compose` → รัน ดูผล 1 นาที แล้วจดว่าขาดอะไร (key? 4 สถานะ? โหลดทั้งหมดหรือ 20 ตัว?)
2. เริ่มใหม่ (หรือสั่งแก้) ด้วย prompt เต็มด้านล่าง **เฉพาะส่วน list + 4 สถานะ** (ยังไม่ต้อง load more / search คือตัดบรรทัด load more กับบรรทัดช่องค้นหาออกก่อน)
3. รันแล้วทดสอบ 2 สถานะด้วยมือ: เปิดตามปกติ (success) · เปิด airplane mode แล้วกดเข้าใหม่ (error → กด [ลองใหม่] ได้)

prompt เต็ม:

```text
สร้างหน้า Pokedex ด้วย Jetpack Compose + Material 3 ดึงจาก PokeAPI https://pokeapi.co/api/v2/pokemon?limit=20&offset=0
- LazyColumn ใช้ key = { it.id } (ดึง id จากท้าย url ของแต่ละตัว)
- แสดงครบ 4 สถานะ: loading (ทั้งจอ), success, empty, error + ปุ่มลองใหม่
- load more เมื่อเลื่อนเหลือ 3 แถวสุดท้าย · มี guard isLoading / endReached (next == null) กันโหลดซ้ำ · error ตอนโหลดหน้าถัดไปให้แสดงแถวท้าย + ปุ่มลองใหม่ ไม่ล้างรายการเดิม
- ช่องค้นหาชื่อแบบ debounce 300ms + distinctUntilChanged + flatMapLatest
- state อยู่ใน ViewModel เป็น StateFlow<ListUiState> (sealed interface)
- อธิบายในคอมเมนต์ว่าแต่ละส่วนกัน race condition ยังไง
```

4 สถานะของหน้าที่โหลดข้อมูล:

| สถานะ | แสดงอะไร |
|---|---|
| **loading** | Skeleton หรือ progress |
| **success** | รายการ |
| **empty** | "ไม่พบ Pokémon ชื่อ 'xyz'" + ปุ่มล้างคำค้น (ค้นแล้วไม่เจอ ไม่ใช่ error) |
| **error** | ข้อความภาษาคน + **[ลองใหม่]** |

**ผลลัพธ์ที่ต้องได้:** แอปแสดง Pokémon 20 ตัวแรกใน `LazyColumn` + หน้า error มีปุ่มลองใหม่ · `lab07/README.md` ส่วน `## 1` มี prompt สั้นกับ prompt เต็ม + สิ่งที่ prompt สั้นขาด + ภาพ `images/success.png`, `images/error.png`

## ข้อ 2 · ตรวจ key ใน LazyColumn

**เวลา:** ~10 นาที · **ทำ:** เดี่ยว

1. เปิดโค้ดที่ AI เขียน หา `items(...)` ใน `LazyColumn` แล้วดูว่ามี `key = ...` ไหม ใช้ค่าอะไร
2. ถ้าไม่มี หรือใช้ index → สั่ง agent แก้เป็น `key = { it.id }` (id ตัดจากท้าย `url` ของ PokeAPI)
3. เขียน 2 บรรทัด: key ของเราคืออะไร · ถ้าไม่ใส่ key แล้วลบ/แทรกแถว จะเกิดอะไร (ดูสไลด์บท 7 เรื่อง item key)

หน้าตาของ key ที่ถูก:

```kotlin
LazyColumn {
    items(
        items = pokemons,
        key = { it.id },                 // ค่าที่ไม่ซ้ำและไม่เปลี่ยน (id จาก API)
        contentType = { "pokemon" }      // ชนิดของแถว ช่วย reuse เมื่อ list มีหลายแบบ
    ) { pokemon ->
        PokemonRow(pokemon)
    }
}
```

**ผลลัพธ์ที่ต้องได้:** โค้ดมี `key = { it.id }` (หรือ field ที่ unique + stable) · README ส่วน `## 2` มีบรรทัดโค้ดของ key + คำอธิบาย 2 บรรทัด

## ข้อ 3 · เพิ่มช่องค้นหาแบบ debounce

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง agent: เพิ่ม `TextField` ค้นหาชื่อบนหัว list · ใช้ `debounce(300)` + `distinctUntilChanged()` + `flatMapLatest` ใน ViewModel · กรองจากรายการที่โหลดแล้ว (PokeAPI ไม่มี search endpoint) · ไม่เจอ → แสดงสถานะ empty
2. ให้ agent ใส่ `Log.d("SEARCH", query)` ตรงจุดที่ค้นจริง (หลัง debounce) แล้วพิมพ์ "pikachu" เร็วๆ ดู Logcat ว่าขึ้นกี่บรรทัด
3. ลองเปลี่ยนเป็น `debounce(1000)` แล้วพิมพ์ใหม่ เขียนความรู้สึก 1 บรรทัด (ช้าไป/พอดี) แล้วเปลี่ยนกลับ

**ผลลัพธ์ที่ต้องได้:** พิมพ์ "pikachu" ต่อเนื่องแล้ว Logcat ขึ้น `SEARCH` 1 บรรทัด (ไม่ใช่ 7) · ค้น "xyz" แล้วเห็นหน้า empty · README ส่วน `## 3` มีภาพ Logcat (`images/debounce-log.png`) + ภาพ empty + ความรู้สึกเรื่อง 300 ↔ 1000 ms

## ข้อ 4 · เพิ่ม load more + guard กันโหลดซ้ำ

**เวลา:** ~15 นาที · **ทำ:** เดี่ยว

1. สั่ง agent: load more เมื่อเลื่อนเหลือ 3 แถวสุดท้าย ใช้ `offset = items.size` · guard `isLoading` / `endReached` (`next == null`) · แถวท้ายแสดง progress ตอนโหลดหน้าถัดไป · error ตอนโหลดหน้าถัดไปแสดงปุ่มลองใหม่ที่แถวท้าย ไม่ล้างรายการเดิม
2. ให้ agent ใส่ `Log.d("PAGE", "offset=$offset")` ตอนยิง request แล้วเลื่อนลงเร็วๆ 3 หน้า · ดูว่ามี offset ซ้ำไหม
3. ทดลองถอด guard (`if (isLoading) return`) ออกชั่วคราว เลื่อนเร็วๆ อีกรอบ ดู Logcat ว่า offset ซ้ำไหม / รายการซ้ำไหม แล้วใส่ guard คืน

ตาราง race condition ตอนโหลดหน้าถัดไป (ใช้โยงในคำอธิบาย):

**Race condition** = ผลลัพธ์ขึ้นกับว่างานไหน "เสร็จก่อน" ซึ่งเราคุมไม่ได้ (เน็ตแต่ละ request เร็วไม่เท่ากัน)

| เวลา | เหตุการณ์ | ไม่มี guard / ไม่ยกเลิกงานเก่า | ถูกต้อง |
|---|---|---|---|
| t0 | เลื่อนถึงท้าย → ขอหน้า 2 (`offset=20`) | request A เริ่ม | A เริ่ม, ตั้ง `isLoading = true` |
| t1 | เลื่อนเด้งอีกครั้ง → ขอหน้า 2 อีก | request B เริ่ม (ซ้ำ) | guard ปฏิเสธ B |
| t2 | ผู้ใช้พิมพ์ค้นหา "pika" → list เริ่มใหม่ | request C (ผลค้นหา) เริ่ม | **ยกเลิก A** แล้วเริ่ม C |
| t3 | C ตอบกลับ | list = ผล "pika" | list = ผล "pika" |
| t4 | A ตอบกลับช้า | **ต่อหน้า 2 ของ list เดิมเข้าไปท้ายผลค้นหา** ❌ | A ถูกยกเลิกแล้ว ไม่มีผล ✅ |
| t5 | B ตอบกลับ | **รายการซ้ำอีกชุด** ❌ | (ไม่เกิด) |

**ผลลัพธ์ที่ต้องได้:** เลื่อนแล้วโหลดหน้า 2, 3, 4 ต่อกันโดย Logcat ไม่มี offset ซ้ำ และ list ไม่มี Pokémon ซ้ำ · README ส่วน `## 4` มีภาพ Logcat ตอนมี guard กับตอนถอด guard + อธิบาย 2–3 บรรทัดว่า guard กันอะไร (โยงตาราง race condition ด้านบน)

## ส่ง · `lab07/` บน branch รหัสนิสิต

```text
lab07/
├── README.md        # ## 1–4 ตามผลลัพธ์แต่ละข้อ + prompt ที่ใช้ + คำตอบ trade-off
└── images/          # success.png, error.png, debounce-log.png, empty.png, page-log-guard.png, page-log-noguard.png
```

- ไม่ต้องส่งโค้ดทั้งโปรเจ็ค
- commit แล้ว push ตามขั้นใน [วิธีส่งงาน](../README.md#วิธีส่งงาน)

---

## คำถาม Trade-off (ส่งท้าย, ใส่ใน README)

> หน้า "ประกาศของคณะ" (โพสต์ใหม่เข้าตลอด) กับหน้า "รายชื่อวิชา" (~300 รายการ เปลี่ยนเทอมละครั้ง) แต่ละหน้าจะเลือก **โหลดทั้งหมดทีเดียว / offset / cursor** อย่างไร เพราะอะไร? และ lab วันนี้ถ้าเปลี่ยนไปใช้ Paging 3 จะได้อะไร เสียอะไร?
