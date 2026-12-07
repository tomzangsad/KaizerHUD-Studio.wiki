# J2B Pack Converter (Java → Bedrock + Geyser V2)

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**J2B Pack Converter** converts Java Edition resource packs, plugin configs (**CraftEngine**, **ItemsAdder**, **Nexo**, **Oraxen**, vanilla `1.21.4+`), and **ModelEngine 4** `.bbmodel` blueprints into compact, high-fidelity **Bedrock `.mcpack`** packs + **Geyser V2** mappings.

### Key Features

- **1-Step Auto Convert & 3D WebGL Icons:** Drop any `.zip` or plugin folder to run **Scan → Convert → Render 3D Icons** automatically.
- **Built-in BedrockHex V2 (OKLab RGB + Native Underline & Strikethrough):**
  - Automatically avoids occupied `font/glyph_XX.png` pages, Emoji PUA (`E0–F8`), Thai (`0E`), CJK/Hangul, and RTL blocks.
  - Native `128×128` proportional font sheets (fixes Bedrock `MCPE-184059` windowed RGB split, 4× less VRAM) with **64 Core ASCII bases (~1,344+ shades)**, **34 Small Caps bases**, **12–16 Symbol bases**, and **native white Underlined & Strikethrough ASCII glyph sets** (`<underlined>` / `§n`, `<strikethrough>` / `§m` tinted with all 26 Bedrock colors).
  - Exports `plugins/KaizerCore/bedrockhex.json` automatically.
- **Native 1-Entity ModelEngine 4 Compiler (`.bbmodel`):** Compiles `.bbmodel` into single native Bedrock `kaizer_meg:*` entities (1 stitched atlas, Catmull-Rom baking, `partvis`, RenderDragon red hurt flash) — cutting mob/VFX entity count 30–45×.
- **Custom Elytra System (2D Static, 2D Animated & 3D Animated + Chest-Slot UI):** Full wing rendering on `minecraft:player` with zero vanilla gray Elytra overlap and 100% native Bedrock gliding.
- **Pure-RP 2D Custom Spears (No Extension Required):** Full hold, left-click stab, and right-click spin/charge/jousting animations via pure resource pack + Geyser V2 `use_modifiers`.
- **Furniture, Display Entities & Holograms (`kaizer:item_display`):** Full 12-DOF transforms, 60fps MoLang billboard (`kaizer:bb`), vanilla/custom calibration (`kaizer:mode`), inverted backface-outline shell filtering, invisible Shulker hitbox hiding, and built-in MoreRows (`ui/chest_screen.json`).
- **~85% Lossless Pack Size Reduction:** Adaptive PNG compression, `Rgb8` for opaque images, repeated-frame deduplication, and compact JSON.

### Server Setup
1. Export from **J2B** using the shared Geyser server selector.
2. Copy into your server:
   - `kaizerj2b.mcpack` → Geyser `packs/`
   - `geyser_item_mappings.json` → Geyser `custom_mappings/`
   - `plugins/KaizerCore/bedrockhex.json` → `plugins/KaizerCore/`
3. Install **[KaizerCore](Plugin-KaizerCore)** (`plugins/`) and **[KaizerExtension](Plugin-KaizerExtension)** (Geyser `extensions/`), then restart.

---

## ภาษาไทย

**J2B Pack Converter** คือระบบแปลงแพ็ก Java → Bedrock และ Geyser V2 ในตัวของ KaizerHUD Studio รองรับ **CraftEngine**, **ItemsAdder**, **Nexo**, **Oraxen**, แพ็ก 1.21.4+, และโมเดล **ModelEngine 4 (`.bbmodel`)**

### ฟีเจอร์หลัก
- **อัปโหลดแล้วแปลง + เรนเดอร์ไอคอน 3D อัตโนมัติในขั้นตอนเดียว**
- **BedrockHex V2 ในตัว (OKLab RGB + ขีดเส้นใต้/ขีดฆ่า):** สแกนข้ามหน้าฟอนต์เดิมและอีโมจิอัตโนมัติ เจนแผ่น `128×128` แก้สีแตกตอนย่อหน้าต่าง (`MCPE-184059`) พร้อมชุดสี Core ASCII 64 สีฐาน, Small Caps 34 สีฐาน (ตัดหน้าเต็มความกว้าง Hangul/Myanmar ออกแล้ว), สัญลักษณ์ 12–16 สีฐาน และชุดอักษร **ขีดเส้นใต้ (`<underlined>`) + ขีดฆ่า (`<strikethrough>`)** พร้อมส่งออก `bedrockhex.json`
- **ModelEngine 4 แบบ 1 Entity ต่อตัว (`.bbmodel`):** ลดอาการแลค 30–45 เท่า พร้อมแอนิเมชันครบทุกกระดูก, `partvis` และเอฟเฟกต์ตีตัวแดง
- **Custom Elytra (2D นิ่ง / 2D อนิเมชัน / 3D อนิเมชัน + ไอคอนช่องเสื้อเกราะ):** ไม่ซ้อนปีกเทา Vanilla และร่อนแบบ Bedrock แท้ 100%
- **หอก 2D คัสตอมแบบ Pure-RP (ไม่ต้องใช้ Extension):** ครบทั้งท่าถือ คลิกซ้ายแทง และคลิกขวาชาร์จหมุน
- **เฟอร์นิเจอร์ Display Entity & โฮโลแกรม:** รองรับ CraftEngine/IA/Nexo, ลูกโลกหมุน 3D, กรองเปลือก outline กลับด้าน, ซ่อนหัว Shulker Hitbox, MoreRows, และลดขนาดแพ็กแบบไม่เสียความคมชัด ~85%

### การติดตั้งบนเซิร์ฟเวอร์
1. กด **Export** จากแท็บ **J2B**
2. นำ `kaizerj2b.mcpack` ใส่ `packs/`, `geyser_item_mappings.json` ใส่ `custom_mappings/`, และ `bedrockhex.json` ใส่ `plugins/KaizerCore/`
3. ลง **[KaizerCore](Plugin-KaizerCore)** ใน `plugins/` และ **[KaizerExtension](Plugin-KaizerExtension)** ใน `extensions/` ของ Geyser แล้วรีสตาร์ตเซิร์ฟเวอร์
