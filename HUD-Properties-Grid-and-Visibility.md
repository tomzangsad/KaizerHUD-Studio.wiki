# Properties, 3×3 Grid & Visibility Conditions / คุณสมบัติ, ตาราง 3×3 และเงื่อนไข PAPI

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

### 1. General Properties

Every element has a **Name** field (display label inside the editor) and **Group** selector, plus quick actions: **Duplicate** (creates a copy) and **Delete** (removes permanently).

### 2. Position Properties

| Property | Description |
|---|---|
| **Anchor Grid** | 3×3 grid to pick the anchor point (`top_left`, `center`, `bottom_right`, etc.) |
| **Offset (X, Y)** | Pixel offset from the anchor. Arrow keys = `0.1 px`, `Ctrl+Arrow` = `1.0 px` |
| **Size (W, H)** | Element width and height on Bedrock's `480×270` canvas |
| **Linked Position** | Inherit position from another element for easy stacking |
| **Lock Position** | Prevents accidental dragging or arrow-key movement |

### 3. Display Properties

- **Layer:** Rendering order — higher / later elements render on top. Use `↑↓` in the Elements list to reorder.
- **Alpha:** Transparency from `0.0` (invisible) to `1.0` (opaque).

---

### 4. Why the 3×3 Grid & Anchor Matter

In Minecraft Bedrock JSON UI, the **Anchor** defines the **reference point** from which an element's offset `(X, Y)` is measured.

> ⚠️ **Common mistake:** Dragging an element to the bottom-right corner while leaving the anchor set to `top_left`. It may look fine at one window size, then drift off-screen on phones, tablets, or ultrawide monitors!

The editor divides the `480×270` preview canvas into a **3×3 Grid** (toggle with the **Grid** button; enabled by default). Dragging an element into a zone updates its anchor automatically:

| | Left | Middle | Right |
|---|---|---|---|
| **Top** | `top_left` | `top_middle` | `top_right` |
| **Middle** | `left_middle` | `center` | `right_middle` |
| **Bottom** | `bottom_left` | `bottom_middle` | `bottom_right` |

**Examples:**
- Top-left HP panel → `top_left`
- Top-right minimap / stats → `top_right`
- Bottom hotbar widgets → `bottom_middle`
- Center announcement → `center`

You can also click any cell in the **3×3 Anchor Grid** under Properties for manual control (both `anchor_from` and `anchor_to` are set together by default).

---

### 5. Visibility Conditions (PlaceholderAPI)

Show or hide **any element type** based on a PlaceholderAPI value:

| Property | Description |
|---|---|
| **Enable Condition** | Toggle visibility logic on/off |
| **PAPI Placeholder** | e.g. `%mmocore_party_count%` |
| **Operator** | `==`, `!=`, `>`, `<`, `>=`, `<=`, `in` |
| **Compare Value** | Target value (separate multiple values with commas `a,b,c` when using `in`) |
| **Invert Result** | Hide instead of show when the condition matches |

#### Operator Reference

| Operator | Behavior & Example |
|---|---|
| `==` | Show when PAPI **equals** Value (`PAPI=10`, `Value=10` → Show) |
| `!=` | Show when PAPI **does not equal** Value (`PAPI=5`, `Value=10` → Show) |
| `>` | Show when PAPI is **greater than** Value (`PAPI=15`, `Value=10` → Show) |
| `<` | Show when PAPI is **less than** Value (`PAPI=5`, `Value=10` → Show) |
| `>=` | Show when PAPI is **greater than or equal to** Value (`PAPI=10`, `Value=10` → Show) |
| `<=` | Show when PAPI is **less than or equal to** Value (`PAPI=10`, `Value=10` → Show) |
| `in` | Show when PAPI matches **any comma-separated value** (`PAPI=apple`, `Value=apple,banana,orange` → Show) |

#### Example: Party HUD (MMOCore / MythicHUD)

To show a class icon **only when Party Member 1 is an Archer**:

1. **Condition 1 (Party Member 1 exists):**
   - PAPI Placeholder: `%mmocore_party_count%`
   - Operator: `>=`
   - Compare Value: `1`
2. **Condition 2 (Class Icon = Archer):**
   - PAPI Placeholder: `%parseother_unsafe_{mmocore_party_member_1}_{mmocore_class}%`
   - Operator: `==`
   - Compare Value: `archer`

Equivalent MythicHUD rule automatically translated for Bedrock UI:
```yaml
conditions:
  - placeholder{ph=%parseother_unsafe_{mmocore_party_member_1}_{mmocore_class}%;v=archer} true texture ...
```

---

## ภาษาไทย

### 1. General Properties (คุณสมบัติทั่วไป)

ทุก Element มีช่องตั้งชื่อ **Name** (แสดงในตัวโปรแกรม) และช่องเลือก **Group** พร้อมปุ่ม **Duplicate** (ทำซ้ำ) และ **Delete** (ลบทิ้ง)

### 2. Position Properties (คุณสมบัติตำแหน่ง)

| คุณสมบัติ | รายละเอียด |
|---|---|
| **Anchor Grid** | ตาราง 3×3 สำหรับเลือกจุดยึด (`top_left`, `center`, `bottom_right` ฯลฯ) |
| **Offset (X, Y)** | ระยะขยับจากจุด Anchor (กดลูกศร = `0.1 px`, `Ctrl+ลูกศร` = `1.0 px`) |
| **Size (W, H)** | ความกว้างและความสูงบนหน้าจอฐาน `480×270` |
| **Linked Position** | ผูกตำแหน่งตาม Element อื่นเพื่อวางซ้อนกันได้ง่าย |
| **Lock Position** | ล็อคตำแหน่ง ป้องกันเผลอลากหรือกดเลื่อน |

### 3. Display Properties (การแสดงผล)

- **Layer:** ลำดับการวาด Element (ตัวที่อยู่ล่างในรายการจะทับอยู่ด้านบน ใช้ `↑↓` เพื่อสลับชั้น)
- **Alpha:** ความโปร่งแสง `0.0` (ใส) ถึง `1.0` (ทึบ)

---

### 4. ทำไมระบบตาราง 3×3 และ Anchor ถึงสำคัญ

ใน Minecraft Bedrock JSON UI ค่า **Anchor** คือ **"จุดอ้างอิง"** ที่ใช้วัดระยะ Offset `(X, Y)` ของ Element

> ⚠️ **ข้อผิดพลาดที่พบบ่อย:** ลาก Element ไปวางมุมล่างขวา แต่ลืมเปลี่ยน Anchor จาก `top_left` — ในโปรแกรมอาจดูตรง แต่พอไปเปิดบนมือถือ แท็บเล็ต หรือจอคอมอัตราส่วนอื่น ตำแหน่งจะเพี้ยนหรือหลุดจอครับ!

ตัวโปรแกรมแบ่งหน้าจอ Preview (`480×270`) เป็น **ตาราง 3×3** (เปิดอยู่เป็นค่าเริ่มต้น กดปุ่ม **Grid** เพื่อเปิด/ปิด) เมื่อคุณลาก Element เข้าโซนใด ระบบจะเลือก Anchor ให้ตรงกับโซนนั้นอัตโนมัติ:

| | ซ้าย (Left) | กลาง (Middle) | ขวา (Right) |
|---|---|---|---|
| **บน (Top)** | `top_left` | `top_middle` | `top_right` |
| **กลาง (Middle)** | `left_middle` | `center` | `right_middle` |
| **ล่าง (Bottom)** | `bottom_left` | `bottom_middle` | `bottom_right` |

**ตัวอย่างการตั้งที่ถูกต้อง:**
- แถบเลือดมุมซ้ายบน → `top_left`
- มินิแมพหรือค่าสถานะมุมขวาบน → `top_right`
- Hotbar ด้านล่างกลาง → `bottom_middle`
- ข้อความแจ้งเตือนกลางจอ → `center`

สามารถคลิกตั้งค่า Anchor เองใน **ตาราง 3×3 Anchor Grid** ใต้หัวข้อ Position ได้เช่นกัน (ค่าเริ่มต้นระบบจะตั้ง `anchor_from` และ `anchor_to` ให้ตรงกันทั้งคู่)

---

### 5. Visibility Conditions (เงื่อนไขการซ่อน/แสดงผ่าน PAPI)

ตั้งเงื่อนไขเปิด/ปิดการแสดงผลได้กับ **Element ทุกชนิด** ผ่านค่า PlaceholderAPI:

| คุณสมบัติ | รายละเอียด |
|---|---|
| **Enable Condition** | เปิด/ปิดการใช้เงื่อนไข |
| **PAPI Placeholder** | ตัวแปร PAPI เช่น `%mmocore_party_count%` |
| **Operator** | `==`, `!=`, `>`, `<`, `>=`, `<=`, `in` |
| **Compare Value** | ค่าที่ใช้นำมาเทียบ (ถ้าใช้ `in` ให้คั่นหลายค่าด้วยลูกน้ำ `a,b,c`) |
| **Invert Result** | กลับด้านผลลัพธ์ (ให้ "ซ่อน" แทน "แสดง" เมื่อตรงเงื่อนไข) |

#### คำอธิบาย Operator แต่ละตัว

| Operator | ความหมายและตัวอย่าง |
|---|---|
| `==` | แสดงเมื่อค่า **ตรงกันเป๊ะ** (`PAPI=10`, `Value=10` → แสดง) |
| `!=` | แสดงเมื่อค่า **ไม่เท่ากับ** (`PAPI=5`, `Value=10` → แสดง) |
| `>` | แสดงเมื่อค่า PAPI **มากกว่า** (`PAPI=15`, `Value=10` → แสดง) |
| `<` | แสดงเมื่อค่า PAPI **น้อยกว่า** (`PAPI=5`, `Value=10` → แสดง) |
| `>=` | แสดงเมื่อค่า PAPI **มากกว่าหรือเท่ากับ** (`PAPI=10`, `Value=10` → แสดง) |
| `<=` | แสดงเมื่อค่า PAPI **น้อยกว่าหรือเท่ากับ** (`PAPI=10`, `Value=10` → แสดง) |
| `in` | แสดงเมื่อค่า PAPI ตรงกับ **ค่าใดค่าหนึ่งในรายการ** (`PAPI=apple`, `Value=apple,banana,orange` → แสดง) |

#### ตัวอย่างการใช้งาน: Party HUD (MMOCore / MythicHUD)

หากต้องการให้แสดงไอคอนอาชีพ **เฉพาะเมื่อสมาชิกปาร์ตี้คนที่ 1 เป็นอาชีพ Archer**:

1. **ตัวอย่าง 1 (เช็กว่ามีสมาชิกปาร์ตี้คนที่ 1 หรือไม่):**
   - PAPI Placeholder: `%mmocore_party_count%`
   - Operator: `>=`
   - Compare Value: `1`
2. **ตัวอย่าง 2 (แสดงไอคอนอาชีพ Archer):**
   - PAPI Placeholder: `%parseother_unsafe_{mmocore_party_member_1}_{mmocore_class}%`
   - Operator: `==`
   - Compare Value: `archer`

เทียบเท่ากับ config ของ MythicHUD ดังนี้ ซึ่งตัวโปรแกรมจะแปลงเป็นเงื่อนไขของ Bedrock UI ให้อัตโนมัติ:
```yaml
conditions:
  - placeholder{ph=%parseother_unsafe_{mmocore_party_member_1}_{mmocore_class}%;v=archer} true texture ...
```
