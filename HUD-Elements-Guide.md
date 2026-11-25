# HUD Elements Guide / คู่มือ Element ทั้งหมดของ HUD Studio

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

### 1. Image Element (`I`) & Image Animation

Adds static or animated graphics to your HUD (backgrounds, custom borders, crosshairs, decorative icons, or animated emblems). Click **Image (`I`)** and choose a PNG / JPEG / WebP / GIF / APNG file.

| Property | Description |
|---|---|
| **Change Image** | Replace the current texture with a new file |
| **Texture Path** | Path inside the resource pack (auto-filled as `textures/{namespace}/{filename}`) |
| **Animation → + Frames…** | Select multiple PNGs (sorted numerically: `frame2` < `frame10`) or an animated GIF/WebP/APNG (decoded automatically into frames) |
| **Animation → From sprite sheet…** | Slice a single sprite sheet into frames (`8` horizontal, `8v` vertical, `16x4` grid) |
| **Animation → FPS & Preview** | Loop speed `1–60` FPS, frame thumbnails, Pause/Play preview toggle |

- **Bedrock Export (`flip_book`):** Generates a horizontal sprite strip and a top-level `flip_book` control in `hud_screen.json`. Keep total horizontal strip width under **`4096 px`** so mobile Bedrock devices load it cleanly.
- **Java BetterHud Export:** Maps bidirectionally to BetterHud `type: sequence` animations (MythicHUD exports frame 1).
- **Visibility:** Supports show/hide via PAPI conditions.

---

### 2. Scoreboard Text Element (`T`)

Displays dynamic real-time text from **PlaceholderAPI** (player names, numbers like `20/20`, money balance, ping, biome, rank, etc.).

| Property | Description |
|---|---|
| **Index** | Collection index (`0–15`). Each Text element must have a unique index. |
| **PAPI** | PlaceholderAPI placeholder, e.g. `%player_health%` (**required** — export validation fails if blank) |
| **Pad Length** | Text padding length in bytes/chars (default `30`). Controls max display width sliced by Bedrock. |
| **Font Size** | `small` / `normal` / `large` |
| **Color (R, G, B)** | Text color as float values `0.0–1.0` |
| **Shadow** | Enable text drop shadow for better readability |
| **Text Anchor** | Alignment inside the text box (`left`, `center`, `right`) |

- **Visibility:** Supports show/hide via PAPI conditions.

---

### 3. Player Head / Paperdoll (`H`)

Renders a live, animated **3D Paper Doll** of the Bedrock player directly on the HUD — showing equipped armor, held items, and live movement/crouch animations.

| Property | Description |
|---|---|
| **Doll Size (W, H)** | Scale of the inner 3D model (default: `75 × 205`) |
| **Doll Offset (X, Y)** | Position offset of the 3D model within its clipping box (default: `1, 18`) |

- `"Size"` under Position controls the **clipping box** (frame area), while `"Doll Size"` controls how zoomed-in the 3D model is inside that box.
- **Visibility:** Supports show/hide via PAPI conditions.

---

### 4. Status Bar Element (`B`)

Takes a single bar image and automatically slices it into **16 progressive fill steps** driven by player stats or any custom PAPI value (Health, Mana, Stamina, Food, Armor, Air, XP).

| Property | Description |
|---|---|
| **Bar Type** | `HP`, `Food`, `Armor`, `Air`, `EXP`, or `Custom` |
| **Tag Prefix** | Auto-filled 1–2 char tag (editable only for `Custom`) |
| **PAPI / Max** | PlaceholderAPI current value and max value (`Custom` bars only) |
| **Texture Path** | Folder where sliced fill textures are stored inside the `.mcpack` |
| **Deplete Direction** | `Left→Right`, `Right→Left`, `Center Out`, `Top→Bottom`, `Bottom→Top` |
| **Size (16) / Size (1)** | Size at full (`16/16`) and minimum (`1/16`) fill |
| **Preview Slider** | Scrub fill levels `1–16` live in the editor |
| **Upload Texture** | Auto-slices uploaded PNG into 16 step textures |

- **Built-in Bar Effects:**
  - **HP:** `Freezing`, `Absorption`, `Health Boost`, `Regeneration`, `Wither`, `Poison`
  - **Food:** `Hunger`, `Saturation`
- ⚠️ Each built-in **Bar Type** can only be used once per project (duplicates fail export validation). Use `Custom` for additional bars.
- **Visibility:** Supports show/hide via PAPI conditions.

---

### 5. XP Level Label (`X`)

Displays the classic green Minecraft **vanilla XP level number** so you can relocate it anywhere on your custom HUD.

- **Properties:** `Font Size` (`small` / `normal` / `large`), `Color` (RGB float `0.0–1.0`, default green `0.5, 1.0, 0.1`), `Shadow` (default on).
- **Visibility:** Supports show/hide via PAPI conditions.

---

### 6. Nameplate Element (`N`)

A text slot locked to **`top_right`** with an auto-resizing semi-transparent dark backdrop behind the text — ideal for right-side stats or floating party lists.

- Shares text properties with **Scoreboard Text**, except position anchor is locked to `top_right` and collection index auto-increments.
- **Visibility:** Supports show/hide via PAPI conditions.

---

## ภาษาไทย

### 1. Image Element (`I`) และรูปเคลื่อนไหว (Image Animation)

ใช้ใส่รูปภาพนิ่งหรือรูปเคลื่อนไหวลงบน HUD เช่น พื้นหลัง, กรอบ UI, เป้าเล็ง (Crosshair) หรือไอคอนตกแต่ง กดปุ่ม **Image (`I`)** แล้วเลือกไฟล์ PNG / JPEG / WebP / GIF / APNG

| คุณสมบัติ | รายละเอียด |
|---|---|
| **Change Image** | เปลี่ยน Texture ปัจจุบันเป็นไฟล์ใหม่ |
| **Texture Path** | เส้นทางไฟล์ใน Resource Pack (ระบบเติมให้อัตโนมัติ `textures/{namespace}/{filename}`) |
| **Animation → + Frames…** | เลือก PNG หลายไฟล์ (เรียงเลขให้อัตโนมัติ) หรือเลือกไฟล์ GIF / WebP / APNG เคลื่อนไหวไฟล์เดียวได้เลย |
| **Animation → From sprite sheet…** | ตัดรูป Sprite sheet ออกเป็นเฟรม (`8` แนวนอน, `8v` แนวตั้ง, `16x4` ตาราง) |
| **Animation → FPS & Preview** | ตั้งความเร็ว `1–60` FPS, ดูแถบเฟรม และกดเล่น/หยุดตัวอย่างได้ทันที |

- **Export Bedrock (`flip_book`):** สร้างแถบ Sprite แนวนอนและนิยาม `flip_book` ใน `hud_screen.json` ให้อัตโนมัติ ⚠️ ระวังอย่าให้ความกว้างแถบรวมเกิน **`4096 px`** เพราะมือถือบางรุ่นจะโหลดไม่ได้
- **Export Java (BetterHud):** แปลงเป็น `type: sequence` ให้อัตโนมัติ (MythicHUD ใช้เฟรมแรก)
- **Visibility:** รองรับการซ่อน/แสดงตามเงื่อนไข PAPI

---

### 2. Scoreboard Text Element (`T`)

แสดงข้อความแบบ Real-time จาก **PlaceholderAPI** เช่น ชื่อผู้เล่น, ตัวเลขเลือด (`20/20`), ยอดเงิน, Ping, ไบโอม หรือยศ

| คุณสมบัติ | รายละเอียด |
|---|---|
| **Index** | เลข Collection Index (`0–15`) แต่ละ Text ต้องมี Index ไม่ซ้ำกัน |
| **PAPI** | Placeholder ของ PlaceholderAPI เช่น `%player_health%` (**จำเป็นต้องกรอก** ไม่งั้น Export ไม่ผ่าน) |
| **Pad Length** | ความยาว Padding (ค่าเริ่มต้น `30`) ใช้ควบคุมขนาดข้อความที่ Bedrock ตัดไปแสดง |
| **Font Size** | `small` / `normal` / `large` |
| **Color (R, G, B)** | สีตัวอักษรแบบ float `0.0–1.0` |
| **Shadow** | เปิด/ปิดเงาตัวอักษรเพื่อให้อ่านง่ายขึ้น |
| **Text Anchor** | การจัดชิดข้อความในกล่อง (`ซ้าย`, `กลาง`, `ขวา`) |

- **Visibility:** รองรับการซ่อน/แสดงตามเงื่อนไข PAPI

---

### 3. Player Head / Paperdoll (`H`)

เรนเดอร์โมเดล **3D Paper Doll** ของผู้เล่นแบบเคลื่อนไหวสดๆ บนหน้าจอ HUD (อัปเดตชุดเกราะ ไอเทมในมือ และท่าทางเดิน/ย่อตัวตามตัวละครจริง)

| คุณสมบัติ | รายละเอียด |
|---|---|
| **Doll Size (W, H)** | ขนาดซูม (Scale) ของโมเดล 3D ด้านใน (ค่าเริ่มต้น: `75 × 205`) |
| **Doll Offset (X, Y)** | ตำแหน่งขยับ (Offset) ของโมเดล 3D ภายในกรอบ (ค่าเริ่มต้น: `1, 18`) |

- ค่า **Size** ในหัวข้อ Position คือขนาด **กรอบตัด (Clipping box)** ส่วน **Doll Size** คือขนาดซูมของตัวโมเดลด้านใน
- **Visibility:** รองรับการซ่อน/แสดงตามเงื่อนไข PAPI

---

### 4. Status Bar Element (`B`)

นำรูปหลอดเต็ม 1 รูปมาตัดแบ่งอัตโนมัติเป็น **16 ระดับ (1–16)** เพื่อแสดงหลอดสถานะที่ขยับตามค่าในเกมหรือค่า PAPI (เช่น HP, มานา, Stamina, ความหิว, เกราะ, อากาศ, EXP)

| คุณสมบัติ | รายละเอียด |
|---|---|
| **Bar Type** | `HP`, `Food`, `Armor`, `Air`, `EXP`, หรือ `Custom` |
| **Tag Prefix** | รหัส 1–2 ตัวอักษรที่ระบบเติมให้ (แก้ได้เฉพาะ `Custom`) |
| **PAPI / Max** | ตัวแปร PAPI และค่าสูงสุด (เฉพาะ `Custom`) |
| **Texture Path** | ตำแหน่งเก็บไฟล์รูปที่ถูกตัด 16 ขั้นในแพ็ค |
| **Deplete Direction** | ทิศทางลด (`ซ้าย→ขวา`, `ขวา→ซ้าย`, `กลางออก`, `บน→ล่าง`, `ล่าง→บน`) |
| **Size (16) / Size (1)** | ขนาดเมื่อหลอดเต็ม (`16/16`) และเมื่อเหลือน้อยสุด (`1/16`) |
| **Preview Slider** | ลากทดสอบการลด/เพิ่มของหลอด (1–16) ในหน้าโปรแกรมได้ทันที |
| **Upload Texture** | อัปโหลดรูป PNG แล้วระบบตัดให้ 16 รูปอัตโนมัติ |

- **Bar Effects (สถานะเอฟเฟกต์อัตโนมัติ):**
  - **HP:** `Freezing`, `Absorption`, `Health Boost`, `Regeneration`, `Wither`, `Poison`
  - **Food:** `Hunger`, `Saturation`
- ⚠️ **Bar Type** พื้นฐานแต่ละชนิดใช้ได้แค่ 1 อันต่อโปรเจกต์ หากซ้ำกันจะ Export ไม่ผ่าน (ถ้าต้องการหลอดเพิ่มให้ใช้ `Custom`)
- **Visibility:** รองรับการซ่อน/แสดงตามเงื่อนไข PAPI

---

### 5. XP Level Label (`X`)

สร้างตัวเลขเลเวล XP สีเขียวแบบดั้งเดิมของ Minecraft เพื่อนำไปวางในตำแหน่งใหม่บน HUD ของคุณ

- **คุณสมบัติ:** `Font Size` (`small` / `normal` / `large`), `Color` (RGB float `0.0–1.0`, ค่าเริ่มสีเขียว `0.5, 1.0, 0.1`), `Shadow` (เปิดเป็นค่าเริ่ม)
- **Visibility:** รองรับการซ่อน/แสดงตามเงื่อนไข PAPI

---

### 6. Nameplate Element (`N`)

ช่องข้อความที่ตรึงไว้ที่มุม **`top_right` (บนขวา)** พร้อมกล่องพื้นหลังสีดำโปร่งแสงที่ยืดหดตามความยาวข้อความอัตโนมัติ เหมาะสำหรับแสดงรายชื่อสมาชิกปาร์ตี้หรือข้อมูลด้านขวา

- มีคุณสมบัติข้อความเหมือน **Scoreboard Text** แต่ตำแหน่งถูกล็อคไว้ที่ `top_right` และเพิ่ม Collection Index ให้อัตโนมัติ
- **Visibility:** รองรับการซ่อน/แสดงตามเงื่อนไข PAPI
