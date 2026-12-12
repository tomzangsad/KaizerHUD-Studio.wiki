# GUI Studio Guide

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

Design interactive **mouse-driven menus** once in **GUI Studio** (switch using the **GUI** tab on the top bar or **File → Switch to GUI Studio**) and export for **both Java and Bedrock**:

- **Java (`KaizerCore 1.1.2+`):** Choose per page between **Real mouse** (Minecraft `1.21.6+` native Dialog window with a real cursor, blurred background, 4× crisp static layers, inline pixel controls, and 3D custom/vanilla icons — falls back to Hologram automatically on older clients) or **Hologram** (`TextDisplay` floating panels + PacketEvents camera-locked cursor).
- **Bedrock (`KaizerCore 1.1.2+`):** Real mouse pages render as **Bedrock Dynamic HUD** overlays (zero-flicker Windows & Mobile touch UI with auto-hidden 9-slot hotbar, translucent backdrop, customizable 9-slice multi-line tooltips, crisp Thai/thin-script rendering, in-place tab switching, and RGB hex gradients); Hologram pages render via `ui/server_form.json` `SimpleForm`.

---

### 1. Canvas Size & Full Screen

- **Default page size:** `640 × 360` with **Full screen** enabled (`480×270` recommended if designing 1:1 for Bedrock).
- Pages wider than `480 × 270` are **automatically scaled down for Bedrock** (`75%` for `640×360` → `480×270`) on export while keeping Java at full resolution.
- Keep **Full screen** consistent across linked menu pages (the editor warns if pages mix Full screen and windowed modes).

### 2. Supported Elements

| Element | Shortcut | Details |
|---|---|---|
| **Panel / Image** | `I` (`Shift+I` picture) | Ready-made styled frame (**Panel / Shape / Icon / Picture** in Properties), **UI Presets** (Bedrock Ore UI style + custom 9-slice folder import), or static/animated PNG/GIF |
| **Button** | Toolbar | Pre-styled buttons with auto hover/off states & contrast labels, tooltips, sound, `closeOnClick`, and Actions |
| **Text** | Toolbar | PlaceholderAPI & `{variable}` text, color, scale, shadow, alignment (`left` / `center` / `right`) |
| **Inline Controls & Input** | Toolbar | Pixel-styled **Slider**, **Stepper**, **Segmented**, **Dropdown**, **Switch** (separate On/Off actions), **Checkbox**, **Item Picture**, and native **Input Box** (remembers choices across rejoin/respawn) |
| **Item / 3D Model** | `K` | Minecraft items/blocks, custom plugin items (`itemsadder:`, `nexo:`, `oraxen:`, `craftengine:` — one-click **Import plugins folder…**), `ModelEngine` / `BetterModel` 3D models, or live equipment (`slot:head`, `slot:hand`). Minecraft assets auto-download on first run (~41 MB once). |
| **Player Head** | `H` | Live skin head (`%player_name%` or any player/PAPI name, hat layer toggle) |
| **Player Model** | `L` | Java: real **3D Mannequin entity** (`Paper 1.21.9+`) wearing the player's actual armor/hand items, or flat pixel fallback. Bedrock: `paper_doll_renderer` with `drag` / `gesture_x` turning. Turn modes: `none`, `spin`, `cursor`, `mouse`, `drag`. |

### 3. Button Actions

Add one or more actions per button (supports PlaceholderAPI placeholders):
- `player:<command>` *(or plain command without prefix)* — runs command as the player
- `console:<command>` — runs command from server console
- `open:<menu_id>` — navigates to another menu page in the same project
- `close` — closes the menu
- `message:<text>` — sends chat message to the player
- `sound:<id>[;vol;pitch]` — plays sound effect
- `server:<name>` — transfers player across BungeeCord / Velocity proxy
- `playertime:day|noon|sunset|night|midnight|reset` · `playerweather:clear|rain|reset` — per-player time/weather
- `sk:<name>[:<arg>]` · `<addon_prefix>:<sub>[:<arg>]` — trigger custom [Skript or Java Addon](Addons-and-Skript) logic (Java + Bedrock)

### 4. Ready-Made Templates (`M`), Smart Blocks & Motion Animations

- **Complete Sets (`M` → Complete Sets):** Includes **Kaizer Market (`/market`)** with live **zAuctionHouse v4** integration & 3D purchase confirmation (`market_confirm`), **Kaizer Shop + Settings (`/kshop`, `/ksettings`)** with 6 categories / 120 Vault Buy & Sell items, **Real Mouse Market + Settings**, plus 14 single-page layouts × 23 color kits.
- **Smart Blocks (Live Preview):** Product Grid, Settings Card, Sidebar / Tabs, Header Bar, Shop Item Card, and **Confirm Page** (Buy/Sell or Yes/No).
- **Motion Animations:** Attach `open`, `intro`, `loop`, `hover`, and `press` keyframe animations to menus and elements, and test everything interactively with **Preview (`P`)**.

### 5. Import / Download JSON Projects & Export (`Ctrl+E`)

- **Share & Reuse Projects:** Use **`File → Download JSON Project`** to export a `.json` project file, or click **`Import .json…`** inside **Open GUI Project** (`Ctrl+O`) / **`File → Import JSON Project…`** to open any shared `.json` template or addon UI project.
- **Bedrock Tooltip Style Picker (in Export):** Choose from **5 built-in 9-slice tooltip designs** (**Kaizer Slate**, **Amethyst**, **Emerald**, **Crimson**, **Frosted**) with live preview, or upload your own **Custom PNG** 9-slice tooltip frame.
- Select your Java resource pack host (`CraftEngine`, `ItemsAdder`, `Nexo`, `Oraxen`, or standalone `zip`) and export:
- `plugins/KaizerCore/gui/<namespace>/menus/<id>.yml` + `studio.yml`
- `plugins/Geyser-Spigot/packs/KaizerUI_<namespace>.mcpack` *(or Velocity/BungeeCord pack folder)*
- Java resource pack files placed into the selected plugin structure
- Install guide with exact copy/reload steps for your server (see [Plugin: KaizerCore](Plugin-KaizerCore)).

---

## ภาษาไทย

ออกแบบเมนูแบบใช้เมาส์คลิกครั้งเดียวใน **GUI Studio** (กดสลับตรงแถบ **GUI** ด้านบน หรือเมนู **File → Switch to GUI Studio**) แล้วใช้งานได้ทั้ง **Java และ Bedrock**:

- **ฝั่ง Java (`KaizerCore 1.1.2+`):** เลือกได้ต่อหน้าเมนูระหว่าง **Real mouse** (หน้าต่าง Dialog ของ Minecraft `1.21.6+` เมาส์จริง ฉากหลังเบลอ ภาพนิ่ง 4× ตัวควบคุมพิกเซล และไอคอน 3D — ตกกลับไปเป็นโฮโลแกรมอัตโนมัติบนเวอร์ชันเก่า) หรือ **Hologram** (`TextDisplay` ลอยพร้อมเคอร์เซอร์เมาส์)
- **ฝั่ง Bedrock (`KaizerCore 1.1.2+`):** หน้าโหมด Real mouse แสดงผลเป็น **Bedrock Dynamic HUD** แบบไม่กระพริบทั้ง Windows และมือถือ (ซ่อน Hotbar 9 ช่องอัตโนมัติ พื้นหลังดำโปร่งแสง Tooltip หลายบรรทัดพร้อมกรอบ 9-slice ฟอนต์ไทยคมชัด สลับแท็บสด ไล่สี RGB Hex) ส่วนโหมด Hologram แสดงผ่าน `ui/server_form.json` `SimpleForm`

---

### 1. ขนาดหน้าเมนูและโหมด Full Screen

- **ขนาดเริ่มต้น:** `640 × 360` พร้อมเปิด **Full screen** (หรือเลือก `480×270` ถ้าอยากให้สเกลเท่า Bedrock 1:1)
- หน้าเมนูที่ใหญ่กว่า `480 × 270` จะถูก **ย่อสเกลให้อัตโนมัติเฉพาะฝั่ง Bedrock** ตอน Export (เช่น `640×360` → `480×270`) โดยฝั่ง Java ยังคมชัดที่ขนาดเดิม
- ควรตั้งค่า **Full screen** ให้เหมือนกันทุกหน้าที่ลิงก์หากัน (โปรแกรมจะแจ้งเตือนหากบางหน้าไม่ตรงกัน)

### 2. Element ที่มีใน GUI Studio

| Element | คีย์ลัด | รายละเอียด |
|---|---|---|
| **Panel / Image** | `I` (`Shift+I` รูปไฟล์) | กรอบสำเร็จรูปพร้อมใช้ (**Panel / Shape / Icon / Picture**), **UI Presets** สไตล์ Bedrock Ore UI (+ นำเข้า 9-slice เองได้) หรือรูปนิ่ง/เคลื่อนไหว |
| **Button** | แถบเครื่องมือ | ปุ่มพร้อมสไตล์ในตัว สร้างภาพ hover/off และปรับสีตัวหนังสืออัตโนมัติ มี Tooltip เสียง และชุด Actions |
| **Text** | แถบเครื่องมือ | ข้อความรองรับ PlaceholderAPI และ `{variable}`, สี, ขนาด, เงา และการจัดชิด (`ซ้าย` / `กลาง` / `ขวา`) |
| **Inline Controls & Input** | แถบเครื่องมือ | **Slider**, **Stepper**, **Segmented**, **Dropdown**, **Switch** (แยก Action เปิด/ปิด), **Checkbox**, **Item Picture**, และ **Input Box** แบบหน้าต่างพิมพ์/สไลเดอร์ (จำค่าผู้เล่นได้ข้ามการเข้าเกม) |
| **Item / 3D Model** | `K` | ไอเทม/บล็อก Vanilla, ไอเทมปลั๊กอิน (`itemsadder:`, `nexo:`, `oraxen:`, `craftengine:` — กด **Import plugins folder…** ปุ่มเดียว), โมเดล `ModelEngine`/`BetterModel` หรือของสวมใส่ (`slot:head`, `slot:hand`) โหลด Minecraft assets อัตโนมัติครั้งแรก (~41 MB) |
| **Player Head** | `H` | หัวสกินผู้เล่น (`%player_name%` หรือชื่อ/PAPI ของคนอื่น, เปิด/ปิดชั้นหมวก Hat) |
| **Player Model** | `L` | ฝั่ง Java: โมเดล **Mannequin 3D จริง** (`Paper 1.21.9+`) ใส่เกราะ/ของถือตามตัวจริง (หรือโหมดแบนบนเวอร์ชันเก่า) · ฝั่ง Bedrock: `paper_doll_renderer` หมุนดูได้ (`drag` / `mouse` / `cursor` / `spin`) |

### 3. Action ของปุ่มกด

ใส่คำสั่งได้หลายบรรทัดต่อ 1 ปุ่ม (รองรับ PAPI ทุกตัว):
- `player:<คำสั่ง>` *(หรือพิมพ์คำสั่งตรงๆ ไม่มี prefix)* — ให้ผู้เล่นรันคำสั่ง
- `console:<คำสั่ง>` — ให้ Console เซิร์ฟเวอร์รันคำสั่ง
- `open:<menu_id>` — เปิดไปหน้าเมนูอื่นในโปรเจกต์เดียวกัน
- `close` — ปิดเมนู
- `message:<ข้อความ>` — ส่งข้อความแชทให้ผู้เล่น
- `sound:<id>[;vol;pitch]` — เล่นเสียงเอฟเฟกต์
- `server:<ชื่อเซิร์ฟ>` — ย้ายผู้เล่นข้ามเซิร์ฟเวอร์ (BungeeCord / Velocity)
- `playertime:day|noon|sunset|night|midnight|reset` · `playerweather:clear|rain|reset` — เปลี่ยนเวลา/อากาศเฉพาะผู้เล่นคนนั้น
- `sk:<name>[:<arg>]` · `<addon_prefix>:<sub>[:<arg>]` — เรียกทำงาน [Skript หรือ Java Addon](Addons-and-Skript) ได้ทั้ง Java และ Bedrock

### 4. เทมเพลตพร้อมใช้ (`M`), Smart Blocks และ Motion Animation

- **Complete Sets (`M` → Complete Sets):** รวม **Kaizer Market (`/market`)** เชื่อม **zAuctionHouse v4** พร้อมหน้ายืนยันซื้อ 3D (`market_confirm`), **Kaizer Shop + Settings (`/kshop`, `/ksettings`)** 6 หมวด 120 ไอเทมซื้อขายด้วย Vault, **Real Mouse Market + Settings**, และ Layout เดี่ยวอีก 14 แบบ × 23 ชุดสี
- **Smart Blocks (มีพรีวิวสด):** Product Grid, Settings Card, Sidebar / Tabs, Header Bar, Shop Item Card, และ **Confirm Page** (ซื้อ/ขาย หรือ Yes/No)
- **Motion Animations:** ตั้งค่าแอนิเมชันตอนเปิดเมนู (`open`, `intro`), วนลูป (`loop`), ชี้เมาส์ (`hover`) และกดปุ่ม (`press`) พร้อมกด **`P`** เข้าโหมด Preview ทดสอบจริงในโปรแกรม

### 5. Import / Download โปรเจกต์ JSON และ Export (`Ctrl+E`)

- **แชร์และนำเข้าโปรเจกต์:** ใช้ **`File → Download JSON Project`** เพื่อโหลดไฟล์ `.json` ออกมาแจก/แบ็กอัป หรือกดปุ่ม **`Import .json…`** ในหน้า **Open GUI Project** (`Ctrl+O`) / **`File → Import JSON Project…`** เพื่อนำเข้าไฟล์ `.json` จาก Addon หรือเทมเพลตอื่นมาแก้ต่อได้ทันที
- **ตัวเลือกดีไซน์กรอบ Tooltip ฝั่ง Bedrock (หน้า Export):** เลือกกรอบ Tooltip 9-slice ได้ **5 ธีมในตัว** (**Kaizer Slate**, **Amethyst**, **Emerald**, **Crimson**, **Frosted**) พร้อมพรีวิวสด หรืออัปโหลดรูป **Custom PNG** ของตัวเองได้
- เลือกปลายทาง Resource Pack ฝั่ง Java (`CraftEngine`, `ItemsAdder`, `Nexo`, `Oraxen`, หรือ zip แยก) แล้ว Export จะได้:
- `plugins/KaizerCore/gui/<namespace>/menus/<id>.yml` + `studio.yml`
- `plugins/Geyser-Spigot/packs/KaizerUI_<namespace>.mcpack` *(หรือโฟลเดอร์ Geyser บน Velocity/BungeeCord)*
- ไฟล์ Resource Pack ฝั่ง Java ตามปลั๊กอินที่เลือก
- สรุปขั้นตอนนำไปวางและรีโหลดบนเซิร์ฟเวอร์ (ดูเพิ่มเติมที่ [Plugin: KaizerCore](Plugin-KaizerCore))
