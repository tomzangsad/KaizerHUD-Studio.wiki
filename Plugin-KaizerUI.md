# Plugin: KaizerUI (`1.0.0` — Legacy)

> **Superseded by [`KaizerCore`](Plugin-KaizerCore):** Starting with KaizerHUD Studio `v1.1.x`, `KaizerUI` and `KaizerMultiBar` have been merged into a single unified plugin (**[`Plugin: KaizerCore`](Plugin-KaizerCore)**). New deployments should install **`KaizerCore`** instead; this page is kept for legacy servers still running `KaizerUI-1.0.0.jar`.  
> **รวมเข้ากับ [`KaizerCore`](Plugin-KaizerCore) แล้ว:** ตั้งแต่ KaizerHUD Studio `v1.1.x` เป็นต้นมา `KaizerUI` และ `KaizerMultiBar` ถูกรวมเป็นปลั๊กอินเดียวคือ **[`Plugin: KaizerCore`](Plugin-KaizerCore)** แนะนำให้เซิร์ฟเวอร์ใหม่ใช้ **`KaizerCore`** แทน (หน้านี้เก็บไว้สำหรับอ้างอิงรุ่นเก่าเท่านั้น)

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**`KaizerUI`** (`KaizerUI-1.0.0.jar`) renders menus designed in **GUI Studio**:
- **Java Edition:** Spawns floating `TextDisplay` holograms in front of the player (with mouse-driven cursor when PacketEvents is installed, left-click to press, sneak to close). Supports 3D `Mannequin` player models (`Paper 1.21.9+`) and `ItemDisplay` items.
- **Bedrock Edition:** Sends custom `SimpleForm` packets via Geyser/Floodgate styled by your exported `.mcpack`.

### 1. Server Requirements

| Dependency | Status | Notes |
|---|---|---|
| **Paper / Purpur / Folia** `1.21+` | Required | `1.21.9+` needed for 3D Mannequin player models (`models-3d: true`) |
| **PacketEvents** | Recommended | Locks camera so moving the mouse steers the menu cursor (without it, player crosshair aims instead) |
| **PlaceholderAPI** | Recommended | Resolves `%placeholders%` inside texts, button labels, and actions |
| **GeyserMC + Floodgate** | Optional | Required if Bedrock players should see GUI Studio menus as custom server forms |
| **ItemsAdder / Nexo / Oraxen** | Optional | Automatic Java resource pack integration + custom item sprites |

### 2. Installation

1. Download `KaizerUI-1.0.0.jar` from **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)** into `plugins/`.
2. Export from **GUI Studio** (`Ctrl+E`) and follow the generated `README_KaizerUI.txt`:
   - Copy `plugins/KaizerUI/menus/*.yml` and `plugins/KaizerUI/studio.yml` into `plugins/KaizerUI/`.
   - Copy `plugins/Geyser-Spigot/packs/KaizerUI_<ns>.mcpack` into your Geyser `packs/` folder.
   - Install/merge the exported Java resource pack (e.g., `/iazip` for ItemsAdder, reload Nexo/Oraxen, or host the zip URL in `plugins/KaizerUI/config.yml`).
3. Restart the server or run `/kui reload` (restart Geyser if updating the Bedrock `.mcpack`).

### 3. `config.yml` Reference

```yaml
java:
  enabled: true
  default-fov: 70             # FOV menu sizing when player hasn't set /kui fov
  fullscreen-fill: 0.94       # Screen height share for Full screen menus (1.0 = edge-to-edge)
  flip-facing: false          # Set true if textures appear mirrored in game
  item-flip: false            # Set true if Item elements show their back
  models-3d: true             # Real 3D Mannequin player model (Paper 1.21.9+); false = flat pixel head/body
  offset-y: 0                 # Vertical hologram offset in GUI pixels
  label-hover-color: "#ffff55"
  click-cooldown-ms: 150
  vehicle: horse              # "horse" blocks E (inventory) while menu is open; "display" allows E

bedrock:
  enabled: true

resource-pack:
  url: ""                     # Leave empty if ItemsAdder / Nexo / Oraxen or server.properties sends the pack
  sha1: ""
  required: false
  prompt: "This server uses a resource pack for its menus."
```

### 4. Commands & Permissions

Aliases: `/kui`, `/kaizerui`

| Command | Description | Permission |
|---|---|---|
| `/kui open <menu> [player]` | Open a menu (also works via each menu's custom command like `/shop`) | `kaizerui.use` *(self, default `true`)* / `kaizerui.admin` *(other player, default `op`)* |
| `/kui close` | Close current open menu | `kaizerui.use` |
| `/kui fov <number\|reset>` | Set personal menu scale FOV *(bigger number = bigger menu)* | `kaizerui.use` |
| `/kui speed <x>` | Adjust personal cursor sensitivity | `kaizerui.use` |
| `/kui list` | List loaded menus | `kaizerui.admin` (`op`) |
| `/kui reload` | Reload `config.yml`, `studio.yml`, `menus/*.yml`, and skin cache | `kaizerui.admin` (`op`) |

---

## ภาษาไทย

**`KaizerUI`** (`KaizerUI-1.0.0.jar`) เป็นปลั๊กอินแสดงเมนูที่ออกแบบจาก **GUI Studio**:
- **ฝั่ง Java:** แสดงเมนูเป็น `TextDisplay` hologram ลอยตรงหน้าผู้เล่น (ถ้ามี PacketEvents จะล็อคกล้องให้ขยับเมาส์เลื่อนเคอร์เซอร์ กดคลิกซ้ายเพื่อเลือก และกดย่อ/Sneak เพื่อออก) รองรับโมเดลผู้เล่น **Mannequin 3D จริง** (`Paper 1.21.9+`) และ `ItemDisplay`
- **ฝั่ง Bedrock:** ส่งเป็น `SimpleForm` ผ่าน Geyser/Floodgate ที่จัดหน้าตาใหม่ด้วย `.mcpack` ของคุณ

### 1. สิ่งที่เซิร์ฟเวอร์ต้องมี

| ปลั๊กอิน | สถานะ | หมายเหตุ |
|---|---|---|
| **Paper / Purpur / Folia** `1.21+` | จำเป็น | ต้องใช้ `1.21.9+` หากต้องการให้ Player Model เป็น **3D Mannequin จริง** (`models-3d: true`) |
| **PacketEvents** | แนะนำ | ล็อคกล้องเพื่อให้ขยับเมาส์บังคับเคอร์เซอร์ได้ (ถ้าไม่ลง จะใช้เป้าเล็งตรงกลางจอแทน) |
| **PlaceholderAPI** | แนะนำ | แปลงค่า `%placeholder%` ในข้อความ ปุ่ม และ Action |
| **GeyserMC + Floodgate** | ตัวเลือก | ลงเมื่อต้องการให้ผู้เล่น Bedrock เปิดเมนูเป็น Server Form สวยๆ ได้ด้วย |
| **ItemsAdder / Nexo / Oraxen** | ตัวเลือก | รวม Resource Pack ฝั่ง Java อัตโนมัติ และดึงรูปไอเทมปลั๊กอินได้ |

### 2. วิธีติดตั้ง

1. ดาวน์โหลด `KaizerUI-1.0.0.jar` จาก **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)** ไปวางใน `plugins/`
2. Export จาก **GUI Studio** (`Ctrl+E`) แล้วทำตาม `README_KaizerUI.txt`:
   - นำ `plugins/KaizerUI/menus/*.yml` และ `plugins/KaizerUI/studio.yml` ไปใส่ใน `plugins/KaizerUI/`
   - นำ `plugins/Geyser-Spigot/packs/KaizerUI_<ns>.mcpack` ไปใส่ในโฟลเดอร์ `packs/` ของ Geyser
   - นำ Resource Pack ฝั่ง Java ไปวางตามปลั๊กอินที่ใช้ (เช่น `/iazip` สำหรับ ItemsAdder หรือใส่ URL ใน `config.yml`)
3. รีสตาร์ทเซิร์ฟเวอร์ หรือพิมพ์ `/kui reload` (ถ้าเปลี่ยน `.mcpack` ฝั่ง Bedrock ต้องรีสตาร์ทเซิร์ฟด้วย)

### 3. การตั้งค่า `config.yml` หลัก

```yaml
java:
  enabled: true
  default-fov: 70             # FOV เริ่มต้นสำหรับคำนวณขนาดเมนู (ถ้าผู้เล่นยังไม่ได้ปรับ /kui fov)
  fullscreen-fill: 0.94       # สัดส่วนความสูงจอของเมนู Full screen
  flip-facing: false          # ตั้ง true ถ้ารูปในเกมกลับด้านซ้าย-ขวา
  item-flip: false            # ตั้ง true ถ้าไอเทมในเมนูหันหลังให้
  models-3d: true             # ใช้ Mannequin 3D จริง (Paper 1.21.9+) / false = วาดแบบแบน
  offset-y: 0                 # ขยับตำแหน่งแนวตั้งทั้งเมนู (+/- GUI px)
  label-hover-color: "#ffff55"
  click-cooldown-ms: 150
  vehicle: horse              # "horse" กันกด E เปิดกระเป๋าตอนเปิดเมนู / "display" เปิดกระเป๋าได้

bedrock:
  enabled: true

resource-pack:
  url: ""                     # เว้นว่างไว้ถ้าใช้ ItemsAdder / Nexo / Oraxen หรือ server.properties อยู่แล้ว
  sha1: ""
  required: false
  prompt: "This server uses a resource pack for its menus."
```

### 4. คำสั่งและ Permission

คำสั่งย่อ: `/kui`, `/kaizerui`

| คำสั่ง | หน้าที่ | Permission |
|---|---|---|
| `/kui open <menu> [player]` | เปิดเมนูที่ต้องการ (หรือพิมพ์คำสั่งเฉพาะของเมนู เช่น `/shop`) | `kaizerui.use` *(เปิดเอง, ค่าเริ่ม `true`)* / `kaizerui.admin` *(เปิดให้คนอื่น, `op`)* |
| `/kui close` | ปิดเมนูที่เปิดอยู่ | `kaizerui.use` |
| `/kui fov <ตัวเลข\|reset>` | ปรับขนาดเมนูให้เข้ากับ FOV หน้าจอ *(เลขยิ่งมาก = เมนูยิ่งใหญ่)* | `kaizerui.use` |
| `/kui speed <x>` | ปรับความเร็วเคอร์เซอร์เมาส์ส่วนตัว | `kaizerui.use` |
| `/kui list` | ดูรายชื่อเมนูที่โหลดอยู่ทั้งหมด | `kaizerui.admin` (`op`) |
| `/kui reload` | รีโหลด `config.yml`, `studio.yml`, `menus/*.yml` และล้างแคชสกิน | `kaizerui.admin` (`op`) |
