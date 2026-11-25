# HUD Forge, Widgets Upload, Java Import & Export

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

### 1. HUD Forge (`F`) — Procedural Pixel-Art Generator

Create complete HUD layouts in seconds without drawing textures by hand. Open via **Insert → HUD from Templates (HUD Forge)…**, the anvil icon on the left toolbar, or press **`F`**:

- **95+ Presets & Layouts:** Styles including `crest`, `strip`, `slash_medal`, `slash_rows`, `slash_crest`, `cozy`, `bubble`, `neon`, `steam`, `gothic`, `pirate`, `samurai`, `ocean`, `desert`, `winter`, `halloween`, `arcade`, and more.
- **15+ Material Kits & Palettes:** 6-shade pixel-art ramps (`1 GUI px = 1 texture px`) with unified frame assemblies.
- Generates normal editable HUD elements in a new group (single Undo step) so you can move, resize, recolor, or tweak any part afterward.

---

### 2. Widgets Upload (`widgets.png` Hotbar Converter)

Replace the vanilla Minecraft Bedrock hotbar slots and selection outline with a Java Edition hotbar texture:

- Click **Upload Widgets** in the left panel.
- Accepts a legacy **`widgets.png`** (`182×22` px or `256×256` spritesheet) — also automatically imported from `1.20.2+` `sprites/hud/` resource packs during Java HUD Import.
- > ⚠️ **Common mistake:** Do **NOT** use the regular **Image (`I`)** tool for hotbar slot textures. Always use **Widgets Upload** so the hotbar slots and highlight map properly in Bedrock JSON UI.
- If you do not upload a custom `widgets.png`, Bedrock uses the default Minecraft hotbar.

---

### 3. Java HUD Import (`File → Import Java HUD Pack…`)

Convert existing Java Edition HUD packs (`.zip` or folder) directly into KaizerHUD Studio:

- **Auto-Detection:** Recognizes **BetterHud**, **HappyHUD**, **MythicHUD**, and **CustomNameplates** (plus resource pack hotbar textures) and lets you pick a variant if a zip contains multiple folders (e.g., *ItemsAdder* vs *Nexo* vs *Oraxen*).
- **What Gets Imported:** Background images, animated `sequence` sprites, built-in and custom PAPI bars (auto-sliced to 16 steps), PAPI text slots, player heads, visibility conditions, and `widgets.png`.
- Coordinates are automatically normalized to Bedrock's `480×270` anchor grid while avoiding the top-center Bedrock touch/pause buttons.

---

### 4. Export (`Ctrl+E`) — Bedrock `.mcpack` + Optional Java HUD

Click **Export (`Ctrl+E`)** to validate your project and generate `output.zip`:

| File Inside `output.zip` | Where to Install |
|---|---|
| `GeyserMC/packs/<namespace>.mcpack` | Geyser `packs/` folder on your server or proxy |
| `plugins/KaizerMultiBar/config.yml` | `plugins/KaizerMultiBar/` folder on your Paper/Purpur/Folia server |

#### Bedrock Data Channel (`bossbar` vs `title`)
Inside the Export window, select how `KaizerMultiBar` sends live data to Bedrock clients (`config.yml` is written automatically to match):

| Channel | How It Works | Best For |
|---|---|---|
| **Boss bar** *(default)* | Streams HUD state via bossbar (`boss_bars`) | Persistent updates that never clash with other plugins' messages; recommended with `PacketEvents 2.14+` |
| **Title** | Sends HUD updates via hidden title (`kz_hud_store` remembers last state) | Leaving all other plugins' bossbars untouched; fewest plugin conflicts |

> ⚠️ Validation check: every **Scoreboard Text (`T`)** must have a PAPI placeholder filled in, and built-in **Status Bar (`B`)** types cannot be duplicated.

#### Optional Java HUD Export
Tick **Also export Java HUD config** in the Export dialog to export a matching **BetterHud** or **MythicHUD** configuration + resource pack alongside your `.mcpack` (supports **ItemsAdder**, **Nexo**, **Oraxen**, or standalone zip).

---

## ภาษาไทย

### 1. HUD Forge (`F`) — ตัวสร้าง HUD สไตล์ Pixel Art อัตโนมัติ

สร้างชุด HUD สำเร็จรูปสวยๆ ได้ในไม่กี่วินาทีโดยไม่ต้องวาดรูปเอง กดได้จาก **Insert → HUD from Templates (HUD Forge)…**, ปุ่มรูปทั่งด้านซ้าย หรือคีย์ **`F`**:

- **กว่า 95 พรีเซ็ตและธีม:** เช่น `crest`, `strip`, `slash_medal`, `slash_rows`, `slash_crest`, `cozy`, `bubble`, `neon`, `steam`, `gothic`, `pirate`, `samurai`, `ocean`, `desert`, `winter`, `halloween`, `arcade` และอื่นๆ
- **ชุดวัสดุกว่า 15 สไตล์:** วาดแบบ Pixel Art แท้ `1 GUI px = 1 texture px` คุมโทนสี 6 เฉดและเชื่อมต่อกันเป็นกรอบเดียวสวยงาม
- ผลลัพธ์จะถูกสร้างเป็น Element ปกติใน Group ใหม่ (กด `Ctrl+Z` ย้อนกลับได้ในครั้งเดียว) สามารถขยับ ปรับขนาด หรือแก้ PAPI ต่อได้อิสระ

---

### 2. Widgets Upload — อัปโหลด `widgets.png` (เปลี่ยนลาย Hotbar)

เปลี่ยนแถบช่องไอเทม (Hotbar) และกรอบเลือกไอเทมของ Bedrock ด้วยไฟล์จากฝั่ง Java:

- กดปุ่ม **Upload Widgets** ในแผงด้านซ้าย
- รองรับไฟล์ชื่อ **`widgets.png`** (`182×22 px` หรือ `256×256 px` — และถ้านำเข้าแพ็ค Java 1.20.2+ ระบบจะดึงจาก `sprites/hud/` ให้อัตโนมัติ)
- > ⚠️ **ข้อผิดพลาดที่พบบ่อย:** **ห้าม** ใช้เครื่องมือ **Image (`I`)** ใส่รูป Hotbar เพราะรูปจะไม่ผูกกับช่องไอเทมจริง ต้องใช้ **Widgets Upload** เท่านั้น
- หากไม่อัปโหลด `widgets.png` เกมจะใช้แถบ Hotbar มาตรฐานของ Minecraft ตามปกติ

---

### 3. Java HUD Import (`File → Import Java HUD Pack…`)

นำเข้าแพ็ค HUD จากฝั่ง Java (`.zip` หรือโฟลเดอร์) มาแปลงเป็น Bedrock HUD ทันที:

- **ตรวจจับอัตโนมัติ:** รองรับ **BetterHud**, **HappyHUD**, **MythicHUD** และ **CustomNameplates** (รวมถึง `widgets.png`) หากใน zip มีหลายเวอร์ชัน (เช่น *ItemsAdder*, *Nexo*, *Oraxen*) ระบบจะให้เลือกก่อนนำเข้า
- **สิ่งที่จะถูกแปลงเข้ามา:** รูปภาพ, รูปเคลื่อนไหว (`sequence`), หลอด Bar พร้อมตัด 16 ขั้น, ข้อความ PAPI, หัวผู้เล่น, เงื่อนไข Visibility และ Hotbar
- ระบบช่วยปรับพิกัดให้เข้ากับตาราง Anchor `480×270` ของ Bedrock และหลบปุ่มเมนูด้านบนของหน้าจอมือถือให้อัตโนมัติ

---

### 4. การส่งออก (`Ctrl+E`) — Bedrock `.mcpack` และ Java HUD เสริม

กด **Export (`Ctrl+E`)** เพื่อตรวจสอบความถูกต้องและสร้างไฟล์ `output.zip`:

| ไฟล์ใน `output.zip` | นำไปวางที่ไหน |
|---|---|
| `GeyserMC/packs/<namespace>.mcpack` | โฟลเดอร์ `packs/` ของ Geyser บนเซิร์ฟเวอร์หรือ Proxy |
| `plugins/KaizerMultiBar/config.yml` | โฟลเดอร์ `plugins/KaizerMultiBar/` บน Paper / Purpur / Folia |

#### ช่องทางส่งข้อมูล Bedrock (`bossbar` vs `title`)
ในหน้าต่าง Export สามารถเลือกช่องทางส่งข้อมูลได้ (ระบบเขียนค่าลง `config.yml` ให้ตรงกันอัตโนมัติ):

| ช่องทาง | หลักการทำงาน | เหมาะกับใคร |
|---|---|---|
| **Boss bar** *(ค่าเริ่มต้น)* | ส่งข้อมูลผ่าน Boss bar (`boss_bars`) | ข้อมูลค้างตลอดเวลา ไม่ทับข้อความปลั๊กอินอื่น แนะนำลง `PacketEvents 2.14+` เพิ่ม |
| **Title** | ส่งผ่าน Title แบบซ่อน (`kz_hud_store` จำค่าล่าสุดไว้) | ต้องการให้ Boss bar ของปลั๊กอินอื่นแสดงได้ตามปกติ ชนกับปลั๊กอินอื่นน้อยที่สุด |

> ⚠️ **เงื่อนไขก่อน Export:** Text ทุกชิ้นต้องใส่ PAPI Placeholder ให้ครบ และห้ามมี Status Bar พื้นฐานซ้ำชนิดกัน

#### ส่งออกฝั่ง Java พร้อมกัน (ตัวเลือกเสริม)
ในหน้าต่าง Export เดียวกัน สามารถติ๊ก **Also export Java HUD config** เพื่อสร้างไฟล์ config + resource pack สำหรับ **BetterHud** หรือ **MythicHUD** (รองรับ **ItemsAdder**, **Nexo**, **Oraxen** หรือ zip แยก) ควบคู่ไปกับ `.mcpack` ได้เลย
