# FAQ & Troubleshooting

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

### Q1. Why do I need the `KaizerCore` plugin (and `KaizerExtension`)?
`KaizerCore` (`KaizerCore-1.0.7.jar`, which merges the legacy `KaizerMultiBar` and `KaizerUI` plugins) is the live server bridge for everything exported from KaizerHUD Studio:
- **HUD Studio:** Streams live stats, PAPI placeholders, custom bars, and visibility flags via `bossbar` or `title` to Bedrock players without affecting Java players.
- **GUI Studio:** Renders floating Java `TextDisplay` / `Mannequin` menus and custom Bedrock `SimpleForm` UIs.
- **J2B + BedrockHex + Display Bridge:** Converts Java `#RRGGBB` Hex gradients, SmallCaps, and `<underlined>` / `<strikethrough>` text for Bedrock, bridges `TextDisplay` / `ItemDisplay` / `BlockDisplay` holograms (e.g., FancyHolograms) and 3D custom armor (paired with `KaizerExtension-1.0.2.jar` in `plugins/Geyser-Spigot/extensions/`).

---

### Q2. I use BetterHUD / MythicHUD / HappyHUD / CustomNameplates — what should I do?
If another HUD plugin sends BossBar packets to Bedrock players, it can overlap or flicker with `KaizerCore`'s HUD stream. **Disable Bedrock/Geyser output** on the Java HUD plugin:
- **BetterHUD (`config.yml`):** `disable-to-bedrock-player: true`
- **MythicHUD (`config.yml`):** `disable-geyser-players: true`
- **HappyHUD:** Exclude Bedrock players via permission conditions.
- **CustomNameplates (`CustomNameplates/configs/bossbar.yml`):** Add `floodgate: false` under each bossbar's `conditions` block (see [Plugin: KaizerCore](Plugin-KaizerCore)).

---

### Q3. Why is the HUD not showing after I export and install?
1. Make sure **Floodgate** is installed and GeyserMC `config.yml` has `auth-type: floodgate` (both single-server and proxy setups).
2. **If using a proxy (Velocity / BungeeCord):** install Floodgate on the proxy, set `send-floodgate-data: true`, and copy `key.pem` to every backend server's Floodgate folder.
3. Verify `bossbar.channel` in `plugins/KaizerCore/hud.yml` (or legacy `plugins/KaizerMultiBar/config.yml`) matches the channel chosen during Export (`bossbar` or `title`).
4. Verify with `/papi parse me %player_health%` and check server console logs for any missing PAPI expansion or Floodgate warning.

---

### Q4. Why is my HUD element position different in-game vs. the editor?
- **Wrong Anchor:** Dragging an element into a corner without matching its Anchor causes it to drift across different aspect ratios (use the **3×3 Grid**!).
- **Safe Zone:** Ask players to set Bedrock **Settings → Video → Safe Zone** to `100%` (max).
- **GUI Scale:** Design assuming the default Bedrock GUI scale; nudge Offset X/Y by 1–5 px if needed.

---

### Q5. The resource pack (`.mcpack`) is not loading on Bedrock clients
- Ensure the file ends in `.mcpack` (not `.zip`) and sits inside `GeyserMC/packs/` (on proxy or standalone/Spigot Geyser).
- **Full server restart required:** GeyserMC loads packs only on startup (`/reload` will not apply pack changes).
- Have players clear old cached packs in Bedrock (**Settings → Storage → Cached Data**) and rejoin.

---

### Q6. Does `KaizerCore` affect Java Edition players?
**No.** HUD streaming, BedrockHex conversion, and Display/Armor bridges target only Bedrock players detected via Floodgate/Geyser (unless you explicitly grant `kaizermultibar.show`). Java players see no extra bossbars, titles, or Bedrock packs.

---

### Q7. How do I update my HUD after editing?
1. Re-export `output.zip` (`Ctrl+E`).
2. Replace `GeyserMC/packs/<namespace>.mcpack` and `plugins/KaizerCore/hud.yml` (plus `bedrockhex.json` if re-exporting J2B).
3. **Restart the server** (do not rely on `/reload`).
4. Ask Bedrock players to clear cached packs if they still see the old layout.

---

### Q8. Which PlaceholderAPI expansions do you recommend?
Install common expansions from eCloud:
```text
/papi ecloud download Player
/papi ecloud download Vault
/papi ecloud download Statistic
/papi ecloud download Server
/papi ecloud download LuckPerms
/papi ecloud download CheckItem
/papi reload
```
Test placeholders anytime with `/papi parse me %placeholder%`.

---

### Q9. What server software and versions are supported?
- **Supported:** **Paper** (recommended), **Purpur**, **Spigot**, **Folia** (`1.21.x – 26.x`, Java 21+).
- **Not supported:** Fabric / Forge (non-Bukkit servers).
- **Dependencies:** GeyserMC + Floodgate (required for Bedrock), PlaceholderAPI (recommended), PacketEvents `2.14+` (recommended for `bossbar` priority & GUI Studio camera lock).

---

### Q10. Is KaizerHUD Studio free and open source?
**Yes — 100% free and open source under GPL-3.0.** Every feature in HUD Studio, GUI Studio, J2B Pack Converter, `KaizerCore`, and `KaizerExtension` is unlocked for everyone (Live Code View, clean Readable `.mcpack`, Live Folder Sync, Java HUD Import/Export, BedrockHex RGB) with no license keys, accounts, or subscriptions.

---

### Q11. What is "Widgets Upload"? How do I use it?
**Widgets Upload** converts a Java `widgets.png` (`182×22` px hotbar texture) into Bedrock hotbar slots + selection highlight. Do **not** use the regular **Image (`I`)** tool for hotbar textures — use **Upload Widgets** in the left panel instead.

---

## ภาษาไทย

### Q1. ทำไมต้องใช้ปลั๊กอิน `KaizerCore` (และ `KaizerExtension`)?
`KaizerCore` (`KaizerCore-1.0.7.jar` ซึ่งรวม `KaizerMultiBar` และ `KaizerUI` เดิมเข้าด้วยกัน) คือตัวเชื่อมระหว่างไฟล์ที่ Export จาก KaizerHUD Studio กับเซิร์ฟเวอร์จริง:
- **HUD Studio:** ดึงค่า HP, PAPI Placeholder และเงื่อนไขต่างๆ ส่งให้ผู้เล่น Bedrock แบบเรียลไทม์ผ่าน `bossbar` หรือ `title` โดยไม่กระทบผู้เล่น Java
- **GUI Studio:** แสดงเมนู `TextDisplay` / `Mannequin` ฝั่ง Java และ `SimpleForm` ฝั่ง Bedrock
- **J2B + BedrockHex + Display Bridge:** แปลงสี Hex `#RRGGBB`, SmallCaps และขีดเส้นใต้/ขีดกลางให้ผู้เล่น Bedrock รวมถึงเชื่อม Hologram (`TextDisplay`/`ItemDisplay`/`BlockDisplay` เช่น FancyHolograms) และเกราะ 3D (คู่กับ `KaizerExtension-1.0.2.jar` ใน `plugins/Geyser-Spigot/extensions/`)

---

### Q2. ใช้ BetterHUD / MythicHUD / HappyHUD / CustomNameplates อยู่ ต้องทำยังไง?
ถ้าปลั๊กอิน HUD ฝั่ง Java ส่ง BossBar ให้ผู้เล่น Bedrock ด้วย HUD จะซ้อนหรือกระพริบ **ต้องปิดฝั่ง Bedrock ในปลั๊กอินนั้น**:
- **BetterHUD (`config.yml`):** ตั้ง `disable-to-bedrock-player: true`
- **MythicHUD (`config.yml`):** ตั้ง `disable-geyser-players: true`
- **HappyHUD:** ใช้ Permission กันไม่ให้แสดงกับผู้เล่น Bedrock
- **CustomNameplates (`CustomNameplates/configs/bossbar.yml`):** เพิ่ม `floodgate: false` ใน `conditions` (ดูตัวอย่างเต็มในหน้า [Plugin: KaizerCore](Plugin-KaizerCore))

---

### Q3. ทำไม Export และติดตั้งแล้ว HUD ยังไม่ขึ้นในเกม?
1. ตรวจว่าติดตั้ง **Floodgate** แล้ว และใน `config.yml` ของ GeyserMC ตั้ง `auth-type: floodgate` เรียบร้อย
2. **กรณีใช้ Proxy (Velocity / BungeeCord):** ต้องลง Floodgate บน Proxy ด้วย ตั้ง `send-floodgate-data: true` แล้วคัดลอกไฟล์ `key.pem` จากโฟลเดอร์ Floodgate ของ Proxy ไปวางในทุก Backend server
3. เช็กว่า `bossbar.channel` ใน `plugins/KaizerCore/hud.yml` (หรือรุ่นเก่า `plugins/KaizerMultiBar/config.yml`) ตรงกับที่เลือกตอน Export (`bossbar` หรือ `title`)
4. ลองพิมพ์ `/papi parse me %player_health%` เพื่อตรวจว่า PlaceholderAPI ทำงานปกติ และเช็ก Console ว่ามีข้อความแจ้งเตือนอะไรหรือไม่

---

### Q4. ทำไมตำแหน่ง HUD ในเกมไม่ตรงกับในโปรแกรม?
- **Anchor ไม่ตรงโซน:** ถ้าย้าย Element ไปมุมขวาล่างแต่ลืมเปลี่ยน Anchor จาก `top_left` ตำแหน่งจะเพี้ยนเมื่อเปิดบนจอมือถือ/แท็บเล็ต (เช็กตาราง **3×3 Grid** ให้ตรงมุมเสมอ!)
- **Safe Zone:** แนะนำให้ผู้เล่น Bedrock ปรับ **Settings → Video → Safe Zone** เป็น `100%` (สูงสุด)
- **GUI Scale:** ลองขยับ Offset X/Y ทีละ 1–5 px หากจำเป็น

---

### Q5. Resource Pack (`.mcpack`) ไม่โหลดบน Bedrock
- เช็กว่านามสกุลไฟล์เป็น `.mcpack` (ไม่ใช่ `.zip`) และวางในโฟลเดอร์ `GeyserMC/packs/` ถูกต้อง
- **ต้องรีสตาร์ทเซิร์ฟเวอร์เท่านั้น:** GeyserMC โหลดแพ็คตอนเปิดเซิร์ฟ การพิมพ์ `/reload` จะไม่โหลดแพ็คใหม่
- ให้ผู้เล่น Bedrock ลบแคชแพ็คเก่าที่ **Settings → Storage → Cached Data** แล้วเข้าเกมใหม่

---

### Q6. ปลั๊กอินนี้กระทบผู้เล่น Java Edition ไหม?
**ไม่กระทบครับ** ระบบ HUD, BedrockHex และ Display/Armor Bridge ใน `KaizerCore` ส่งให้เฉพาะผู้เล่น Bedrock เท่านั้น (ยกเว้นกรณีแอดมินแจกสิทธิ์ `kaizermultibar.show` เอง)

---

### Q7. แก้ไข HUD แล้วอัปเดตยังไง?
1. กด Export (`Ctrl+E`) เอา `output.zip` ใหม่
2. นำ `GeyserMC/packs/<namespace>.mcpack` และ `plugins/KaizerCore/hud.yml` (รวมถึง `bedrockhex.json` หากอัปเดต J2B) ไปวางทับของเดิม
3. **รีสตาร์ทเซิร์ฟเวอร์ใหม่ทั้งหมด**
4. แจ้งผู้เล่น Bedrock ให้ล้าง Cached Data หากยังเห็น HUD เก่าค้างอยู่

---

### Q8. แนะนำ PlaceholderAPI Expansion ตัวไหนบ้าง?
พิมพ์ดาวน์โหลดจากในเกมหรือ Console ได้เลย:
```text
/papi ecloud download Player
/papi ecloud download Vault
/papi ecloud download Statistic
/papi ecloud download Server
/papi ecloud download LuckPerms
/papi ecloud download CheckItem
/papi reload
```
ทดสอบค่าได้ตลอดด้วย `/papi parse me %placeholder%`

---

### Q9. รองรับ Server Software และเวอร์ชันอะไรบ้าง?
- **รองรับ:** **Paper** (แนะนำที่สุด), **Purpur**, **Spigot**, **Folia** (`1.21.x – 26.x`, Java 21+)
- **ไม่รองรับ:** Fabric / Forge
- **ปลั๊กอินร่วม:** GeyserMC + Floodgate (จำเป็นสำหรับ Bedrock), PlaceholderAPI (แนะนำ), PacketEvents `2.14+` (แนะนำสำหรับจัดลำดับ `bossbar` และล็อคกล้องเมาส์ใน GUI Studio)

---

### Q10. KaizerHUD Studio ฟรีและ Open Source จริงไหม?
**ใช่ครับ — ฟรี 100% และเปิดเป็น Open Source ภายใต้สัญญาอนุญาต GPL-3.0** ทุกฟีเจอร์ใน HUD Studio, GUI Studio, J2B Pack Converter, `KaizerCore` และ `KaizerExtension` เปิดให้ใช้ครบทั้งหมด (รวม Live Code View, Export `.mcpack` แบบ Readable, Live Folder Sync, Java HUD Import/Export และ BedrockHex RGB) ไม่มีคีย์ ไม่มีบัญชี และไม่มีค่าใช้จ่ายรายเดือน

---

### Q11. "Widgets Upload" คืออะไร ใช้ยังไง?
**Widgets Upload** คือปุ่มอัปโหลดไฟล์ `widgets.png` (`182×22 px`) เพื่อเปลี่ยนลายช่อง Hotbar และกรอบเลือกไอเทมของ Bedrock **ห้ามใช้เครื่องมือ Image (`I`)** ใส่รูป Hotbar ให้ใช้ **Upload Widgets** ในแผงด้านซ้ายแทน
