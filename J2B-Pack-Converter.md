# J2B Pack Converter (Java → Bedrock + Geyser V2)

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**J2B Pack Converter** is KaizerHUD Studio's built-in compiler that turns Java Edition resource packs, custom-content plugin configs, and ModelEngine 4 `.bbmodel` blueprints into compact, high-fidelity **Bedrock `.mcpack`** + **Geyser V2** mappings.

> **No PC?** See **[Plugin: KaizerConverter](Plugin-KaizerConverter)** to run full J2B, `.bbmodel`, dialogue, and HUD conversion directly on your Minecraft server via `/kconvert`.

### Supported Input Sources
- **CraftEngine** (items, blocks, armor, templates, furniture, fonts/emojis, GUI overlays, `minecraft:` namespace models)
- **ItemsAdder / Nexo / Oraxen** (custom items, blocks, armor, furniture, fonts, GUIs)
- **Vanilla Java 1.21.4+ packs** (`assets/*/items/*.json` modern `item_model` definitions, composite models, paletted permutations, animated `.mcmeta` textures)
- **ModelEngine 4 & BetterModel 3.x** (`.bbmodel` blueprints / `BetterModel/build/` — auto-detected or added manually)
- **MMOItems configs** (include the whole `plugins/MMOItems/` folder for custom item tooltip auto-detection & live samples)
- **Bedrock Pack Merging** (deep-merges existing `.mcpack` / `.zip` packs while preserving registries)

### Core Capabilities

1. **1-Step Auto Convert & 3D WebGL Icon Rendering**
   - Drop a `.zip` or folder and J2B runs **Scan → Convert → Render 3D WebGL Icons** automatically, generating crisp inventory icons for 3D models.
2. **Built-in BedrockHex V2 (`bedrock_hex.rs`) — RGB Gradients**
   - Scans all existing `font/glyph_XX.png` sheets in converted & merged packs, automatically skipping occupied pages, Emoji PUA (`E0–F8`), Thai (`0E`), CJK/Hangul, and RTL pages.
   - Generates native **`128×128` (`8×8` px/char)** proportional font sheets (fixing Bedrock's `MCPE-184059` windowed/GUI-scale RGB split bug with 4× less VRAM):
     - **Core ASCII:** up to 64 High-Key Bright-Shell base colors (~1,344+ RGB shades in OKLab)
     - **Small Caps (`ᴀ–ᴢ`):** up to 34 base colors
     - **Server Symbols:** up to 12–16 base colors
     - Exports `plugins/KaizerCore/bedrockhex.json` automatically inside the server `.zip`.
3. **Native 1-Entity ModelEngine 4 & BetterModel 3.x Compiler (`bbmodel.rs`)**
   - Compiles each `.bbmodel` into a single native Bedrock `kaizer_meg:<model_id>` entity (1 stitched atlas, full bone hierarchy, Blockbench `< 5.0` & `>= 5.0` keyframe sign handling, Catmull-Rom spline baking, `step` keyframes, `partvis` bitmasks, and RenderDragon `overlay_color` red hurt flash via `kaizer:tint`).
   - Deterministic 8-char FNV-1a path shortening (`<= 41` chars) avoids Bedrock's 80-char drop limit on long VFX names.
   - Pairs with `KaizerExtension` (`ModelEntityRegistrar`) and `KaizerCore` (`BedrockModelBridge`) to reduce mob/VFX entities 30–45×.
4. **Custom Elytra System (2D Static, 2D Animated & 3D Animated + Chest-Slot Icon UI)**
   - Detects chest gliders (`minecraft:elytra` / `equippable` gliders), renders 2D static, 2D flipbook-animated, and full 3D animated wings directly on `minecraft:player` with zero vanilla gray Elytra overlap, emits `kaizer_elytras.json`, and overrides chest-slot JSON UI so custom Elytra icons appear in the armor slot.
   - Pairs with `KaizerExtension` (`ElytraPropertyRegistrar`) and `KaizerCore` (`BedrockElytraBridge`) while preserving 100% native Bedrock gliding physics.
5. **Pure-RP 2D Custom Spear Animations (Zero Extension Required)**
   - Emits pure resource-pack Bedrock 2D custom spear attachables, animations, and conditional `player.animation_controllers.json` (`has_2d_spears`) supporting hold pose, left-click jab/stab, and right-click hold spin/charge/fatigue.
   - Adds Geyser V2 `minecraft:consumable` (`consume_seconds: 1000.0`, `animation: "none"`) + `minecraft:use_effects` (`speed_multiplier: 1.0`) so Bedrock right-click charge & sprint-jousting work natively on Geyser 2.12+.
6. **Universal Display Entity & Furniture Assets (`pack.rs`, `geometry.rs`)**
   - Injects `kaizer:item_display` with full `T * L * S * R` MoLang transforms, **60fps client-side billboard** (`kaizer:bb`: `FIXED / VERTICAL / HORIZONTAL / CENTER` via `q.camera_rotation`), **vanilla/custom calibration** (`kaizer:mode`: custom attachables, vanilla blocks, vanilla flat items, vanilla swords/tools), and `kaizer:tint`.
   - Automatically filters negative-volume inverted backface-outline cubes (`dx * dy * dz < -1e-6`) so Blockbench outline shells don't obscure inner 3D models on Bedrock.
   - Injects invisible Shulker hitbox hiding (so furniture collision shulkers never poke out) and unified **MoreRows** (`ui/chest_screen.json`) support.
7. **Fast Parallel Conversion (~6× faster) & Ongoing Model Texture Optimization**
   - Multi-core texture saving and cached parallel BedrockHex color search convert large packs (148 MB / 1,700 items) ~6× faster (~220 s → ~32 s).
   - `v1.2.0` adds an initial model texture optimization pass (~10–20% smaller model textures with zero visual quality loss, with further size optimizations planned for upcoming releases), on top of transparent RGB zeroing, repeated-frame deduplication, and compact JSON.

### Custom Item Tooltips (Tooltip tab)
Packs like **MMOItems / ItemsAdder / Nexo / Oraxen** draw framed tooltip cards on Java by putting wide font glyphs (top, middle, section headers, bottom) at the start of the item name and every lore line. Bedrock cannot do that with fonts, so J2B rebuilds the card with JSON UI — **pixel for pixel** — together with KaizerCore.

1. Scan the pack. **For MMOItems tooltips, include the whole `plugins/MMOItems/` folder (everything inside it)** in your zip, or add it via **+ Folder** / **+ Item Configs…** in the Tooltip tab — J2B reads item names/lore and `font_images` automatically to detect exact glyph positions, text indents, row counts, and live sample previews.
2. The **Tooltip** tab shows **Java** and **Bedrock** side by side. Untick parts you don't want, fix a part's role or X if needed, and set **Rows** to the longest tooltip you use.
3. Export as usual. Install **KaizerCore 1.1.0+** with PacketEvents (`bedrock.custom-tooltips: true`, on by default). It rewrites items **only in packets to Bedrock players**: it removes the art glyphs and adds an invisible row header that the pack reads.
4. **Calibrate once in game** if lines drift: change **Bedrock Line Padding**, **Text X/Y** and **Cursor X/Y** in the tab, then re-export.

| | Typical font-art Bedrock pack | J2B Tooltip |
|---|---|---|
| Card built from | one image per item, matched by name | the same art strips as Java, row by row |
| New items | edit the pack again | work automatically |
| Controls per slot | grows with every item (lag when opening chests) | fixed `rows + 8` |

Notes: players in **Creative** mode see the plain tooltip (their items are never rewritten). Touch / controller players get the card in the "selected item" popup.

### Server Installation
1. Export from **J2B** (choose your Geyser server platform in the shared selector — e.g. `Spigot / Paper`, `Velocity`, `BungeeCord`).
2. **Single-server (`Geyser-Spigot`):**
   - `kaizerj2b.mcpack` → `plugins/Geyser-Spigot/packs/`
   - `geyser_item_mappings.json` (and block mappings if present) → `plugins/Geyser-Spigot/custom_mappings/`
   - `plugins/KaizerCore/bedrockhex.json` → `plugins/KaizerCore/`
   - Install **`KaizerCore-1.1.1.jar`** in `plugins/` (recommended: PacketEvents 2.14+) and **`KaizerExtension-1.0.3.jar`** in `plugins/Geyser-Spigot/extensions/`, then restart.
3. **Velocity Proxy (`Geyser-Velocity`):**
   - On **Velocity**: put `kaizerj2b.mcpack` in `plugins/Geyser-Velocity/packs/`, mappings in `custom_mappings/`, **`KaizerProxy-1.0.0.jar`** in Velocity `plugins/`, **`KaizerExtension-1.0.3.jar`** in `plugins/Geyser-Velocity/extensions/`, and set **`send-floodgate-data: true`** in `plugins/floodgate/config.yml`.
   - On **every backend**: put **`KaizerCore-1.1.1.jar`** + `floodgate-spigot.jar` in `plugins/`, copy **`plugins/floodgate/key.pem`** from Velocity into each backend's `plugins/floodgate/`, copy `bedrockhex.json` to `plugins/KaizerCore/`, and copy `kaizerj2b.mcpack` to **`plugins/KaizerCore/packs/`** (included automatically in the Velocity J2B bundle). See [Plugin: KaizerProxy (Velocity)](Plugin-KaizerProxy).

---

## ภาษาไทย

**J2B Pack Converter** คือตัวแปลงแพ็ก Java → Bedrock และ Geyser V2 ในตัวของ KaizerHUD Studio ที่แปลงแพ็กไอเท็ม บล็อก ชุดเกราะ ปีก หอก เฟอร์นิเจอร์ ฟอนต์ GUI และโมเดล ModelEngine 4 (`.bbmodel`) ให้ใช้งานบน Bedrock ได้ครบและขนาดเล็ก

### แหล่งข้อมูลที่รองรับ
- **CraftEngine** (ไอเท็ม, บล็อก, ชุดเกราะ, template, เฟอร์นิเจอร์, ฟอนต์/อีโมจิ, GUI, โมเดล namespace `minecraft:`)
- **ItemsAdder / Nexo / Oraxen** (ไอเท็ม, บล็อก, ชุดเกราะ, เฟอร์นิเจอร์, ฟอนต์, GUI)
- **แพ็ก Java 1.21.4+ มาตรฐาน** (`items/*.json`, composite model, paletted permutations, อนิเมชัน `.mcmeta`)
- **ModelEngine 4 & BetterModel 3.x** (`.bbmodel` / `BetterModel/build/` ตรวจจับอัตโนมัติหรือเพิ่มเองได้)
- **คอนฟิก MMOItems** (แนะนำให้ใส่โฟลเดอร์ `plugins/MMOItems/` มาทั้งโฟลเดอร์ทุกอย่างข้างใน เพื่อให้ระบบตรวจจับและพรีวิว Custom Tooltip ได้แม่นยำ)
- **รวมแพ็ก Bedrock (Deep Merge)** รวม `.mcpack` เดิมเข้าด้วยกันโดยไม่ทับ Registry

### ความสามารถหลัก

1. **แปลง + เรนเดอร์ไอคอน 3D WebGL จบในขั้นตอนเดียว** — เพิ่ม `.zip` หรือโฟลเดอร์แล้วระบบสแกน แปลง และเรนเดอร์ไอคอน 3D ให้พร้อมกด Export ทันที
2. **BedrockHex V2 ในตัว (`bedrock_hex.rs`) — สี RGB ไล่เฉดบน Bedrock**
   - สแกนและข้ามหน้าฟอนต์ที่มีคนใช้แล้ว, Emoji PUA (`E0–F8`), ภาษาไทย (`0E`), CJK/Hangul อัตโนมัติ
   - สร้างแผ่นฟอนต์มาตรฐาน **`128×128`** แก้บั๊กสีแตกตอนย่อหน้าต่าง (`MCPE-184059`) และประหยัด VRAM 4 เท่า พร้อมชุดสี Core ASCII 64 สีฐาน (~1,344+ เฉด), Small Caps 34 สีฐาน (ตัดหน้าเต็มความกว้าง Hangul/Myanmar ออกแล้ว) และสัญลักษณ์ 12–16 สีฐาน
   - ส่งออก `plugins/KaizerCore/bedrockhex.json` ให้อัตโนมัติ
3. **คอมไพล์ ModelEngine 4 & BetterModel 3.x เป็น 1 Entity แท้ (`bbmodel.rs`)** — แปลง `.bbmodel` เป็น `kaizer_meg:<model_id>` 1 ตัวต่อมอนสเตอร์/VFX พร้อมแอนิเมชันทุกกระดูก, Catmull-Rom, `partvis` และเอฟเฟกต์ตีตัวแดงบน RenderDragon ลดอาการแลค 30–45 เท่า
4. **Custom Elytra (2D นิ่ง, 2D อนิเมชัน, 3D อนิเมชัน + ไอคอนช่องเสื้อเกราะ)** — แสดงปีกคัสตอมบนผู้เล่นโดยไม่ซ้อนกับปีกสีเทา Vanilla และร่อนแบบ Bedrock แท้ 100%
5. **แอนิเมชันหอก 2D คัสตอมแบบ Pure-RP (ไม่ต้องใช้ Extension)** — ครบทั้งท่าถือ คลิกซ้ายแทง และคลิกขวาค้างหมุน/ชาร์จ/พุ่งแทง ผ่าน Geyser V2 `use_modifiers`
6. **ระบบ Display Entity / เฟอร์นิเจอร์ / โฮโลแกรม (`pack.rs`, `geometry.rs`)** — ใส่ `kaizer:item_display` พร้อม Billboard 60fps (`kaizer:bb`), โหมดปรับมุมบล็อก/ไอเท็ม (`kaizer:mode`), กรองเปลือก outline กลับด้าน (`dx * dy * dz < -1e-6`), ซ่อนหัว Shulker Hitbox, และ MoreRows
7. **แปลงเร็วขึ้น ~6 เท่า + เริ่มเฟสแรก Optimize ขนาด Texture โมเดล (~10–20%)** — บันทึก texture และคำนวณสี BedrockHex ด้วย CPU ทุก core (แพ็ก 148 MB จาก ~220s เหลือ ~32s) และใน `v1.2.0` ลดขนาด texture ของโมเดลลง ~10–20% โดยไม่เสียความคมชัด (และจะ Optimize เพิ่มเติมในเวอร์ชันถัดๆ ไป)

### Tooltip ไอเทมแบบกำหนดเอง (แท็บ Tooltip)
pack อย่าง **MMOItems / ItemsAdder / Nexo / Oraxen** วาดการ์ด tooltip บน Java ด้วย glyph ฟอนต์กว้าง ๆ (หัว, กลาง, หัวข้อย่อย, ท้าย) ไว้หน้าชื่อไอเทมและทุกบรรทัด lore ซึ่ง Bedrock ทำด้วยฟอนต์แบบนั้นไม่ได้ J2B จึงสร้างการ์ดใหม่ด้วย JSON UI ร่วมกับ KaizerCore ให้ **ตรงทุกพิกเซล**

1. สแกน pack **สำหรับ MMOItems แนะนำให้ใส่โฟลเดอร์ `plugins/MMOItems/` มาทั้งโฟลเดอร์ (ทุกอย่างข้างใน)** ลงใน zip เดียวกัน หรือกดเพิ่มผ่าน **+ Folder** / **+ Item Configs…** ในแท็บ Tooltip เพื่อให้ระบบตรวจจับตำแหน่ง glyph, ระยะย่อหน้า, จำนวนแถว และพรีวิวไอเทมจริงให้อัตโนมัติ
2. แท็บ **Tooltip** แสดง **Java** กับ **Bedrock** เทียบกัน ติ๊กออกชิ้นที่ไม่ใช้ แก้บทบาทหรือ X ของชิ้นได้ และตั้ง **Rows** ให้เท่ากับ tooltip ที่ยาวที่สุด
3. Export ตามปกติ แล้วติดตั้ง **KaizerCore 1.1.0+** พร้อม PacketEvents (`bedrock.custom-tooltips: true` เปิดอยู่แล้ว) ปลั๊กอินจะแก้ไอเทม **เฉพาะในแพ็กเก็ตที่ส่งให้ผู้เล่น Bedrock** โดยเอา glyph ภาพออกและใส่หัวข้อมูลแถวที่มองไม่เห็นให้ pack อ่าน
4. **ปรับเทียบในเกมครั้งเดียว** ถ้าบรรทัดเหลื่อม: แก้ **Bedrock Line Padding**, **Text X/Y** และ **Cursor X/Y** ในแท็บแล้ว export ใหม่

| | pack Bedrock แบบวาดด้วยฟอนต์ทั่วไป | J2B Tooltip |
|---|---|---|
| การ์ดสร้างจาก | ภาพ 1 รูปต่อไอเทม จับคู่ด้วยชื่อ | แถบภาพชุดเดียวกับ Java ทีละแถว |
| ไอเทมใหม่ | ต้องแก้ pack ใหม่ | ใช้ได้เลยอัตโนมัติ |
| control ต่อช่อง | เพิ่มทุกครั้งที่เพิ่มไอเทม (แลคตอนเปิดกล่อง) | คงที่ `rows + 8` |

หมายเหตุ: ผู้เล่นโหมด **Creative** จะเห็น tooltip ธรรมดา (ไอเทมของเขาจะไม่ถูกแก้) ส่วนผู้เล่นจอสัมผัส / คอนโทรลเลอร์จะเห็นการ์ดในหน้าต่าง "ไอเทมที่เลือก"

### การติดตั้งบนเซิร์ฟเวอร์
1. กด **Export** จากแท็บ **J2B** (เลือกแพลตฟอร์ม Geyser ให้ตรงกับเซิร์ฟ เช่น `Spigot / Paper` หรือ `Velocity`)
2. **เซิร์ฟเดี่ยว (`Geyser-Spigot`):** วาง `kaizerj2b.mcpack` ใน `plugins/Geyser-Spigot/packs/`, `geyser_item_mappings.json` ใน `custom_mappings/`, `bedrockhex.json` ใน `plugins/KaizerCore/` และใส่ **`KaizerCore-1.1.1.jar`** ใน `plugins/` + **`KaizerExtension-1.0.3.jar`** ใน `extensions/` ของ Geyser แล้วรีสตาร์ต
3. **Velocity Proxy (`Geyser-Velocity`):** ฝั่ง Velocity วาง `kaizerj2b.mcpack`, `custom_mappings`, **`KaizerProxy-1.0.0.jar`**, **`KaizerExtension-1.0.3.jar`** และตั้ง **`send-floodgate-data: true`** ใน `plugins/floodgate/config.yml` ส่วนฝั่ง Backend ทุกเครื่องลง **`KaizerCore-1.1.1.jar`**, `floodgate-spigot.jar`, ก๊อปปี้ **`plugins/floodgate/key.pem`** จาก Velocity มาวางทับ, วาง `bedrockhex.json` และก๊อปปี้ `kaizerj2b.mcpack` ใส่ใน **`plugins/KaizerCore/packs/`** (J2B Export สำหรับ Velocity ใส่มาให้ใน zip อัตโนมัติ) ดูคู่มือเต็มที่ [Plugin: KaizerProxy (Velocity)](Plugin-KaizerProxy)
