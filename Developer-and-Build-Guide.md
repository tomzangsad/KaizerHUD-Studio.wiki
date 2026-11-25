# Developer & Build Guide / คู่มือนักพัฒนา (Fork, Clone & Build)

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
| `src-tauri/` | Rust / Tauri desktop backend (`codegen.rs`, `overrides.rs`, `export.rs`, `javahud.rs`, `javaexport.rs`, `guistudio.rs`, `storage.rs`) |
| `ui/` | Desktop editor frontend (Vanilla HTML, CSS, JavaScript — HUD Editor `index.html`, GUI Studio `gui.html`, Wiki `wiki.html`) |
| `plugins/KaizerMultiBar/` | Paper / Purpur / Folia `1.21.x–26.x` HUD data plugin |
| `plugins/KaizerUI/` | GUI Studio menu plugin (`src/kz/kaizerui/`) |
| `docs/` | Technical architecture & specification documents |

### 3. Desktop App (Rust / Tauri)

**Prerequisites:**
- [Rust toolchain](https://rustup.rs/) (`stable`)
- Windows: Visual Studio C++ Build Tools (WebView2 is built into Windows 10/11)
- Node.js (if using `@tauri-apps/cli@2` to generate NSIS installer bundles)

```powershell
# Run Rust unit tests & compile check
cd src-tauri
cargo test --lib
cargo check

# Run in dev mode (hot frontend loading)
.\dev_kaizerhud.bat

# Build standalone portable executable (src-tauri/target/release/kaizerhud.exe)
cargo build --release

# Build both portable .exe and Windows NSIS Installer (target/release/bundle/nsis/*-setup.exe)
npx --yes @tauri-apps/cli@2 build
```

### 4. Server Plugins (Java 21 + Maven)

**Prerequisites:** JDK 21+ and Maven 3.9+ (or use `plugins/build_kaizermultibar.bat` / `plugins/build_kaizerui.bat` on Windows).

```powershell
# KaizerMultiBar -> plugins/KaizerMultiBar/target/KaizerMultiBar-2.1.0.jar
cd plugins/KaizerMultiBar
mvn -B clean package

# KaizerUI -> plugins/KaizerUI/target/KaizerUI-1.0.0.jar
cd ../KaizerUI
mvn -B clean package
```

### 5. Contributing & Architecture

- [Architecture Overview (`ARCHITECTURE.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/ARCHITECTURE.md)
- [Contributing Guidelines (`CONTRIBUTING.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/CONTRIBUTING.md)
- [Technical Specs Index (`docs/README.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/docs/README.md)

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
| `src-tauri/` | หลังบ้านฝั่ง Desktop (Rust / Tauri — Gen JSON UI, Export `.mcpack`, GUI Studio, Java HUD Import/Export) |
| `ui/` | หน้าจอ Editor ทั้งหมด (HTML / CSS / Vanilla JS — HUD Editor, GUI Studio และ Wiki) |
| `plugins/KaizerMultiBar/` | ปลั๊กอินส่งข้อมูล HUD (Paper / Purpur / Folia `1.21.x–26.x`) |
| `plugins/KaizerUI/` | ปลั๊กอินเมนูเคอร์เซอร์สำหรับ GUI Studio (`src/kz/kaizerui/`) |
| `docs/` | เอกสารสเปกเทคนิคทั้งหมด |

### 3. ฝั่ง Desktop App (Rust / Tauri)

**เครื่องมือที่ต้องมี:**
- [Rust](https://rustup.rs/) (`stable`)
- บน Windows: Visual Studio C++ Build Tools (Windows 10/11 มี WebView2 มาให้แล้ว)
- Node.js (กรณีต้องการบิลด์ตัวติดตั้ง NSIS ด้วย `@tauri-apps/cli@2`)

```powershell
# รัน Unit Tests และตรวจคอมไพล์
cd src-tauri
cargo test --lib
cargo check

# รันโหมดพัฒนา (Dev Mode — แก้ไฟล์ ui/ แล้วเห็นผลทันที)
.\dev_kaizerhud.bat

# Build เฉพาะไฟล์พกพา (src-tauri/target/release/kaizerhud.exe)
cargo build --release

# Build ทั้งไฟล์พกพาและตัวติดตั้ง Windows NSIS Installer (target/release/bundle/nsis/*-setup.exe)
npx --yes @tauri-apps/cli@2 build
```

### 4. ฝั่ง Server Plugins (Java 21 + Maven)

**เครื่องมือที่ต้องมี:** JDK 21+ และ Maven 3.9+ (บน Windows สามารถดับเบิลคลิก `plugins/build_kaizermultibar.bat` / `plugins/build_kaizerui.bat` ได้เลย)

```powershell
cd plugins/KaizerMultiBar
mvn -B clean package

cd ../KaizerUI
mvn -B clean package
```

### 5. อ่านต่อสำหรับผู้ร่วมพัฒนา

- [ผังสถาปัตยกรรมระบบ (`ARCHITECTURE.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/ARCHITECTURE.md)
- [กติกาการส่ง Pull Request (`CONTRIBUTING.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/CONTRIBUTING.md)
- [สารบัญสเปกเทคนิค (`docs/README.md`)](https://github.com/tomzangsad/KaizerHUD-Studio/blob/main/docs/README.md)
