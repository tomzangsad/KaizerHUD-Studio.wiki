# HUD Studio — Overview & Interface / ภาพรวมและโครงสร้างหน้าจอ

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

### Overview

**KaizerHUD Studio** is a visual drag-and-drop editor that generates Minecraft Bedrock JSON UI code for custom HUD overlays. It outputs a ready-to-use `.mcpack` resource pack + `KaizerMultiBar` plugin configuration inside `output.zip` (and optionally exports Java HUD configs for BetterHud / MythicHUD).

**What you can do:**
- Add background images, animated flip-book sprites, scoreboard texts, status bars, player heads, XP labels, and nameplates
- Position elements with anchors, offsets, and a 3×3 grid reference
- Set visibility conditions via PlaceholderAPI (PAPI)
- Upload bar textures and auto-slice them into 16 fill steps
- Preview your HUD in real-time at Bedrock base resolution (`480×270`)
- Inspect and customize generated `ui/hud_screen.json` live via **Code (`Ctrl+2`)** or **Split (`Ctrl+3`)**, and sync straight to Minecraft's `development_resource_packs` folder
- Store projects locally on your computer (`%APPDATA%/.../projects`) — **no login, account, or license key required**

> **Manual Positioning:** Just like design tools (Photoshop or Canva), **you drag, drop, resize, and arrange elements manually** on the preview canvas (or start quickly from **HUD Forge (`F`)** templates).

### Interface Layout

The editor has **3 main panels** plus top workspace tabs:

| Panel / Mode | Description |
|---|---|
| **Workspace Views** | Switch between **Canvas (`Ctrl+1`)**, **Code (`Ctrl+2`)**, and **Split (`Ctrl+3`)**; or switch to **GUI Studio** on the top title bar |
| **Left — Elements** | Lists all elements you added. Click to select, drag or use `↑↓` buttons to reorder layers, manage Element Groups, Namespace, Widgets Upload, and Save/Load |
| **Center — Preview** | Visual preview of the Bedrock HUD (`480×270`). Shows elements at their anchored positions, 3×3 grid, zoom controls (25%–800%), and add-element toolbar |
| **Right — Properties** | Shows editable properties for the selected element: General name/group, Position/Anchor/Offset, Display/Alpha, Visibility conditions, and type-specific settings |

### Element Groups

Keep large HUD projects organized by sorting elements into **Groups** (editor-only organization — does not change the exported HUD unless exporting per-group for Java HUD):

- **Group Dropdown:** At the top of the Elements list — click to filter or switch groups.
- **Add Group (`+`):** Creates a new group.
- **Delete Group (`✕`):** Deletes the current group and moves its elements back into `"Main"`.
- **Move Elements Between Groups:** Select an element and change **General → Group** in the right panel.

### Namespace

Sets the folder name for textures inside the exported resource pack (default: `custom_hud`). Images are saved under `textures/{namespace}/{filename}`.

- Changing this to something unique (such as your server name) prevents texture collisions with other Bedrock resource packs.

### Local Save & Load + Live Folder Sync

- **Local Projects:** Click **Save (`Ctrl+S`)** / **Open (`Ctrl+O`)** to store HUD designs locally as JSON files on your machine (`%APPDATA%\...\projects`). All elements, positions, embedded textures, and settings are preserved with 100 steps of Undo/Redo.
- **Live Folder Sync:** Point Live Sync at your local Bedrock `development_resource_packs` folder so changes reflect quickly during local testing, and inspect/apply non-destructive JSON patches directly in **Code** or **Split** view.

---

## ภาษาไทย

### ภาพรวม

**KaizerHUD Studio** คือโปรแกรมออกแบบ HUD แบบลากวาง (Drag & Drop) ที่สร้างโค้ด JSON UI ของ Minecraft Bedrock สำหรับแสดง HUD แบบกำหนดเอง ส่งออกเป็น Resource Pack `.mcpack` + ไฟล์ตั้งค่าปลั๊กอิน `KaizerMultiBar` พร้อมใช้งานใน `output.zip` (และสามารถ Export ไปฝั่ง Java สำหรับ BetterHud / MythicHUD ได้ด้วย)

**สิ่งที่คุณทำได้:**
- เพิ่มรูปภาพพื้นหลัง, รูปเคลื่อนไหว (`flip_book`), ข้อความ Scoreboard, แถบสถานะ (Bar), หัวผู้เล่น 3D, ป้ายเลเวล XP และ Nameplate
- จัดตำแหน่งด้วย Anchor, Offset และตาราง 3×3
- ตั้งเงื่อนไขการซ่อน/แสดงผลผ่าน PlaceholderAPI (PAPI)
- อัปโหลดรูป Bar แล้วให้ระบบตัดเป็น 16 ระดับอัตโนมัติ
- ดูตัวอย่าง HUD แบบ Real-time ที่ความละเอียดพื้นฐานของ Bedrock (`480×270`)
- เปิดดูและแก้ไขโค้ด JSON สดๆ ผ่านหน้า **Code (`Ctrl+2`)** / **Split (`Ctrl+3`)** และซิงก์ลงโฟลเดอร์ `development_resource_packs` ของ Minecraft ได้ทันที
- บันทึกโปรเจกต์ไว้ในเครื่องตัวเอง (`%APPDATA%/.../projects`) **ไม่ต้องล็อกอิน ไม่ต้องสมัครบัญชี และไม่ต้องใช้ License Key**

> **ข้อควรทราบ:** การใช้งานเหมือนโปรแกรมออกแบบ (เช่น Photoshop หรือ Canva) คือ **คุณต้องลากวาง จัดตำแหน่ง และปรับขนาด Element บนหน้าจอ Preview ด้วยตัวเอง** (หรือกดปุ่ม **HUD Forge (`F`)** เพื่อสร้างจากเทมเพลตสำเร็จรูปแล้วมาปรับต่อ)

### โครงสร้างหน้าจอ

ตัวแก้ไขแบ่งออกเป็น **3 แผงหลัก** และแถบสลับมุมมองด้านบน:

| แผง / มุมมอง | รายละเอียด |
|---|---|
| **แถบมุมมองด้านบน** | สลับระหว่าง **Canvas (`Ctrl+1`)**, **Code (`Ctrl+2`)**, **Split (`Ctrl+3`)** หรือกดสลับไป **GUI Studio** บนแถบ Title Bar |
| **ซ้าย — Elements** | แสดงรายชื่อ Element ทั้งหมดที่เพิ่มเข้ามา คลิกเพื่อเลือก, กด `↑↓` เลื่อนลำดับ Layer, จัดการ Group, ตั้งค่า Namespace, อัปโหลด Widgets และ Save/Load |
| **กลาง — Preview** | หน้าจอจำลอง HUD ของ Bedrock (`480×270`) แสดงตำแหน่งจริงตาม Anchor พร้อมตาราง 3×3, ปุ่มซูม (25%–800%) และแถบเครื่องมือเพิ่ม Element |
| **ขวา — Properties** | แผงแก้ไขคุณสมบัติของ Element ที่เลือก ทั้งชื่อ/กลุ่ม, ตำแหน่ง/Anchor/Offset, Layer/Alpha, เงื่อนไข Visibility และค่าเฉพาะของ Element นั้นๆ |

### Element Groups (ระบบจัดกลุ่ม)

จัดระเบียบโปรเจกต์ขนาดใหญ่ด้วย **Group** (ช่วยจัดการเฉพาะในโปรแกรม ไม่มีผลกับ `.mcpack` ที่ Export ยกเว้นตอนเลือก Export แยกกลุ่มไป Java HUD):

- **กล่องเลือก Group:** อยู่บนสุดของแผง Elements ด้านซ้าย ใช้สลับดูเฉพาะกลุ่ม
- **ปุ่ม `+` (สร้างกลุ่ม):** สร้าง Group ใหม่
- **ปุ่ม `✕` (ลบกลุ่ม):** ลบ Group ปัจจุบัน (Element ข้างในไม่หาย จะถูกย้ายกลับไปกลุ่ม `"Main"` อัตโนมัติ)
- **ย้าย Element เข้ากลุ่ม:** คลิกเลือก Element แล้วเปลี่ยนค่าในแผงขวาที่ **General → Group**

### Namespace

กำหนดชื่อโฟลเดอร์เก็บไฟล์รูปภาพใน Resource Pack (ค่าเริ่มต้น: `custom_hud`) รูปภาพจะถูกเก็บที่ `textures/{namespace}/{filename}`

- ควรตั้งชื่อเฉพาะที่ไม่ซ้ำใคร (เช่น ชื่อเซิร์ฟเวอร์ของคุณ) เพื่อไม่ให้รูปไปชนหรือทับกับ Resource Pack อื่นของผู้เล่น

### การบันทึกโปรเจกต์ในเครื่อง & Live Folder Sync

- **Save / Open ในเครื่อง:** กด **Save (`Ctrl+S`)** / **Open (`Ctrl+O`)** เพื่อบันทึกโปรเจกต์เป็นไฟล์ JSON ไว้ในเครื่องตัวเอง (`%APPDATA%\...\projects`) เก็บครบทั้งตำแหน่ง รูปภาพ และการตั้งค่า พร้อม Undo/Redo ย้อนได้สูงสุด 100 ขั้น
- **Live Folder Sync & Live Code View:** ดูโค้ด JSON ที่ระบบสร้างแบบเรียลไทม์ แก้ไข override แบบไม่โดนทับ และซิงก์แพ็กลงโฟลเดอร์ `development_resource_packs` ของ Minecraft เพื่อทดสอบได้ทันที
