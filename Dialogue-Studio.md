# Dialogue Studio Guide

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

Design interactive **NPC conversations** once in **Dialogue Studio (DLG)** (switch using the **DLG** tab on the top bar or **File → Switch to Dialogue Studio**) and export for **both Java and Bedrock**:

- **Java (`KaizerCore` plugin):** The conversation renders as a themed hologram UI in front of the player — the NPC text types out letter by letter, players scroll the hotbar (or press number keys) to pick a choice and click to confirm.
- **Bedrock (`.mcpack` + Geyser):** The same dialogue renders with the themed textures through the Bedrock UI layer (`hybrid`, `hud`, or `form` mode).

Start a dialogue in game with `/kcore dlg start <id>`.

---

### 1. Projects & Autosave

- Every change **autosaves** — there is no save button and nothing to lose.
- **File → Open Dialogue Projects… (Ctrl+O)** lists all saved dialogues, switch or delete them.
- **File → New Dialogue (Ctrl+N)** creates a blank project; the previous one stays safe in the Open list.
- **File → Import LuxDialogues (.yml)… (Ctrl+I)** migrates existing LuxDialogues YAML — pages, answers, settings, sounds and colors come over, and a matching theme is picked automatically.

### 2. Pages & Choices

- A **page** is one NPC message: speaker, lines (hex colors like `&#f5c542` and PAPI like `%player_name%` supported). Long lines split into multiple parts automatically in game.
- **After this page:** *Choices* (player picks), *Next Page* (auto-continue chain via `goto`), or *End*.
- Each **choice** can: go to another page, show a short **reply** and close, or just close.
- **Condition** hides a choice unless it passes — `perm:some.node` or a PAPI expression like `%player_level% >= 10`.
- **Actions** run on click or before/after/exit a page: `console:`, `player:`, `message:`, `sound:`, `menu:` (opens a GUI Studio menu).
- The **Flow** tab draws the page graph — use it to spot unreachable pages and dead ends.
- Click a choice header to **collapse** it — handy for large branching dialogues.

### 3. Themes, Style & Examples (`M`)

- **6 built-in procedural themes** — `royal_kingdom`, `warm_parchment`, `emerald_grove`, `cyber_neon`, `void_arcane`, `frost_citadel` — each ships its own Java glyph art and Bedrock textures, generated 100% in code.
- **Example Dialogues tab** — 6 ready-made projects (quest giver, shopkeeper, story chain, sci-fi terminal, warlock, fisher), each in a different theme and demonstrating different features. Loading one creates a *new* project; your current work stays safe.
- **Style tab** — override colors (name/dialogue/answer/selected), typing/selection/confirm sounds, typing speed, freeze effect, bedrock mode, and upload custom PNG textures per part (they override the theme piece by piece).

### 4. Export (Ctrl+E)

The validator runs first — duplicate page ids, broken links, unreachable pages, and empty text must be fixed. The bundle zip contains:

| File | Purpose |
|---|---|
| `plugins/KaizerCore/dialogues/<id>.yml` | Dialogue definition (auto-split parts, conditions, actions) |
| `{namespace}.mcpack` | Bedrock resource pack → Geyser `packs/` folder |
| Java pack overlay | For your pack host: CraftEngine, ItemsAdder, Nexo, Oraxen, or plain zip |

Unzip into the server, reload, then test with `/kcore dlg start <id>`.

---

## ภาษาไทย

ออกแบบ **บทสนทนา NPC แบบโต้ตอบ** ครั้งเดียวใน **Dialogue Studio (DLG)** (สลับด้วยแท็บ **DLG** บนแถบบน หรือ **File → Switch to Dialogue Studio**) แล้ว export ใช้ได้ทั้ง **Java และ Bedrock**:

- **Java (ปลั๊กอิน `KaizerCore`):** บทสนทนาแสดงเป็น UI ธีมสวยลอยอยู่ตรงหน้าผู้เล่น — ข้อความ NPC ไล่พิมพ์ทีละตัวอักษร ผู้เล่นหมุน hotbar (หรือกดตัวเลข) เพื่อเลือกคำตอบแล้วคลิกยืนยัน
- **Bedrock (`.mcpack` + Geyser):** บทสนทนาเดียวกันแสดงผลด้วย texture ธีมผ่านชั้น UI ของ Bedrock (โหมด `hybrid`, `hud` หรือ `form`)

เริ่มบทสนทนาในเกมด้วย `/kcore dlg start <id>`

---

### 1. โปรเจกต์และ Autosave

- ทุกการเปลี่ยนแปลง **บันทึกอัตโนมัติ** — ไม่มีปุ่ม save และไม่มีอะไรหาย
- **File → Open Dialogue Projects… (Ctrl+O)** แสดงบทสนทนาที่บันทึกไว้ทั้งหมด สลับหรือลบได้
- **File → New Dialogue (Ctrl+N)** สร้างโปรเจกต์เปล่า โปรเจกต์เดิมยังอยู่ครบในรายการ Open
- **File → Import LuxDialogues (.yml)… (Ctrl+I)** ย้ายบทสนทนาจาก LuxDialogues — หน้า, คำตอบ, การตั้งค่า, เสียง และสีมาครบ พร้อมเลือกธีมที่เหมาะให้อัตโนมัติ

### 2. หน้าและตัวเลือก

- **หน้า** คือข้อความ NPC หนึ่งชุด: ชื่อผู้พูด, บรรทัดข้อความ (รองรับสี hex เช่น `&#f5c542` และ PAPI เช่น `%player_name%`) ข้อความยาวถูกแบ่งเป็นหลาย part อัตโนมัติในเกม
- **After this page:** *Choices* (ให้ผู้เล่นเลือก), *Next Page* (ไปหน้าถัดไปอัตโนมัติผ่าน `goto`) หรือ *End*
- **ตัวเลือก** แต่ละอันทำได้: ไปหน้าอื่น, แสดง **reply** สั้น ๆ แล้วปิด หรือปิดเลย
- **เงื่อนไข** ซ่อนตัวเลือกจนกว่าจะผ่าน — `perm:some.node` หรือนิพจน์ PAPI เช่น `%player_level% >= 10`
- **แอ็กชัน** รันตอนกดเลือกหรือก่อน/หลัง/ออกจากหน้า: `console:`, `player:`, `message:`, `sound:`, `menu:` (เปิดเมนู GUI Studio)
- แท็บ **Flow** วาดผังการเชื่อมหน้า — ใช้หาหน้าที่ไปไม่ถึงหรือทางตัน
- คลิกหัวการ์ดตัวเลือกเพื่อ **พับเก็บ** — สะดวกเวลาบทสนทนาแยกเส้นทางเยอะ

### 3. ธีม สไตล์ และตัวอย่าง (`M`)

- **ธีมในตัว 6 แบบ** — `royal_kingdom`, `warm_parchment`, `emerald_grove`, `cyber_neon`, `void_arcane`, `frost_citadel` — แต่ละธีมมี art สำหรับ Java และ Bedrock ของตัวเอง generate ด้วยโค้ด 100%
- **แท็บ Example Dialogues** — 6 โปรเจกต์สำเร็จรูป (ผู้ให้เควส, ร้านค้า, เรื่องเล่าต่อเนื่อง, เทอร์มินัล sci-fi, จอมเวท, ชาวประมง) คนละธีมและสาธิตฟีเจอร์คนละอย่าง โหลดแล้วกลายเป็นโปรเจกต์ *ใหม่* — งานเดิมไม่หาย
- **แท็บ Style** — ปรับสี (ชื่อ/บทสนทนา/ตัวเลือก/ตัวที่เลือก), เสียงพิมพ์/เลือก/ยืนยัน, ความเร็วพิมพ์, เอฟเฟกต์ล็อกตัว, โหมด Bedrock และอัปโหลด PNG ของตัวเองทีละชิ้น (ทับธีมเฉพาะส่วน)

### 4. Export (Ctrl+E)

ระบบตรวจสอบก่อนเสมอ — id หน้าซ้ำ, ลิงก์ขาด, หน้าที่ไปไม่ถึง และข้อความว่างต้องแก้ให้ผ่านก่อน ไฟล์ zip ที่ได้ประกอบด้วย:

| ไฟล์ | หน้าที่ |
|---|---|
| `plugins/KaizerCore/dialogues/<id>.yml` | นิยามบทสนทนา (แบ่ง part อัตโนมัติ, เงื่อนไข, แอ็กชัน) |
| `{namespace}.mcpack` | resource pack ของ Bedrock → โฟลเดอร์ `packs/` ของ Geyser |
| Java pack overlay | ตาม pack host: CraftEngine, ItemsAdder, Nexo, Oraxen หรือ zip เปล่า |

แตก zip ลงเซิร์ฟเวอร์ รีโหลด แล้วทดสอบด้วย `/kcore dlg start <id>`