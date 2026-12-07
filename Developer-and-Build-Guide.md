# Developer & Build Guide

[English](#english) · [ภาษาไทย](#ภาษาไทย)

> Looking to **just use** the app and plugins? Go to **[Installation & Quick Start](Installation-and-Quick-Start)**.  
> ถ้าต้องการ **ดาวน์โหลดไปใช้งานอย่างเดียว** ดูที่ **[Installation & Quick Start](Installation-and-Quick-Start)**

---

## English

### 1. Fork & Clone

```powershell
git clone https://github.com/<your-username>/KaizerHUD-Studio.git
cd KaizerHUD-Studio
```

### 2. Repository Layout

| Path | Description |
|---|---|
| `src-tauri/` | Rust / Tauri desktop backend (`codegen.rs`, `overrides.rs`, `export.rs`, `javahud.rs`, `javaexport.rs`, `guistudio.rs`, `minimap.rs`, `live_sync.rs`, `storage.rs`, and `src-tauri/src/j2b/` for the offline Java-to-Bedrock Pack Converter & BedrockHex font generator) |
| `ui/` | Desktop editor frontend (Vanilla HTML, CSS, JavaScript — HUD Studio `index.html`, GUI Studio `gui.html`, J2B Pack Converter `j2b.html`, Wiki `wiki.html`) |
| `plugins/KaizerCore/` | **Unified Paper / Purpur / Folia `1.21.x–26.x` plugin (`v1.0.7`)** combining HUD streaming, GUI Studio menus, BedrockHex RGB + Underline/Strikethrough font engine, Display/Hologram Bridge (`TextDisplay`, `ItemDisplay`, `BlockDisplay`), Custom Armor Bridge, Minimap, and Live Sync |
| `plugins/KaizerExtension/` | **GeyserMC Extension (`v1.0.2`)** registering custom entities (`kaizer:item_display`, `kaizer:armor_rig`, `kaizer:bb`, `kaizer:mode`) and syncing custom item/block/display properties to Bedrock clients |
| `docs/` | Technical architecture & specification documents |

> **Legacy plugins:** `KaizerMultiBar` and `KaizerUI` have been merged into **`KaizerCore`** (`plugins/KaizerCore/`).

### 3. Desktop App (Rust / Tauri)

**Prerequisites:**
- [Rust toolchain](https://rustup.rs/) (`stable`)
- Windows: Visual Studio C++ Build Tools (WebView2 is built into Windows 10/11)
- Node.js (if using `@tauri-apps/cli@2` to generate NSIS installer bundles)

```powershell
# Run Rust unit tests & compile check
cd src-tauri
cargo test --lib
cargo test j2b
cargo check

# Run in dev mode (hot frontend loading)
.\dev_kaizerhud.bat

# Build standalone portable executable (src-tauri/target/release/kaizerhud.exe)
cargo build --release

# Build both portable .exe and Windows NSIS Installer (target/release/bundle/nsis/*-setup.exe)
npx --yes @tauri-apps/cli@2 build
```

### 4. Server Plugins (Java 21 + Maven)

**Prerequisites:** JDK 21+ and Maven 3.9+.

```powershell
# KaizerCore -> plugins/KaizerCore/target/KaizerCore-1.0.7.jar
cd plugins/KaizerCore
mvn -B clean package

# KaizerExtension -> plugins/KaizerExtension/target/KaizerExtension-1.0.2.jar
cd ../KaizerExtension
mvn -B clean package
```

### 5. Contributing & Architecture

- [Architecture Overview (`ARCHITECTURE.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/ARCHITECTURE.md)
- [Contributing Guidelines (`CONTRIBUTING.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/CONTRIBUTING.md)
- [Technical Specs Index (`docs/README.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/docs/README.md)
- [J2B Pack Converter Spec (`docs/J2B_PACK_CONVERTER.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/docs/J2B_PACK_CONVERTER.md)

---

## ภาษาไทย

### 1. Fork และ Clone โปรเจกต์

```powershell
git clone https://github.com/<your-username>/KaizerHUD-Studio.git
cd KaizerHUD-Studio
```

### 2. โครงสร้างโฟลเดอร์หลัก

| โฟลเดอร์ | หน้าที่ |
|---|---|
| `src-tauri/` | หลังบ้านฝั่ง Desktop (Rust / Tauri — Gen JSON UI, Export `.mcpack`, GUI Studio, Java HUD Import/Export, Minimap, Live Sync และโมดูล `j2b/` สำหรับแปลง Java Resource Pack → Bedrock + เจนฟอนต์ BedrockHex) |
| `ui/` | หน้าจอ Editor ทั้งหมด (HTML / CSS / Vanilla JS — HUD Studio `index.html`, GUI Studio `gui.html`, J2B Pack Converter `j2b.html` และ Wiki `wiki.html`) |
| `plugins/KaizerCore/` | **ปลั๊กอินรวมตัวหลักสำหรับ Paper / Purpur / Folia `1.21.x–26.x` (`v1.0.7`)** รวมระบบ HUD, GUI Studio, BedrockHex RGB + เส้นใต้/ขีดกลาง, Display/Hologram Bridge (`TextDisplay`/`ItemDisplay`/`BlockDisplay`), Custom Armor Bridge, Minimap และ Live Sync |
| `plugins/KaizerExtension/` | **GeyserMC Extension (`v1.0.2`)** ลงทะเบียน Custom Entity (`kaizer:item_display`, `kaizer:armor_rig`) และซิงก์ Property (`kaizer:bb`, `kaizer:mode`) ให้ผู้เล่น Bedrock |
| `docs/` | เอกสารสเปกเทคนิคทั้งหมด |

> **ปลั๊กอินรุ่นเก่า:** `KaizerMultiBar` และ `KaizerUI` ถูกรวมเข้าเป็นปลั๊กอินเดียวคือ **`KaizerCore`** (`plugins/KaizerCore/`) แล้ว

### 3. ฝั่ง Desktop App (Rust / Tauri)

**เครื่องมือที่ต้องมี:**
- [Rust](https://rustup.rs/) (`stable`)
- บน Windows: Visual Studio C++ Build Tools (Windows 10/11 มี WebView2 มาให้แล้ว)
- Node.js (กรณีต้องการบิลด์ตัวติดตั้ง NSIS ด้วย `@tauri-apps/cli@2`)

```powershell
# รัน Unit Tests และตรวจคอมไพล์
cd src-tauri
cargo test --lib
cargo test j2b
cargo check

# รันโหมดพัฒนา (Dev Mode — แก้ไฟล์ ui/ แล้วเห็นผลทันที)
.\dev_kaizerhud.bat

# Build เฉพาะไฟล์พกพา (src-tauri/target/release/kaizerhud.exe)
cargo build --release

# Build ทั้งไฟล์พกพาและตัวติดตั้ง Windows NSIS Installer (target/release/bundle/nsis/*-setup.exe)
npx --yes @tauri-apps/cli@2 build
```

### 4. ฝั่ง Server Plugins (Java 21 + Maven)

**เครื่องมือที่ต้องมี:** JDK 21+ และ Maven 3.9+

```powershell
# KaizerCore -> plugins/KaizerCore/target/KaizerCore-1.0.7.jar
cd plugins/KaizerCore
mvn -B clean package

# KaizerExtension -> plugins/KaizerExtension/target/KaizerExtension-1.0.2.jar
cd ../KaizerExtension
mvn -B clean package
```

### 5. อ่านต่อสำหรับผู้ร่วมพัฒนา

- [ผังสถาปัตยกรรมระบบ (`ARCHITECTURE.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/ARCHITECTURE.md)
- [กติกาการส่ง Pull Request (`CONTRIBUTING.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/CONTRIBUTING.md)
- [สารบัญสเปกเทคนิค (`docs/README.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/docs/README.md)
- [สเปกตัวแปลง J2B (`docs/J2B_PACK_CONVERTER.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/docs/J2B_PACK_CONVERTER.md)
