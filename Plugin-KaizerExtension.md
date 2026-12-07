# Plugin: KaizerExtension (Geyser 2.12+)

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**KaizerExtension** (`1.0.2+`) is the companion **Geyser 2.12+ Extension** for **KaizerHUD Studio (J2B)** and **KaizerCore** — built on official Geyser 2.12+ Custom Entity & Property APIs (**zero `GeyserUtils` required**).

### What It Provides
1. **`kaizer:item_display` (`DisplayEntityRegistrar`):** Registers 15 MoLang properties (`tx..rrz`, `tint`, 60fps client-side billboard `bb`, and vanilla/custom calibration `mode`) for 3D furniture, `BLOCK_DISPLAY`, and `ITEM_DISPLAY`.
2. **`kaizer_meg:*` (`ModelEntityRegistrar`):** Scans `kaizer_models.json` from loaded Geyser packs to register 1-entity ModelEngine 4 mobs & VFX (auto-yields if `GeyserModelEngine` is present).
3. **`kaizer:elytra` (`ElytraPropertyRegistrar`):** Scans `kaizer_elytras.json` and registers `kaizer:elytra` on `minecraft:player` for Custom 2D/3D Elytra sync.

### Installation
Drop `KaizerExtension-1.0.2.jar` into your Geyser `extensions/` folder (`plugins/Geyser-Spigot/extensions/` on Spigot/Paper/Folia, or `<geyser>/extensions/` on Velocity/BungeeCord/Standalone), pair it with **[KaizerCore](Plugin-KaizerCore)** and your exported J2B pack, then restart.

---

## ภาษาไทย

**KaizerExtension** (`1.0.2+`) คือ **Geyser 2.12+ Extension** คู่หูของ **KaizerHUD Studio (J2B)** และ **KaizerCore** (ไม่ต้องลง `GeyserUtils`)

### สิ่งที่ลงทะเบียนให้ Bedrock
1. **`kaizer:item_display`** — Entity สำหรับเฟอร์นิเจอร์ 3D, `BLOCK_DISPLAY`, และ `ITEM_DISPLAY` พร้อม MoLang Billboard 60fps (`kaizer:bb`) และโหมดปรับมุมบล็อก/ไอเท็ม (`kaizer:mode`)
2. **`kaizer_meg:*`** — Entity แบบ 1 ตัวต่อโมเดลสำหรับ ModelEngine 4 (หลบให้อัตโนมัติหากมี `GeyserModelEngine`)
3. **`kaizer:elytra`** — Property สำหรับซิงก์ Custom 2D/3D Elytra บน `minecraft:player`

### การติดตั้ง
วางไฟล์ `KaizerExtension-1.0.2.jar` ในโฟลเดอร์ `extensions/` ของ Geyser (เช่น `plugins/Geyser-Spigot/extensions/`) คู่กับ **[KaizerCore](Plugin-KaizerCore)** และแพ็กจาก J2B แล้วรีสตาร์ตเซิร์ฟเวอร์
