# Plugin: KaizerConverter (Zero-PC Server-Side Auto-Converter)

[English](#english) · [ภาษาไทย](#ภาษาไทย)

> **No computer? No problem.** Drop `KaizerConverter-1.0.0.jar` onto your Minecraft server, run **`/kconvert`**, and your host automatically converts your existing Java resource packs, 3D models, dialogues, and HUDs into Bedrock `.mcpack` + Geyser V2 mappings — **100% pure Java, zero GPU, zero external host**.

---

## English

### Overview

**KaizerConverter** (`1.0.0`) is a companion plugin for Paper / Purpur / Folia (`1.21.x–26.x`, Java 21+) designed for server owners who manage their servers from a phone, tablet, or web hosting panel without running the desktop **KaizerHUD Studio** app.

It scans your server's `plugins/` folder, detects what is already installed, and converts everything asynchronously in pure Java:

| Module | Auto-Detected Sources | Generated Output |
|---|---|---|
| **J2B Resource Packs & Headless 3D Icons** | **CraftEngine**, **ItemsAdder**, **Nexo**, **Oraxen**, or any `.zip` dropped in `plugins/KaizerConverter/input/` | `kaizerj2b.mcpack` + `geyser_item_mappings.json` + `geyser_block_mappings.json` |
| **3D Entity Models (`.bbmodel`)** | **BetterModel** (`models/*.bbmodel`), **ModelEngine 4** (`blueprints/*.bbmodel`) | Single-entity Bedrock `kaizer_meg:*` models + `kaizer_models.json` inside `kaizerj2b.mcpack` |
| **Chest GUIs, Tooltips, Emojis & RGB** | Java fonts, chest GUI overlays, server plugin YAMLs | Auto-aligned `ui/chest_screen.json`, Custom Tooltips (`kaizer_tooltips.json` + `ui/ui_common.json`), Emoji/Icon font sheets, and **BedrockHex V2** (`bedrockhex.json` + `font/glyph_*.png`) |
| **NPC Dialogues** | **LuxDialogues** (`plugins/LuxDialogues/Dialogues/`) | `plugins/KaizerCore/dialogues/*.yml` + `KaizerDialogue_kzdlg.mcpack` |
| **Universal Multi-Plugin HUD Engine** | **BetterHud**, **MythicHUD**, **HappyHUD** | `plugins/KaizerCore/hud/hud.yml` + `custom_hud.mcpack` (5 vanilla bars + unlimited custom RPG bars via `placeholder`/`listeners/*.yml`, 4 fill directions, flipbook strips, `scale:`, 6 condition operators, 9-slot custom hotbar, mobile inventory button, live 3D player head) |

### Full J2B Feature Parity
- **Pure Java Headless 3D Renderer** (`BufferedImage` + `Graphics2D`, zero OpenGL/GPU) for 2D/3D items and isometric 3D block icons.
- **Items & Combat:** 1.21.4+ client items (`assets/<ns>/items/*.json`), legacy & `range_dispatch` CMD (MMOItems / IA-to-CE), multi-frame animated textures, Java-style tip-down 1st-person sword swing, bow pull, trident raise, and **2D/3D custom Spears** (jab, hold-charge, couched-lance, recoil).
- **Armor, Wings & Custom Elytras:** 2D custom armor, offhand 3D wings/cosmetics, and 2D/3D custom Elytras with `kaizer_elytras.json` + `attachables/elytra.json` + `minecraft:elytra` Geyser icons (keeping 100% native Bedrock gliding).
- **Custom Blocks & Furniture:** Cross crops/flowers, multi-face cubes, custom 3D blocks, `kaizer:item_display` furniture, plus built-in **Vanilla Block Geometry Templates** (`anvil`, `trapdoor`, `door`, `stairs`, `slab`, `fence`, `wall`, `button`, `pressure_plate`, `cactus`, `glazed_terracotta`, `torch`, `lantern`) with matched unrotated `selection_box` & `collision_box`.
- **SHA-256 Incremental Cache:** Unchanged modules are automatically skipped (`plugins/KaizerConverter/cache.json`); run `/kconvert force` to rebuild everything.

### Requirements (Including Floodgate!)

- **Required on Backend (`Paper / Purpur / Folia 1.21.x–26.x`, Java 21+):**
  - `KaizerCore` (`1.1.2+`)
  - `KaizerConverter` (`1.0.0+`)
  - **`Floodgate`** *(required so `KaizerCore` can detect Bedrock players for HUD, Dialogues, Tooltips, Custom Elytra, 3D Models, Furniture, and BedrockHex)*
  - `Geyser 2.12+` *(either `Geyser-Spigot` on a single server, or `Geyser-Velocity` on a proxy)*
- **Recommended on Backend:** `PacketEvents 2.14+` and `PlaceholderAPI`
- **Recommended on Geyser:** `KaizerExtension` (`1.0.3+`) in Geyser's `extensions/` folder

### Installation

#### Option A — Single Server (Paper / Purpur / Folia + Geyser-Spigot)
1. Put `Geyser-Spigot`, **`floodgate-spigot`**, `KaizerCore-*.jar`, and `KaizerConverter-*.jar` into `plugins/`.
2. Put `KaizerExtension-*.jar` into `plugins/Geyser-Spigot/extensions/`.
3. Start the server and run **`/kconvert`** in console or in-game.
4. `KaizerConverter` writes the generated `.mcpack` and `custom_mappings/*.json` files straight into `plugins/Geyser-Spigot/` and automatically reloads `KaizerCore`.
5. **Restart the server once** so Geyser loads the updated `.mcpack` and `custom_mappings`.

#### Option B — Velocity Proxy Network (Backend Paper + Geyser-Velocity)
1. **On Backend (Paper / Purpur / Folia):** put **`floodgate-spigot`**, `KaizerCore-*.jar`, and `KaizerConverter-*.jar` into `plugins/` (plus `PacketEvents` & `PlaceholderAPI`).
2. **On Velocity Proxy:** put `Geyser-Velocity`, **`floodgate-velocity`**, and upgraded **`KaizerProxy-*.jar`** into `plugins/`, plus `KaizerExtension-*.jar` into `plugins/Geyser-Velocity/extensions/`.
3. **Configure Floodgate (Required!):**
   - On **Velocity**, open `plugins/floodgate/config.yml` and set:
     ```yaml
     send-floodgate-data: true
     ```
   - Copy **`plugins/floodgate/key.pem`** from **Velocity** into **`plugins/floodgate/key.pem`** on every backend server (replace the auto-generated `key.pem`) so Floodgate recognizes Bedrock players on the backend.
4. Start both servers, keep at least 1 player online (so the Velocity plugin messaging channel is active), and run **`/kconvert`** on the backend.
5. `KaizerConverter` automatically streams `kaizerj2b.mcpack`, `custom_hud.mcpack`, `KaizerDialogue_kzdlg.mcpack`, `geyser_item_mappings.json`, and `geyser_block_mappings.json` straight into `Geyser-Velocity` via [KaizerProxy](Plugin-KaizerProxy).
6. **Restart Velocity once** so `Geyser-Velocity` loads the new packs and mappings.

### Commands & Permissions

Permission: `kaizerconverter.admin` (default: OP)

| Command | Description |
|---|---|
| `/kconvert` | Auto-detect and convert all changed modules (uses SHA-256 cache) |
| `/kconvert force` | Force full rebuild of all modules (ignores cache) |
| `/kconvert status` | Scan `plugins/` and show detected packs, `.bbmodel` count, dialogue/HUD plugins, cache status & free heap |
| `/kconvert icons` | Render custom icons only (`KaizerConverter_icons.mcpack`) |
| `/kconvert models` | Convert J2B + `.bbmodel` models |
| `/kconvert reload` | Reload `plugins/KaizerConverter/config.yml` |

### When to Use Desktop Studio vs KaizerConverter
- Use **`KaizerConverter`** when you **already have** Java resource packs, models, dialogues, or HUDs on your server and want instant 1-command Bedrock conversion without a computer.
- Use **[KaizerHUD Studio (Desktop)](Home)** when you want to **design brand-new** HUDs, Real Mouse GUI menus, RPG dialogues, or fine-tune layouts visually.

---

## ภาษาไทย

### ภาพรวม

**KaizerConverter** (`1.0.0`) คือปลั๊กอินเสริมสำหรับ Paper / Purpur / Folia (`1.21.x–26.x`, Java 21+) ที่สร้างมาเพื่อเจ้าของเซิร์ฟเวอร์ที่ **ไม่มีคอมพิวเตอร์** (ดูแลเซิร์ฟผ่านมือถือหรือหน้าเว็บโฮสต์) — แค่ลงปลั๊กอินแล้วพิมพ์ **`/kconvert`** เซิร์ฟเวอร์จะสแกนของที่มีอยู่ในโฟลเดอร์ `plugins/` แล้วแปลงเป็นไฟล์ฝั่ง Bedrock + Geyser V2 ให้อัตโนมัติ **ด้วย Pure Java 100% ไม่ต้องใช้การ์ดจอ (GPU) และไม่ต้องมีเซิร์ฟเวอร์กลาง**

| โมดูล | สแกนอัตโนมัติจาก | ไฟล์ที่สร้างให้ |
|---|---|---|
| **J2B Pack & เรนเดอร์ไอคอน 3D** | **CraftEngine**, **ItemsAdder**, **Nexo**, **Oraxen** หรือไฟล์ `.zip` ที่วางใน `plugins/KaizerConverter/input/` | `kaizerj2b.mcpack` + `geyser_item_mappings.json` + `geyser_block_mappings.json` |
| **โมเดล 3D Entity (`.bbmodel`)** | **BetterModel** (`models/*.bbmodel`), **ModelEngine 4** (`blueprints/*.bbmodel`) | แปลงเป็น 1-Entity `kaizer_meg:*` + `kaizer_models.json` อยู่ใน `kaizerj2b.mcpack` |
| **Chest GUI, Tooltip, Emoji & สี RGB** | ฟอนต์ Java, ภาพ Chest GUI, ไฟล์ YAML ของปลั๊กอินในเซิร์ฟ | `ui/chest_screen.json` จัดตำแหน่งอัตโนมัติ, Custom Tooltips (`kaizer_tooltips.json` + `ui/ui_common.json`), ฟอนต์อิโมจิ และ **BedrockHex V2** (`bedrockhex.json` + `font/glyph_*.png`) |
| **บทสนทนา NPC** | **LuxDialogues** (`plugins/LuxDialogues/Dialogues/`) | `plugins/KaizerCore/dialogues/*.yml` + `KaizerDialogue_kzdlg.mcpack` |
| **ระบบแปลง HUD อเนกประสงค์** | **BetterHud**, **MythicHUD**, **HappyHUD** | `plugins/KaizerCore/hud/hud.yml` + `custom_hud.mcpack` (หลอด Vanilla 5 ตัว + หลอด Custom RPG เช่น Mana/Stamina ไม่จำกัด, หลอด 4 ทิศ, Flipbook strip, `scale:`, เงื่อนไข 6 ตัว, Hotbar 9 ช่อง, ปุ่มเปิดช่องเก็บของมือถือ, หัวผู้เล่น 3D) |

### ฟีเจอร์หลักที่รองรับเทียบเท่าโปรแกรมคอม
- **เรนเดอร์ไอคอน 2D/3D ด้วย Pure Java** (ไม่ต้องใช้ GPU) ทั้งไอเทมและบล็อค 3D มุม Isometric
- **อาวุธและแอนิเมชันครบ:** รองรับไอเทม 1.21.4+ และ `range_dispatch` (MMOItems), ภาพเคลื่อนไหวหลายเฟรม, ท่าตีดาบมุมมองบุคคลที่ 1 แบบ Java (ปลายดาบงุ้มลง), ง้างธนู, ยกสามง่าม, และ **หอก 2D/3D** (แทง, กดคลิกค้างชาร์จ, ท่าแทงค้าง)
- **ชุดเกราะ ปีก และ Elytra:** เกราะ 2D, ปีก 3D มือซ้าย, และปีก Elytra 2D/3D ที่เห็นไอคอนจริงทั้งใน `/ce` หีบ และช่องสวมใส่ พร้อมบินได้เหมือนของแท้ 100%
- **บล็อค Custom และเฟอร์นิเจอร์:** บล็อคดอกไม้/พืช, บล็อคหลายหน้า, บล็อค 3D, เฟอร์นิเจอร์ `item_display`, พร้อมทรงบล็อค Vanilla 3D (`anvil`, `trapdoor`, `door`, `stairs`, `slab`, `fence`, `cactus`, `glazed_terracotta` ฯลฯ) และกรอบ `selection_box` / `collision_box` ตรงบานทุกทิศ
- **แคช SHA-256 อัจฉริยะ:** ถ้าไฟล์เดิมไม่เปลี่ยนจะข้ามให้อัตโนมัติ (ใช้ `/kconvert force` เพื่อบังคับแปลงใหม่ทั้งหมด)

### ปลั๊กอินที่ต้องมี (รวมถึง Floodgate!)

- **จำเป็นฝั่งเซิร์ฟหลัก (`Paper / Purpur / Folia 1.21.x–26.x`, Java 21+):**
  - `KaizerCore` (`1.1.2+`)
  - `KaizerConverter` (`1.0.0+`)
  - **`Floodgate`** *(จำเป็นมาก เพื่อให้ `KaizerCore` รู้ว่าใครคือผู้เล่น Bedrock สำหรับแสดง HUD, บทสนทนา, Tooltip, ปีก Elytra, โมเดล 3D, เฟอร์นิเจอร์ และสี BedrockHex)*
  - `Geyser 2.12+` *(รันบนเซิร์ฟเดี่ยวหรือบน Velocity ก็ได้)*
- **แนะนำฝั่งเซิร์ฟหลัก:** `PacketEvents 2.14+` และ `PlaceholderAPI`
- **แนะนำฝั่ง Geyser:** `KaizerExtension` (`1.0.3+`) วางในโฟลเดอร์ `extensions/` ของ Geyser

### วิธีติดตั้ง

#### แบบที่ 1 — เซิร์ฟเวอร์เดี่ยว (Paper / Purpur / Folia + Geyser-Spigot)
1. วาง `Geyser-Spigot`, **`floodgate-spigot`**, `KaizerCore-*.jar` และ `KaizerConverter-*.jar` ในโฟลเดอร์ `plugins/`
2. วาง `KaizerExtension-*.jar` ใน `plugins/Geyser-Spigot/extensions/`
3. เปิดเซิร์ฟเวอร์แล้วพิมพ์ **`/kconvert`**
4. ปลั๊กอินจะส่ง `.mcpack` และ `custom_mappings/*.json` เข้า `plugins/Geyser-Spigot/` และรีโหลด `KaizerCore` ให้อัตโนมัติ
5. **รีสตาร์ทเซิร์ฟเวอร์ 1 รอบ** เพื่อให้ Geyser โหลดแพ็กใหม่

#### แบบที่ 2 — เซิร์ฟเวอร์ Velocity (Backend Paper + Geyser-Velocity)
1. **ฝั่ง Backend (Paper / Purpur / Folia):** วาง **`floodgate-spigot`**, `KaizerCore-*.jar` และ `KaizerConverter-*.jar` ใน `plugins/` (พร้อม `PacketEvents` และ `PlaceholderAPI`)
2. **ฝั่ง Velocity:** วาง `Geyser-Velocity`, **`floodgate-velocity`** และ **`KaizerProxy-*.jar`** (เวอร์ชันอัปเกรด) ใน `plugins/` และวาง `KaizerExtension-*.jar` ใน `plugins/Geyser-Velocity/extensions/`
3. **ตั้งค่า Floodgate (สำคัญมาก!):**
   - บน **Velocity** เปิดไฟล์ `plugins/floodgate/config.yml` แล้วตั้งค่าเป็น:
     ```yaml
     send-floodgate-data: true
     ```
   - ก๊อปปี้ไฟล์ **`plugins/floodgate/key.pem`** จากฝั่ง **Velocity** ไปวางทับที่ **`plugins/floodgate/key.pem`** บนทุกเซิร์ฟ Backend ให้ตรงกัน (แทนที่ไฟล์เดิมที่เซิร์ฟสร้างเอง) เพื่อให้ Floodgate ตรวจจับผู้เล่น Bedrock ได้
4. เปิดเซิร์ฟทั้งคู่ (ต้องมีผู้เล่นออนไลน์อยู่ 1 คนเพื่อให้ช่องส่งข้อมูล Velocity ทำงาน) แล้วพิมพ์ **`/kconvert`** ฝั่ง Backend
5. `KaizerConverter` จะสตรีมไฟล์ `.mcpack` และ `geyser_*_mappings.json` ส่งเข้า `Geyser-Velocity` ผ่าน [KaizerProxy](Plugin-KaizerProxy) ให้อัตโนมัติ
6. **รีสตาร์ทแค่ Velocity 1 รอบ** เพื่อให้ Geyser โหลดไฟล์ใหม่

### คำสั่งและสิทธิ์

สิทธิ์: `kaizerconverter.admin` (ค่าเริ่มต้น: OP)

| คำสั่ง | การทำงาน |
|---|---|
| `/kconvert` | สแกนและแปลงเฉพาะส่วนที่มีการเปลี่ยนแปลง (ใช้แคช SHA-256) |
| `/kconvert force` | บังคับแปลงใหม่ทั้งหมด (ไม่สนแคช) |
| `/kconvert status` | ตรวจดูปลั๊กอินแพ็ก, จำนวน `.bbmodel`, ปลั๊กอิน Dialogue/HUD, สถานะแคช และแรมคงเหลือ |
| `/kconvert icons` | แปลงเฉพาะไอคอน (`KaizerConverter_icons.mcpack`) |
| `/kconvert models` | แปลง J2B + โมเดล `.bbmodel` |
| `/kconvert reload` | โหลด `plugins/KaizerConverter/config.yml` ใหม่ |
