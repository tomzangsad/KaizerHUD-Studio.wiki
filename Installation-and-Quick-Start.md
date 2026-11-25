# Installation & Quick Start / ดาวน์โหลดและเริ่มต้นใช้งาน

[English](#english) · [ภาษาไทย](#ภาษาไทย)

> **No coding or compiling required!** Looking to fork, clone, or build from source? See [Developer & Build Guide](Developer-and-Build-Guide).  
> **ไม่ต้องเขียนโค้ดและไม่ต้องคอมไพล์เอง!** ถ้าต้องการ Fork / Clone / Build เอง ดูที่ [Developer & Build Guide](Developer-and-Build-Guide)

---

## English

### 1. What to Download

Download ready-to-use files directly from **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

| File | Needed For | Where It Goes |
|---|---|---|
| `KaizerHUD-Studio_*_x64-setup.exe` | **Windows Installer** *(recommended)* | Run to install on Windows with Start Menu & Desktop shortcuts |
| `kaizerhud-portable.exe` | **Portable Windows Edition** *(no install)* | Double-click and run directly anywhere (`kaizerhud.exe` in `v1.0.0`) |
| `KaizerMultiBar-2.1.0.jar` | **HUD Studio** *(required on server)* | Server `plugins/` folder (Paper / Purpur / Folia `1.21.x–26.x`) |
| `KaizerUI-1.0.0.jar` | **GUI Studio** *(only if using GUI menus)* | Server `plugins/` folder (Paper / Purpur / Folia `1.21+`) |

> **Why does the portable `.exe` work without installing?** KaizerHUD Studio is built with Tauri and bundles its entire UI into one standalone ~5 MB binary using Windows 10/11's built-in WebView2 runtime. Pick `*-setup.exe` for a classic installer, or `kaizerhud-portable.exe` for zero setup.
>
> **Note:** `Source code (zip)` and `Source code (tar.gz)` on GitHub Releases are only for developers reading or compiling the source code.

### 2. Required Server Plugins

- **Required:** [GeyserMC](https://geysermc.org/) + **Floodgate** (for Bedrock players), and **Paper / Purpur / Folia `1.21.x–26.x`** (Java 21+)
- **Recommended:** [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) (required if you display PAPI text or custom bars), [PacketEvents 2.14+](https://modrinth.com/plugin/packetevents) (keeps bossbar HUDs ordered on top and enables cursor mouse-look in GUI Studio)

See [Plugin: KaizerMultiBar](Plugin-KaizerMultiBar) and [Plugin: KaizerUI](Plugin-KaizerUI) for complete setup details.

### 3. Quick Start — HUD Studio

1. Open **KaizerHUD Studio** (from Start Menu or `kaizerhud-portable.exe`).
2. Add HUD elements (`I` Image, `T` Text, `H` Player Head, `B` Status Bar, `X` XP Level, `N` Nameplate) or press **`F`** to open **HUD Forge** (95+ templates).
3. *(Optional)* Use **File → Import Java HUD Pack…** to convert BetterHud / MythicHUD / HappyHUD / CustomNameplates packs.
4. Click **Export (`Ctrl+E`)**, pick **Bedrock data channel** (`Boss bar` or `Title`), and save `output.zip`.
5. Extract `output.zip` onto your server:
   - `GeyserMC/packs/<namespace>.mcpack` → Geyser `packs/` folder
   - `plugins/KaizerMultiBar/config.yml` → `plugins/KaizerMultiBar/` folder
6. **Restart the server** (GeyserMC loads `.mcpack` files only on startup) and have Bedrock players rejoin.

### 4. Quick Start — GUI Studio

1. Click the **GUI** switch on the top title bar (or **File → Switch to GUI Studio**).
2. Design menu pages or press **`M`** for **Menu from Template** (14 layouts × 23 kits).
3. Export (`Ctrl+E`), choose your Java resource pack plugin (`ItemsAdder`, `Nexo`, `Oraxen`, or standalone zip), and follow the generated `README_KaizerUI.txt`.

---

## ภาษาไทย

### 1. ไฟล์ที่ต้องดาวน์โหลด (ไม่ต้องคอมไพล์เอง)

ดาวน์โหลดไฟล์พร้อมใช้งานได้ทันทีจากหน้า **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)**:

| ไฟล์ | ใช้ทำอะไร | เอาไปวางที่ไหน |
|---|---|---|
| `KaizerHUD-Studio_*_x64-setup.exe` | **ตัวติดตั้งโปรแกรมบน Windows** *(แนะนำ)* | ดับเบิลคลิกติดตั้งลงเครื่อง พร้อมสร้างไอคอนหน้า Desktop / Start Menu |
| `kaizerhud-portable.exe` | **ตัวโปรแกรมแบบพกพา** *(ไม่ต้องติดตั้ง)* | ดับเบิลคลิกเปิดใช้งานได้ทันที (ใน `v1.0.0` ชื่อ `kaizerhud.exe`) |
| `KaizerMultiBar-2.1.0.jar` | **สำหรับ HUD Studio** *(จำเป็น)* | โฟลเดอร์ `plugins/` ของเซิร์ฟเวอร์ (Paper / Purpur / Folia `1.21.x–26.x`) |
| `KaizerUI-1.0.0.jar` | **สำหรับ GUI Studio** *(ลงเฉพาะเมื่อใช้เมนู GUI)* | โฟลเดอร์ `plugins/` ของเซิร์ฟเวอร์ (Paper / Purpur / Folia `1.21+`) |

> **ทำไมโหลดแค่ไฟล์ `.exe` เดียวก็เปิดใช้ได้เลย?** ตัวโปรแกรมพัฒนาด้วย Tauri ซึ่งรวมหน้าจอ UI และโค้ดทั้งหมดเข้าไปในไฟล์เดียว (~5 MB) แล้วใช้ WebView2 ที่มีมาให้แล้วใน Windows 10/11 จึงรันแบบ Portable ได้ทันทีครับ ส่วนใครต้องการตัวติดตั้งปกติให้เลือกโหลดไฟล์ `*-setup.exe` ได้เลย
>
> **หมายเหตุ:** ไฟล์ `Source code (zip)` และ `Source code (tar.gz)` ในหน้า Release มีไว้สำหรับนักพัฒนาเท่านั้น ผู้ใช้ทั่วไปไม่ต้องดาวน์โหลด

### 2. ปลั๊กอินพื้นฐานที่เซิร์ฟเวอร์ควรมี

- **จำเป็น:** **Paper / Purpur / Folia `1.21.x–26.x`** (Java 21+), [GeyserMC](https://geysermc.org/) และ **Floodgate**
- **แนะนำ:** [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) (สำหรับข้อความ PAPI / Custom bar), [PacketEvents 2.14+](https://modrinth.com/plugin/packetevents) (ช่วยดัน bossbar HUD ให้อยู่บนสุด และใช้ล็อคกล้องขยับเมาส์ใน GUI Studio)

ดูรายละเอียดปลั๊กอินทั้งหมดได้ที่ [Plugin: KaizerMultiBar](Plugin-KaizerMultiBar) และ [Plugin: KaizerUI](Plugin-KaizerUI)

### 3. เริ่มใช้งานอย่างรวดเร็ว — HUD Studio

1. **เปิดโปรแกรม KaizerHUD Studio** (จาก Start Menu หรือไฟล์ `kaizerhud-portable.exe`)
2. ออกแบบ HUD ด้วยเครื่องมือด้านซ้าย (`I` รูปภาพ, `T` ข้อความ, `H` หัวผู้เล่น, `B` แถบสถานะ, `X` เลเวล XP, `N` ป้ายชื่อ) หรือกด **`F`** เพื่อเปิด **HUD Forge** สร้างเทมเพลตสำเร็จรูปกว่า 95 แบบ
3. *(ตัวเลือก)* **File → Import Java HUD Pack…** สำหรับแปลงแพ็ค BetterHud / MythicHUD / HappyHUD / CustomNameplates มาเป็น HUD Bedrock
4. กด **Export (`Ctrl+E`)**, เลือก **Bedrock data channel** (`Boss bar` หรือ `Title`) แล้วบันทึก `output.zip`
5. นำไฟล์จาก `output.zip` ไปวางบนเซิร์ฟเวอร์:
   - `GeyserMC/packs/<namespace>.mcpack` → โฟลเดอร์ `packs/` ของ Geyser
   - `plugins/KaizerMultiBar/config.yml` → โฟลเดอร์ `plugins/KaizerMultiBar/`
6. **รีสตาร์ทเซิร์ฟเวอร์** (GeyserMC โหลด `.mcpack` ตอนเปิดเซิร์ฟเท่านั้น) แล้วให้ผู้เล่น Bedrock เข้าใหม่

### 4. เริ่มใช้งานอย่างรวดเร็ว — GUI Studio

1. กดปุ่ม **GUI** บนแถบด้านบนของโปรแกรม (หรือเมนู **File → Switch to GUI Studio**)
2. ออกแบบเมนู หรือกด **`M`** เพื่อใช้ **Menu from Template** (14 Layout × 23 ชุดสี)
3. กด Export (`Ctrl+E`), เลือกปลั๊กอิน Resource Pack ฝั่ง Java (`ItemsAdder`, `Nexo`, `Oraxen`, หรือ zip แยก) แล้วทำตาม `README_KaizerUI.txt` ที่ได้ในไฟล์ zip
