# GUI Studio Guide / คู่มือการใช้งาน GUI Studio

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

Design interactive **mouse-driven menus** once in **GUI Studio** (switch using the **GUI** tab on the top bar or **File → Switch to GUI Studio**) and export for **both Java and Bedrock**:

- **Java (`KaizerUI` plugin):** Renders the menu in front of the player as `TextDisplay` holograms. With **PacketEvents**, the player's camera is locked so mouse movement moves a custom cursor (left-click presses, sneak exits; without PacketEvents, the crosshair aims at buttons).
- **Bedrock (`ui/server_form.json`):** Sends a Geyser/Floodgate `SimpleForm` whose exported `.mcpack` redraws the form with your layout, custom buttons, animations, and 3D paper doll.

---

### 1. Canvas Size & Full Screen

- **Default page size:** `640 × 360` with **Full screen** enabled (`480×270` recommended if designing 1:1 for Bedrock).
- Pages wider than `480 × 270` are **automatically scaled down for Bedrock** (`75%` for `640×360` → `480×270`) on export while keeping Java at full resolution.
- Keep **Full screen** consistent across linked menu pages (the editor warns if pages mix Full screen and windowed modes).

### 2. Supported Elements

| Element | Shortcut | Details |
|---|---|---|
| **Image** | Toolbar | Static or multi-frame animated PNG/GIF |
| **Button** | Toolbar | Custom image + optional Hover image, text label, sound, `closeOnClick`, and list of Actions |
| **Text** | Toolbar | PlaceholderAPI text, color, scale, shadow, alignment (`left` / `center` / `right`) |
| **Shape** | `S` | Procedural Pixel-Art or Smooth 2D boxes/rims/wells generated right inside the editor |
| **Icon** | `O` | 2 offline icon sets + online Iconify search |
| **Item** | `K` | Minecraft items/blocks (`minecraft:...`), custom items (`itemsadder:`, `nexo:`, `oraxen:`), or live worn/held equipment (`slot:head`, `slot:hand`, etc.). Use **Insert → Download Minecraft assets…** once to fetch 3D inventory icons from Mojang. |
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

### 4. Menu from Template (`M`) & Motion Animations

- **Menu from Template (`M`):** 14 layouts (Main Menu, Shop, Warps, Server Selector, Profile, Daily Rewards, Confirm, Leaderboard, Friends, Character, Party, Duel, Wardrobe, etc.) × 23 color kits matching HUD Forge palettes. Supports generating a **linked multi-page menu set** with `/menu` and `/shop` wired automatically.
- **Motion Animations:** Attach `open`, `intro`, `loop`, `hover`, and `press` keyframe animations to menus and elements, and test everything interactively with **Preview (`P`)**.

### 5. Export (`Ctrl+E`)

Select your Java resource pack host (`ItemsAdder`, `Nexo`, `Oraxen`, or standalone `zip`) and export:
- `plugins/KaizerUI/menus/<id>.yml` + `plugins/KaizerUI/studio.yml`
- `plugins/Geyser-Spigot/packs/KaizerUI_<ns>.mcpack`
- Java resource pack files placed into the selected plugin structure
- `README_KaizerUI.txt` with exact copy/reload steps for your server (see [Plugin: KaizerUI](Plugin-KaizerUI)).

---

## ภาษาไทย

ออกแบบเมนูแบบใช้เมาส์คลิกครั้งเดียวใน **GUI Studio** (กดสลับตรงแถบ **GUI** ด้านบน หรือเมนู **File → Switch to GUI Studio**) แล้วใช้งานได้ทั้ง **Java และ Bedrock**:

- **ฝั่ง Java (ปลั๊กอิน `KaizerUI`):** แสดงเมนูเป็น `TextDisplay` hologram ลอยหน้าผู้เล่น หากมี **PacketEvents** จะล็อคกล้องแล้วใช้การขยับเมาส์เลื่อนเคอร์เซอร์ (คลิกซ้ายเพื่อกด, กดย่อ/Sneak เพื่อออก — ถ้าไม่มี PacketEvents จะใช้เป้าเล็งตรงกลางจอแทน)
- **ฝั่ง Bedrock (`ui/server_form.json`):** ส่งเป็น `SimpleForm` ผ่าน Floodgate/Geyser โดย `.mcpack` ที่ Export จะวาดหน้าฟอร์มใหม่ตาม layout ทำให้ใช้เมาส์และจอสัมผัสได้ตรงกัน

---

### 1. ขนาดหน้าเมนูและโหมด Full Screen

- **ขนาดเริ่มต้น:** `640 × 360` พร้อมเปิด **Full screen** (หรือเลือก `480×270` ถ้าอยากให้สเกลเท่า Bedrock 1:1)
- หน้าเมนูที่ใหญ่กว่า `480 × 270` จะถูก **ย่อสเกลให้อัตโนมัติเฉพาะฝั่ง Bedrock** ตอน Export (เช่น `640×360` → `480×270`) โดยฝั่ง Java ยังคมชัดที่ขนาดเดิม
- ควรตั้งค่า **Full screen** ให้เหมือนกันทุกหน้าที่ลิงก์หากัน (โปรแกรมจะแจ้งเตือนหากบางหน้าไม่ตรงกัน)

### 2. Element ที่มีใน GUI Studio

| Element | คีย์ลัด | รายละเอียด |
|---|---|---|
| **Image** | แถบเครื่องมือ | รูปภาพนิ่ง หรือรูปเคลื่อนไหวหลายเฟรม |
| **Button** | แถบเครื่องมือ | ปุ่มกด พร้อมรูปปกติ + รูปตอนชี้เมาส์ (Hover), ข้อความบนปุ่ม, เสียง, ปิดเมนูหลังคลิก และชุด Actions |
| **Text** | แถบเครื่องมือ | ข้อความรองรับ PlaceholderAPI, สี, ขนาด, เงา และการจัดชิด (`ซ้าย` / `กลาง` / `ขวา`) |
| **Shape** | `S` | วาดกล่อง/กรอบสไตล์ Pixel Art หรือ Smooth 2D สำเร็จรูปในโปรแกรม |
| **Icon** | `O` | ไอคอนสำเร็จรูป 2 ชุด (ออฟไลน์) + ค้นหาจาก Iconify ออนไลน์ |
| **Item** | `K` | ไอคอนไอเทม/บล็อกจริง (`minecraft:...`), ไอเทมปลั๊กอิน (`itemsadder:`, `nexo:`, `oraxen:`) หรือของที่ผู้เล่นใส่อยู่ (`slot:head`, `slot:hand` ฯลฯ) กด **Insert → Download Minecraft assets…** ครั้งเดียวเพื่อให้โปรแกรมแสดงไอคอน 3D ของเกมจริง |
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

### 4. เทมเพลต (`M`) และ Motion Animation

- **Menu from Template (`M`):** มี **14 Layout** (Main Menu, Shop, Warps, Server Selector, Profile, Daily Rewards, Confirm, Leaderboard, Friends, Character, Party, Duel, Wardrobe ฯลฯ) × **23 ชุดสี** เข้าคู่กับ HUD Forge — สามารถสร้าง **ชุดเมนูเชื่อมกันทั้งเซ็ต** พร้อมผูก `/menu` และ `/shop` ให้ทันที
- **Motion Animations:** ตั้งค่าแอนิเมชันตอนเปิดเมนู (`open`, `intro`), วนลูป (`loop`), ชี้เมาส์ (`hover`) และกดปุ่ม (`press`) พร้อมกด **`P`** เข้าโหมด Preview ทดสอบจริงในโปรแกรม

### 5. Export (`Ctrl+E`)

เลือกปลายทาง Resource Pack ฝั่ง Java (`ItemsAdder`, `Nexo`, `Oraxen`, หรือ zip แยก) แล้ว Export จะได้:
- `plugins/KaizerUI/menus/<id>.yml` + `plugins/KaizerUI/studio.yml`
- `plugins/Geyser-Spigot/packs/KaizerUI_<ns>.mcpack`
- ไฟล์ Resource Pack ฝั่ง Java ตามปลั๊กอินที่เลือก
- ไฟล์ `README_KaizerUI.txt` สรุปขั้นตอนนำไปวางและรีโหลดบนเซิร์ฟเวอร์ (ดูเพิ่มเติมที่ [Plugin: KaizerUI](Plugin-KaizerUI))
