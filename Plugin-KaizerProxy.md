# Plugin: KaizerProxy (Velocity)

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**KaizerProxy** (`1.0.0+`) is the Velocity proxy companion plugin for **KaizerCore** (`1.1.0+`).

When **Geyser** runs on a **Velocity proxy** instead of on the Paper/Purpur/Folia game server, `KaizerCore` on each backend cannot call the Geyser API directly. **KaizerProxy** runs on Velocity next to `Geyser-Velocity`, receives requests from every backend over the private `kaizer:geyser` plugin channel, and executes them against the proxy's Geyser — so every Bedrock feature works across a Velocity network just like on a single server.

### What Works Through Velocity (`KaizerCore` + `KaizerProxy`)
- **Custom 2D / 3D Elytras** (`kaizer:elytra` property synced on `minecraft:player`, including F5 self-view and other players)
- **Universal Display & Furniture Bridge** (`kaizer:item_display` MoLang transforms, tint, billboard, mode, and uniform scale fallback)
- **Native 1-Entity ModelEngine 4 & BetterModel 3.x** (`kaizer_meg:*` animations, bone visibility, hurt tint, scale)
- **Live Sync Bedrock Packs & `KaizerConverter` Streaming** (chunked transfer with SHA-1 verification — streams Live Sync packs to `plugins/kaizerproxy/packs/` AND streams [KaizerConverter](Plugin-KaizerConverter) `.mcpack` packs + Geyser `custom_mappings/geyser_{item,block}_mappings.json` straight into `Geyser-Velocity`)
- **Bedrock Player Detection & Extension Discovery** (tells backends who is a Bedrock player and which Geyser extensions such as `KaizerExtension` are loaded on the proxy)
- **HUD, Minimap, BedrockHex, Custom Tooltips & Menus** (work natively over Velocity — menus/dialogue forms use Floodgate on each backend)

### Network Installation

| Where | Install |
|---|---|
| **Velocity Proxy (`plugins/`)** | `Geyser-Velocity.jar`, `floodgate-velocity.jar`, **`KaizerProxy-1.0.0.jar`** |
| **Velocity Proxy (`plugins/Geyser-Velocity/extensions/`)** | **`KaizerExtension-1.0.3.jar`** *(for 3D Displays, Elytras, BetterModel/ModelEngine)* |
| **Velocity Proxy (`plugins/Geyser-Velocity/packs/` & `custom_mappings/`)** | Bedrock `.mcpack` files (HUD, GUI, DLG, `kaizerj2b.mcpack`) & Geyser V2 `custom_mappings/*.json` |
| **Every Paper / Purpur / Folia Backend (`plugins/`)** | **`KaizerCore-1.1.1.jar`**, `floodgate-spigot.jar` *(with the proxy's `key.pem`)*, `PacketEvents 2.14+`, `PlaceholderAPI` |
| **Every Backend (`plugins/KaizerCore/packs/`)** | Copy of **`kaizerj2b.mcpack`** *(J2B export for Velocity includes this automatically so `KaizerCore` can read `kaizer_tooltips.json`, `kaizer_elytras.json`, and `kaizer_models.json`)* |
| **Every Backend (`plugins/KaizerCore/`)** | `bedrockhex.json`, `hud/hud.yml`, `gui/`, `dialogues/` |

### Floodgate Setup (Required on Proxy + Every Backend)
To let backend servers recognize Bedrock players and open GUI Studio / Dialogue forms:
1. On **Velocity**, open `plugins/floodgate/config.yml` and set:
   ```yaml
   send-floodgate-data: true
   ```
2. Copy **`plugins/floodgate/key.pem`** from **Velocity** into **`plugins/floodgate/key.pem`** on **every backend server** (replace the auto-generated `key.pem` on each backend so they all share the exact same key).
3. Restart Velocity and the backend servers.

### Configuration
In each backend's `plugins/KaizerCore/config.yml`:
```yaml
bedrock:
  # Automatically enabled when Geyser-Spigot is not installed on the backend
  proxy-link: true
  # Extra folders to scan for J2B .mcpack manifests (plugins/KaizerCore/packs/ is always scanned)
  pack-folders: []
```

### Verification
1. Start **Velocity** first — check console for:
   `KaizerProxy 1.0.0 ready: KaizerCore's Bedrock features go through this proxy's Geyser`
2. Start your **Paper/Purpur/Folia backend** — check console for:
   `Bedrock: on (Geyser on the proxy: install KaizerProxy there)`
3. Join from **Bedrock** through Velocity — the backend console will print:
   `KaizerProxy 1.0.0 linked: Geyser on the proxy, extensions [kaizerextension].`

> **Security:** `KaizerProxy` only accepts `kaizer:geyser` messages sent by backend servers (`ServerConnection`), never forwards the channel to players, and drops any message sent by a player client.

---

## ภาษาไทย

**KaizerProxy** (`1.0.0+`) คือปลั๊กอินฝั่ง **Velocity Proxy** ที่ทำงานคู่กับ **KaizerCore** (`1.1.0+`)

เมื่อคุณติดตั้ง **Geyser** ไว้บน **Velocity** (ไม่ได้ลง `Geyser-Spigot` บนเซิร์ฟเกม) ปลั๊กอิน `KaizerCore` ฝั่ง backend จะเรียก Geyser API ตรงๆ ไม่ได้ **KaizerProxy** จะทำหน้าที่รับคำสั่งจากทุกเซิร์ฟ backend ผ่านช่อง `kaizer:geyser` แล้วสั่งงาน Geyser บน Velocity ให้แทน ทำให้ฟีเจอร์ Bedrock ทั้งหมดทำงานผ่านเครือข่าย Velocity ได้เหมือนเซิร์ฟเดี่ยวทุกอย่าง

### ฟีเจอร์ที่ทำงานผ่าน Velocity (`KaizerCore` + `KaizerProxy`)
- **Custom 2D / 3D Elytra** (ซิงก์ `kaizer:elytra` บน `minecraft:player` ทั้งมุมมองตัวเอง F5 และผู้เล่นอื่น)
- **Universal Display & Furniture Bridge** (`kaizer:item_display` ทั้งตำแหน่ง หมุน ย่อขยาย สี tint และ billboard)
- **ModelEngine 4 & BetterModel 3.x แบบ 1 Entity** (`kaizer_meg:*` แอนิเมชัน ซ่อนกระดูก แฟลชแดงตอนโดนตี และ scale)
- **Live Sync Bedrock Pack และสตรีมไฟล์จาก `KaizerConverter`** (ส่ง `.mcpack` ข้ามมาเก็บใน `plugins/kaizerproxy/packs/` พร้อมตรวจ SHA-1 และสตรีมแพ็ก/ไฟล์ `custom_mappings/geyser_{item,block}_mappings.json` จาก [KaizerConverter](Plugin-KaizerConverter) เข้า `Geyser-Velocity` โดยตรง)
- **แจ้งสถานะผู้เล่น Bedrock และรายชื่อ Extension บน Proxy** (เช่น `KaizerExtension`) กลับไปให้ทุก backend
- **HUD, Minimap, BedrockHex, Custom Tooltip และเมนู/บทสนทนา** (ทำงานผ่าน Velocity ได้ครบ — เมนูฟอร์มใช้ Floodgate บน backend)

### ตำแหน่งการติดตั้งในเครือข่าย Velocity

| ฝั่งเซิร์ฟเวอร์ | ไฟล์ที่ต้องลง |
|---|---|
| **Velocity Proxy (`plugins/`)** | `Geyser-Velocity.jar`, `floodgate-velocity.jar`, **`KaizerProxy-1.0.0.jar`** |
| **Velocity Proxy (`plugins/Geyser-Velocity/extensions/`)** | **`KaizerExtension-1.0.3.jar`** *(สำหรับ 3D Display, Elytra, BetterModel/ModelEngine)* |
| **Velocity Proxy (`plugins/Geyser-Velocity/packs/` & `custom_mappings/`)** | ไฟล์ `.mcpack` ทั้งหมด (HUD, GUI, DLG, `kaizerj2b.mcpack`) และ `custom_mappings/*.json` |
| **ทุกเซิร์ฟ Paper / Purpur / Folia (`plugins/`)** | **`KaizerCore-1.1.1.jar`**, `floodgate-spigot.jar` *(ใส่ `key.pem` จาก proxy)*, `PacketEvents 2.14+`, `PlaceholderAPI` |
| **ทุกเซิร์ฟ Backend (`plugins/KaizerCore/packs/`)** | สำเนา **`kaizerj2b.mcpack`** *(เวลา Export จาก J2B โดยเลือกแพลตฟอร์ม Velocity ระบบจะใส่ไฟล์นี้ให้ใน zip อัตโนมัติ เพื่อให้ KaizerCore อ่าน manifest ของ Tooltip / Elytra / Model)* |
| **ทุกเซิร์ฟ Backend (`plugins/KaizerCore/`)** | `bedrockhex.json`, `hud/hud.yml`, `gui/`, `dialogues/` |

### การตั้งค่า Floodgate (สำคัญ — ต้องทำทั้ง Proxy และทุกเซิร์ฟหลังบ้าน)
เพื่อให้เซิร์ฟเวอร์หลังบ้านรู้จักผู้เล่น Bedrock และเปิดฟอร์มเมนู GUI Studio / บทสนทนาได้:
1. บน **Velocity** เปิดไฟล์ `plugins/floodgate/config.yml` แล้วตั้งค่าเป็น:
   ```yaml
   send-floodgate-data: true
   ```
2. ก๊อปปี้ไฟล์ **`plugins/floodgate/key.pem`** จากฝั่ง **Velocity** ไปวางทับที่ **`plugins/floodgate/key.pem`** บน **ทุกเซิร์ฟหลังบ้าน (Backend)** ให้ใช้คีย์เดียวกันทั้งหมด
3. รีสตาร์ตทั้ง Velocity และเซิร์ฟหลังบ้าน

### การตั้งค่า
ใน `plugins/KaizerCore/config.yml` ของแต่ละเซิร์ฟ backend (เปิดเป็นค่าเริ่มต้นอยู่แล้ว):
```yaml
bedrock:
  proxy-link: true
  pack-folders: []
```

### วิธีเช็กว่าเชื่อมต่อสำเร็จแล้ว
1. เปิด **Velocity** — จะเห็นข้อความ `KaizerProxy 1.0.0 ready: KaizerCore's Bedrock features go through this proxy's Geyser`
2. เปิดเซิร์ฟ **Paper/Purpur/Folia** — จะเห็น `Bedrock: on (Geyser on the proxy: install KaizerProxy there)`
3. ลองเข้าเกมผ่าน Velocity — ฝั่ง backend จะขึ้น:
   `KaizerProxy 1.0.0 linked: Geyser on the proxy, extensions [kaizerextension].`

> **ความปลอดภัย:** `KaizerProxy` อ่านข้อความช่อง `kaizer:geyser` จากฝั่งเซิร์ฟเวอร์ backend เท่านั้น ไม่ส่งต่อไปยังผู้เล่น และตัดทิ้งทันทีหากผู้เล่นพยายามส่งเข้ามาเอง
