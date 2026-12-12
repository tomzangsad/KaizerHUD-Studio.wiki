# Installation & Quick Start

[English](#english) · [ภาษาไทย](#ภาษาไทย)

> **No coding or compiling required!** Looking to fork, clone, or build from source? See [Developer & Build Guide](Developer-and-Build-Guide).  
> **ไม่ต้องเขียนโค้ดและไม่ต้องคอมไพล์เอง!** ถ้าต้องการ Fork / Clone / Build เอง ดูที่ [Developer & Build Guide](Developer-and-Build-Guide)

---

## English

### 1. What to Download

Download ready-to-use files directly from **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

| File | Needed For | Where It Goes |
|---|---|---|
| `KaizerHUD-Studio_*_x64-setup.exe` | **Windows Installer** *(recommended — In-App Auto-Updater)* | Run to install on Windows with Start Menu & Desktop shortcuts |
| `KaizerCore-1.1.1.jar` | **HUD Studio + GUI Studio + Dialogue + J2B Server Features** *(required on backend)* | Server `plugins/` folder (Paper / Purpur / Folia `1.21.x–26.x`) |
| `KaizerProxy-1.0.0.jar` | **Velocity Proxy Bridge** *(only if Geyser runs on Velocity)* | Velocity `plugins/` folder next to `Geyser-Velocity` |
| `KaizerExtension-1.0.3.jar` | **J2B Geyser 2.12+ Extension** *(for 3D Furniture/Displays, BetterModel/ModelEngine & Custom 2D/3D Elytra)* | `plugins/Geyser-Spigot/extensions/` *(or Velocity `plugins/Geyser-Velocity/extensions/`)* |
| `KaizerHUD-Studio_*_amd64.AppImage` / `.deb` | **Linux Desktop App** *(AppImage supports In-App Auto-Updater)* | Run on Linux (`chmod +x` for AppImage, or `dpkg -i` for `.deb`) |

> **Note:** `Source code (zip)` and `Source code (tar.gz)` on GitHub Releases are only for developers reading or compiling the source code.

### 2. Recommended Server Plugins

- **Required:** **Paper / Purpur / Folia `1.21.x–26.x`** (Java 21+), [GeyserMC 2.12+](https://geysermc.org/) + **Floodgate** (for Bedrock players)
- **Recommended:** [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), [PacketEvents 2.14+](https://modrinth.com/plugin/packetevents) (GUI camera lock, HUD title pause, BedrockHex packets, Display/Hologram Bridges, MoreRows, Thrown Trident Fix)

See [Plugin: KaizerCore](Plugin-KaizerCore), [Plugin: KaizerProxy (Velocity)](Plugin-KaizerProxy), and [Plugin: KaizerExtension](Plugin-KaizerExtension) for complete setup details.

### 3. Quick Start — HUD Studio

1. Open **KaizerHUD Studio** from your Start Menu / Desktop (or AppImage on Linux).
2. Add HUD elements (`I` Image, `T` Text, `H` Player Head, `B` Status Bar, `X` XP Level, `N` Nameplate, `M` Minimap) or press **`F`** to open **HUD Forge** (95+ templates).
3. *(Optional)* Use **File → Import Java HUD Pack…** to convert BetterHud / MythicHUD / HappyHUD / CustomNameplates packs.
4. Click **Export (`Ctrl+E`)**, choose your **Geyser server** type (shared across HUD, GUI & J2B), and save `KaizerHUD_<namespace>.zip`.
5. Extract `plugins/` onto your server (`plugins/KaizerCore/hud/hud.yml` + Geyser `packs/<namespace>.mcpack`), then **restart the server** (or run `/kcore hud reload` after editing `hud.yml`).

### 4. Quick Start — GUI Studio

1. Click **GUI** on the top workspace switcher.
2. Design menu pages or press **`M`** for **Menu from Template**.
3. Click **Export (`Ctrl+E`)**, choose your Geyser server and Java resource pack host (`ItemsAdder`, `Nexo`, `Oraxen`, `CraftEngine`, or standalone zip), and copy `plugins/KaizerCore/gui/` + resource packs to your server.
4. Restart or run `/kcore reload` (or use **KaizerLive Sync** via `/kcore link`).

### 5. Quick Start — J2B Pack Converter

1. Click **J2B** on the top workspace switcher.
2. Drop a Java resource pack `.zip` or plugin folder (**ItemsAdder**, **Nexo**, **Oraxen**, **CraftEngine**, or vanilla 1.21.4+) plus optional `.bbmodel` blueprints or Bedrock packs to merge.
3. J2B runs **Scan → Convert → Render 3D Icons** automatically; click **Export**.
4. Drop the exported `kaizerj2b.mcpack`, `geyser_item_mappings.json`, and `plugins/KaizerCore/bedrockhex.json` onto your server alongside `KaizerCore` + `KaizerExtension`, then restart.

See [J2B Pack Converter](J2B-Pack-Converter) for full details.

---

## ภาษาไทย

### 1. ไฟล์ที่ต้องดาวน์โหลด (ไม่ต้องคอมไพล์เอง)

ดาวน์โหลดไฟล์พร้อมใช้งานได้ทันทีจากหน้า **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

| ไฟล์ | ใช้ทำอะไร | เอาไปวางที่ไหน |
|---|---|---|
| `KaizerHUD-Studio_*_x64-setup.exe` | **ตัวติดตั้งโปรแกรมบน Windows** *(แนะนำ — อัปเดตในแอปอัตโนมัติ)* | ดับเบิลคลิกติดตั้งลงเครื่อง พร้อมสร้างไอคอน Desktop / Start Menu |
| `KaizerCore-1.1.1.jar` | **ปลั๊กอินหลักสำหรับ HUD + GUI + Dialogue + J2B** *(จำเป็นสำหรับเซิร์ฟเกม)* | โฟลเดอร์ `plugins/` ของเซิร์ฟเวอร์ (Paper / Purpur / Folia `1.21.x–26.x`) |
| `KaizerProxy-1.0.0.jar` | **ปลั๊กอินฝั่ง Velocity Proxy** *(เฉพาะเซิร์ฟที่รัน Geyser บน Velocity)* | โฟลเดอร์ `plugins/` ของ Velocity คู่กับ `Geyser-Velocity` |
| `KaizerExtension-1.0.3.jar` | **Geyser 2.12+ Extension สำหรับ J2B** *(เฟอร์นิเจอร์ 3D/Display, BetterModel/ModelEngine, Custom Elytra)* | `plugins/Geyser-Spigot/extensions/` *(หรือ `plugins/Geyser-Velocity/extensions/` บน Velocity)* |
| `KaizerHUD-Studio_*_amd64.AppImage` / `.deb` | **โปรแกรมสำหรับ Linux** *(AppImage รองรับอัปเดตในแอป)* | รันบน Linux (`chmod +x` สำหรับ AppImage หรือติดตั้ง `.deb`) |

### 2. ปลั๊กอินพื้นฐานที่เซิร์ฟเวอร์ควรมี

- **จำเป็น:** **Paper / Purpur / Folia `1.21.x–26.x`** (Java 21+), [GeyserMC 2.12+](https://geysermc.org/) และ **Floodgate**
- **แนะนำ:** [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), [PacketEvents 2.14+](https://modrinth.com/plugin/packetevents)

ดูรายละเอียดปลั๊กอินทั้งหมดได้ที่ [Plugin: KaizerCore](Plugin-KaizerCore), [Plugin: KaizerProxy (Velocity)](Plugin-KaizerProxy) และ [Plugin: KaizerExtension](Plugin-KaizerExtension)

### 3. เริ่มใช้งานอย่างรวดเร็ว
- **HUD Studio:** เพิ่ม Element (`I`, `T`, `H`, `B`, `X`, `N`, `M`) หรือกด `F` (HUD Forge) → กด `Ctrl+E` เลือกโฟลเดอร์ Geyser → วางลงเซิร์ฟแล้วรีสตาร์ต
- **GUI Studio:** สลับไปแท็บ **GUI** → ออกแบบเมนูหรือกด `M` ใช้เทมเพลต → `Ctrl+E` หรือใช้ **KaizerLive Sync** (`/kcore link`)
- **J2B Pack Converter:** สลับไปแท็บ **J2B** → ลากแพ็ก Java (ItemsAdder / Nexo / Oraxen / CraftEngine / `.bbmodel`) → รอแปลงและเรนเดอร์ไอคอนอัตโนมัติ → กด **Export** แล้วนำไฟล์ลงเซิร์ฟพร้อม `KaizerCore` + `KaizerExtension`

ดูรายละเอียดเพิ่มเติมได้ที่ [J2B Pack Converter](J2B-Pack-Converter)
