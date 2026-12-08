# KaizerHUD Studio Wiki

[English](#english) · [ภาษาไทย](#ภาษาไทย)

> **100% Free & Open Source (GPL-3.0)** — one visual studio for **Minecraft Java & Bedrock** (via GeyserMC): **HUD Studio**, **GUI Studio**, **Dialogue Studio** and **J2B Pack Converter**, plus the server plugins **KaizerCore** and **KaizerExtension**.
> **ใช้งานฟรี 100% (GPL-3.0)** — โปรแกรมเดียวครบสำหรับ **Minecraft Java & Bedrock** (ผ่าน GeyserMC): **HUD Studio**, **GUI Studio**, **Dialogue Studio** และ **J2B Pack Converter** พร้อมปลั๊กอินเซิร์ฟเวอร์ **KaizerCore** และ **KaizerExtension**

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
| Let an AI assistant build inside the app | [MCP & AI Assistants](MCP-AI-Assistants) |
| Set up the server plugins | [KaizerCore](Plugin-KaizerCore) · [KaizerExtension](Plugin-KaizerExtension) |
| Fix a problem | [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |

### Download (latest release)

From **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

- `KaizerHUD Studio_*_x64-setup.exe` — **Windows Installer** *(recommended)*
- `kaizerhud-portable.exe` — **Portable** *(no install)*
- `KaizerCore-1.0.9.jar` — **Server plugin** *(Paper / Purpur / Folia `1.21.x–26.x`)*
- `KaizerExtension-1.0.3.jar` — **Geyser 2.12+ extension** *(only for J2B 3D furniture/displays, ModelEngine 4, custom elytra)*

### The Four Studios

**HUD Studio** — design the in-game HUD visually: images, animations, scoreboard text, player heads, status bars, XP labels, nameplates, minimap — with a 3×3 anchor grid, PAPI visibility conditions and HUD Forge procedural art. One export covers Java *and* Bedrock.
→ [Overview & Interface](HUD-Studio-Overview-and-Interface) · [Elements](HUD-Elements-Guide) · [Properties, Grid & Visibility](HUD-Properties-Grid-and-Visibility) · [HUD Forge & Export](HUD-Forge-Widgets-and-Export) · [Shortcuts & Tips](Keyboard-Shortcuts-and-Tips)

**GUI Studio** — clickable cursor menus: buttons, items, player models, shapes, motion animations. Java sees floating hologram panels with a real mouse cursor; Bedrock gets a native-looking form — same design, one export. KaizerLive Sync can push drafts straight to your server.
→ [GUI Studio Guide](GUI-Studio-Guide)

**Dialogue Studio** — branching NPC conversations with choices, conditions (`perm:`, PAPI), replies and actions (`console:`, `menu:`, …). 6 procedural pixel-art themes, example dialogues, LuxDialogues import.
→ [Dialogue Studio Guide](Dialogue-Studio)

**J2B Pack Converter** — converts ItemsAdder / Nexo / Oraxen / CraftEngine / ModelEngine 4 Java packs into Bedrock `.mcpack` with BedrockHex colors, custom elytra, spears and furniture.
→ [J2B Pack Converter](J2B-Pack-Converter)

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
| ให้ AI ช่วยสร้างในแอป | [MCP & AI Assistants](MCP-AI-Assistants) |
| ติดตั้งปลั๊กอินเซิร์ฟเวอร์ | [KaizerCore](Plugin-KaizerCore) · [KaizerExtension](Plugin-KaizerExtension) |
| แก้ปัญหา | [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |

### ดาวน์โหลด (รุ่นล่าสุด)

จากหน้า **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

- `KaizerHUD Studio_*_x64-setup.exe` — **ตัวติดตั้ง Windows** *(แนะนำ)*
- `kaizerhud-portable.exe` — **แบบพกพา** *(ไม่ต้องติดตั้ง)*
- `KaizerCore-1.0.9.jar` — **ปลั๊กอินเซิร์ฟเวอร์** *(Paper / Purpur / Folia `1.21.x–26.x`)*
- `KaizerExtension-1.0.3.jar` — **Geyser 2.12+ extension** *(เฉพาะ J2B เฟอร์นิเจอร์ 3D/Display, ModelEngine 4, elytra)*

### Studio ทั้งสี่

**HUD Studio** — ออกแบบ HUD ในเกมแบบ visual: รูป, รูปขยับ, ข้อความ scoreboard, หัวผู้เล่น, หลอดสถานะ, XP, nameplate, มินิแมพ พร้อมตาราง anchor 3×3, เงื่อนไข PAPI และ HUD Forge สร้าง art ในตัว export ครั้งเดียวใช้ได้ทั้ง Java *และ* Bedrock
→ [ภาพรวม & หน้าจอ](HUD-Studio-Overview-and-Interface) · [Elements](HUD-Elements-Guide) · [Properties, Grid & Visibility](HUD-Properties-Grid-and-Visibility) · [HUD Forge & Export](HUD-Forge-Widgets-and-Export) · [คีย์ลัด & เคล็ดลับ](Keyboard-Shortcuts-and-Tips)

**GUI Studio** — เมนูเคอร์เซอร์คลิกได้: ปุ่ม, ไอเทม, โมเดลผู้เล่น, shape, อนิเมชัน Java เห็นเป็น panel hologram ลอยพร้อมเคอร์เซอร์เมาส์จริง ส่วน Bedrock ได้ฟอร์มหน้าตา native — ออกแบบครั้งเดียว export ครั้งเดียว และ KaizerLive Sync ส่ง draft ขึ้นเซิร์ฟเวอร์ได้ทันที
→ [GUI Studio Guide](GUI-Studio-Guide)

**Dialogue Studio** — บทสนทนา NPC แยกเส้นทางพร้อมตัวเลือก, เงื่อนไข (`perm:`, PAPI), คำตอบกลับ และแอ็กชัน (`console:`, `menu:` ฯลฯ) ธีม pixel-art ในตัว 6 แบบ, บทสนทนาตัวอย่าง, import จาก LuxDialogues
→ [Dialogue Studio Guide](Dialogue-Studio)

**J2B Pack Converter** — แปลง pack Java ของ ItemsAdder / Nexo / Oraxen / CraftEngine / ModelEngine 4 เป็น `.mcpack` ของ Bedrock พร้อมสี BedrockHex, elytra, หอก และเฟอร์นิเจอร์
→ [J2B Pack Converter](J2B-Pack-Converter)

### สำหรับนักพัฒนา

[Developer & Build Guide](Developer-and-Build-Guide) — fork, dev mode, เทสต์ และ build `.exe`/`.jar` เอง ซอร์ส: [github.com/tomzangsad/KaizerHUD-Studio](https://github.com/tomzangsad/KaizerHUD-Studio)