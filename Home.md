# KaizerHUD Studio Wiki

[English](#english) · [ภาษาไทย](#ภาษาไทย)

> **100% Free & Open Source (GPL-3.0)** — one visual studio for **Minecraft Java & Bedrock** (via GeyserMC): **HUD Studio**, **GUI Studio**, **Dialogue Studio** and **J2B Pack Converter**, plus the server plugins **KaizerCore**, **KaizerConverter** *(Zero-PC `/kconvert`)*, **KaizerProxy** (Velocity) and **KaizerExtension**.
> **ใช้งานฟรี 100% (GPL-3.0)** — โปรแกรมเดียวครบสำหรับ **Minecraft Java & Bedrock** (ผ่าน GeyserMC): **HUD Studio**, **GUI Studio**, **Dialogue Studio** และ **J2B Pack Converter** พร้อมปลั๊กอินเซิร์ฟเวอร์ **KaizerCore**, **KaizerConverter** *(แปลงบนเซิร์ฟ ไม่ต้องใช้คอม)*, **KaizerProxy** (Velocity) และ **KaizerExtension**

---

## English

### Start Here

| I want to… | Go to |
|---|---|
| Install and make my first HUD/menu in 10 minutes | [Installation & Quick Start](Installation-and-Quick-Start) |
| Design a HUD (health bars, text, minimap, animations) | [HUD Studio Guide](HUD-Studio-Overview-and-Interface) |
| Build clickable menus (shops, settings, warps) | [GUI Studio Guide](GUI-Studio-Guide) |
| Write branching NPC dialogues | [Dialogue Studio Guide](Dialogue-Studio) |
| Convert a Java resource pack to Bedrock | [J2B Pack Converter](J2B-Pack-Converter) |
| **No PC?** Auto-convert packs, `.bbmodel`, dialogues & HUDs directly on the server | [KaizerConverter (`/kconvert`)](Plugin-KaizerConverter) |
| Build menus & HUDs by chatting with an AI (Claude, Antigravity, Gemini…) | [MCP & AI Assistants](MCP-AI-Assistants) — setup + copy-paste starter templates |
| Set up the server plugins | [KaizerCore](Plugin-KaizerCore) · [KaizerConverter](Plugin-KaizerConverter) · [KaizerProxy (Velocity)](Plugin-KaizerProxy) · [KaizerExtension](Plugin-KaizerExtension) |
| Build custom Addons (`.jar`) or wire menus with **Skript** | [Addons & Skript Guide](Addons-and-Skript) |
| Fix a problem | [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |

### Download (latest release)

From **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

- `KaizerHUD-Studio_*_x64-setup.exe` — **Windows Installer** *(recommended — In-App Auto-Updater)*
- `KaizerCore-1.1.2.jar` — **Server plugin** *(Paper / Purpur / Folia `1.21.x–26.x`)*
- `KaizerConverter-1.0.0.jar` *(upcoming `v1.2.3`)* — **Zero-PC server-side converter** *(run `/kconvert` directly on Paper/Purpur/Folia — requires `KaizerCore` + `Floodgate`)*
- `KaizerProxy-1.0.0.jar` — **Velocity proxy plugin** *(for networks running Geyser on Velocity)*
- `KaizerExtension-1.0.3.jar` — **Geyser 2.12+ extension** *(for J2B 3D furniture/displays, BetterModel/ModelEngine, custom elytra)*
- `KaizerHUD-Studio_*_amd64.AppImage` / `.deb` — **Linux Desktop App**

### The Four Studios

**HUD Studio** — design the in-game HUD visually: images, animations, scoreboard text, player heads, status bars, XP labels, nameplates, minimap — with a 3×3 anchor grid, PAPI visibility conditions and HUD Forge procedural art. One export covers Java *and* Bedrock.
→ [Overview & Interface](HUD-Studio-Overview-and-Interface) · [Elements](HUD-Elements-Guide) · [Properties, Grid & Visibility](HUD-Properties-Grid-and-Visibility) · [HUD Forge & Export](HUD-Forge-Widgets-and-Export) · [Shortcuts & Tips](Keyboard-Shortcuts-and-Tips)

**GUI Studio** — clickable menus with **Real Mouse Java Dialogs (1.21.6+)**, **Bedrock Dynamic HUD** (zero-flicker Windows & Mobile touch overlays with hidden 9-slot hotbar, translucent backdrop, and **custom 9-slice Bedrock Tooltip Styles**), Hologram fallback, UI Presets (Ore UI), inline pixel controls, live **Kaizer Market (`/market`, zAuctionHouse v4)** & **Kaizer Shop (`/kshop`)** templates, **Import / Download `.json` projects**, and 3D custom/vanilla icons. Same design, one export. KaizerLive Sync can push drafts straight to your server.
→ [GUI Studio Guide](GUI-Studio-Guide)

**Dialogue Studio** — branching NPC conversations with choices, conditions (`perm:`, PAPI), replies and actions (`console:`, `menu:`, …). 6 procedural pixel-art themes, example dialogues, LuxDialogues import.
→ [Dialogue Studio Guide](Dialogue-Studio)

**J2B Pack Converter** — converts ItemsAdder / Nexo / Oraxen / CraftEngine / ModelEngine 4 / BetterModel 3.x Java packs into Bedrock `.mcpack` with BedrockHex colors, custom item tooltips, custom elytra, spears and furniture.
→ [J2B Pack Converter](J2B-Pack-Converter)

### Build with AI

Connect Claude, Google Antigravity, Gemini CLI or any MCP app in 2 minutes. Then type *"make me a shop menu"*: the AI asks what style you want, draws a matching art kit and builds the page live in the studio. It also reviews the design score and checks a screenshot.
→ [MCP & AI Assistants](MCP-AI-Assistants) (setup + starter templates)

### For Developers

[Developer & Build Guide](Developer-and-Build-Guide) — fork, dev mode, tests, build `.exe`/`.jar` yourself. Source: [github.com/tomzangsad/KaizerHUD-Studio](https://github.com/tomzangsad/KaizerHUD-Studio)

---

## ภาษาไทย

### เริ่มตรงนี้

| อยากทำอะไร | ไปที่ |
|---|---|
| ติดตั้งและทำ HUD/เมนูแรกใน 10 นาที | [Installation & Quick Start](Installation-and-Quick-Start) |
| ออกแบบ HUD (หลอดเลือด ข้อความ มินิแมพ รูปขยับ) | [HUD Studio Guide](HUD-Studio-Overview-and-Interface) |
| สร้างเมนูคลิกได้ (ร้านค้า ตั้งค่า วาร์ป) | [GUI Studio Guide](GUI-Studio-Guide) |
| เขียนบทสนทนา NPC แยกเส้นทาง | [Dialogue Studio Guide](Dialogue-Studio) |
| แปลง resource pack Java เป็น Bedrock | [J2B Pack Converter](J2B-Pack-Converter) |
| **ไม่มีคอม?** แปลงแพ็ก, `.bbmodel`, บทสนทนา และ HUD บนเซิร์ฟโดยตรง | [KaizerConverter (`/kconvert`)](Plugin-KaizerConverter) |
| สร้างเมนูและ HUD แค่คุยกับ AI (Claude, Antigravity, Gemini…) | [MCP & AI Assistants](MCP-AI-Assistants) — วิธีติดตั้ง + template เริ่มต้นให้ copy ไปใช้ |
| ติดตั้งปลั๊กอินเซิร์ฟเวอร์ | [KaizerCore](Plugin-KaizerCore) · [KaizerConverter](Plugin-KaizerConverter) · [KaizerProxy (Velocity)](Plugin-KaizerProxy) · [KaizerExtension](Plugin-KaizerExtension) |
| สร้าง Addon (`.jar`) หรือเชื่อมเมนูด้วย **Skript** | [Addons & Skript Guide](Addons-and-Skript) |
| แก้ปัญหา | [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |

### ดาวน์โหลด (รุ่นล่าสุด)

จากหน้า **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

- `KaizerHUD-Studio_*_x64-setup.exe` — **ตัวติดตั้ง Windows** *(แนะนำ — อัปเดตในแอปอัตโนมัติ)*
- `KaizerCore-1.1.2.jar` — **ปลั๊กอินเซิร์ฟเวอร์** *(Paper / Purpur / Folia `1.21.x–26.x`)*
- `KaizerConverter-1.0.0.jar` *(เตรียมปล่อยใน `v1.2.3`)* — **ปลั๊กอินแปลงไฟล์บนเซิร์ฟโดยตรง (ไม่ต้องใช้คอม)** *(พิมพ์ `/kconvert` — ใช้คู่กับ `KaizerCore` + `Floodgate`)*
- `KaizerProxy-1.0.0.jar` — **ปลั๊กอิน Velocity Proxy** *(สำหรับเครือข่ายที่รัน Geyser บน Velocity)*
- `KaizerExtension-1.0.3.jar` — **Geyser 2.12+ extension** *(สำหรับ J2B เฟอร์นิเจอร์ 3D/Display, BetterModel/ModelEngine, elytra)*
- `KaizerHUD-Studio_*_amd64.AppImage` / `.deb` — **โปรแกรมสำหรับ Linux**

### Studio ทั้งสี่

**HUD Studio** — ออกแบบ HUD ในเกมแบบ visual: รูป, รูปขยับ, ข้อความ scoreboard, หัวผู้เล่น, หลอดสถานะ, XP, nameplate, มินิแมพ พร้อมตาราง anchor 3×3, เงื่อนไข PAPI และ HUD Forge สร้าง art ในตัว export ครั้งเดียวใช้ได้ทั้ง Java *และ* Bedrock
→ [ภาพรวม & หน้าจอ](HUD-Studio-Overview-and-Interface) · [Elements](HUD-Elements-Guide) · [Properties, Grid & Visibility](HUD-Properties-Grid-and-Visibility) · [HUD Forge & Export](HUD-Forge-Widgets-and-Export) · [คีย์ลัด & เคล็ดลับ](Keyboard-Shortcuts-and-Tips)

**GUI Studio** — เมนูคลิกได้ครบทั้ง **Real Mouse Java Dialog (1.21.6+)**, **Bedrock Dynamic HUD** (ไม่กระพริบทั้ง Windows และมือถือ ซ่อน Hotbar 9 ช่อง พื้นหลังดำโปร่งแสง พร้อม**ตัวเลือกดีไซน์กรอบ Tooltip 9-slice / Custom PNG**), โหมด Hologram, UI Presets (สไตล์ Ore UI), ตัวควบคุมแบบพิกเซล, เทมเพลตพร้อมใช้ **Kaizer Market (`/market`, zAuctionHouse v4)** และ **Kaizer Shop (`/kshop`)**, **Import / Download โปรเจกต์ `.json`**, ไอคอน 3D Custom/Vanilla ออกแบบครั้งเดียว export ครั้งเดียว และ KaizerLive Sync ส่ง draft ขึ้นเซิร์ฟเวอร์ได้ทันที
→ [GUI Studio Guide](GUI-Studio-Guide)

**Dialogue Studio** — บทสนทนา NPC แยกเส้นทางพร้อมตัวเลือก, เงื่อนไข (`perm:`, PAPI), คำตอบกลับ และแอ็กชัน (`console:`, `menu:` ฯลฯ) ธีม pixel-art ในตัว 6 แบบ, บทสนทนาตัวอย่าง, import จาก LuxDialogues
→ [Dialogue Studio Guide](Dialogue-Studio)

**J2B Pack Converter** — แปลง pack Java ของ ItemsAdder / Nexo / Oraxen / CraftEngine / ModelEngine 4 / BetterModel 3.x เป็น `.mcpack` ของ Bedrock พร้อมสี BedrockHex, tooltip ไอเทม, elytra, หอก และเฟอร์นิเจอร์
→ [J2B Pack Converter](J2B-Pack-Converter)

### สร้างด้วย AI

เชื่อม Claude, Google Antigravity, Gemini CLI หรือแอป MCP อื่น ๆ ได้ใน 2 นาที แล้วพิมพ์ว่า *"ทำเมนูร้านค้าให้หน่อย"* AI จะถามว่าอยากได้สไตล์ไหน วาด art kit ให้เข้าชุด และสร้างหน้าให้สด ๆ ใน studio พร้อมตรวจคะแนนดีไซน์และดูภาพหน้าจอให้ด้วย
→ [MCP & AI Assistants](MCP-AI-Assistants) (วิธีติดตั้ง + template เริ่มต้น)

### สำหรับนักพัฒนา

[Developer & Build Guide](Developer-and-Build-Guide) — fork, dev mode, เทสต์ และ build `.exe`/`.jar` เอง ซอร์ส: [github.com/tomzangsad/KaizerHUD-Studio](https://github.com/tomzangsad/KaizerHUD-Studio)