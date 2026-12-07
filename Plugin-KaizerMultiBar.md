# Plugin: KaizerMultiBar (`2.1.0` — Legacy)

> **Superseded by [`KaizerCore`](Plugin-KaizerCore):** Starting with KaizerHUD Studio `v1.1.x`, `KaizerMultiBar` and `KaizerUI` have been merged into a single unified plugin (**[`Plugin: KaizerCore`](Plugin-KaizerCore)**) that adds BedrockHex RGB + Underline/Strikethrough, Display/Hologram Bridge, Custom Armor Bridge, Minimap, and Live Sync. New deployments should install **`KaizerCore`** instead; this page is kept for legacy servers still running `KaizerMultiBar-2.1.0.jar`.  
> **รวมเข้ากับ [`KaizerCore`](Plugin-KaizerCore) แล้ว:** ตั้งแต่ KaizerHUD Studio `v1.1.x` เป็นต้นมา `KaizerMultiBar` และ `KaizerUI` ถูกรวมเป็นปลั๊กอินเดียวคือ **[`Plugin: KaizerCore`](Plugin-KaizerCore)** แนะนำให้เซิร์ฟเวอร์ใหม่ใช้ **`KaizerCore`** แทน (หน้านี้เก็บไว้สำหรับอ้างอิงรุ่นเก่าเท่านั้น)

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**`KaizerMultiBar`** (`KaizerMultiBar-2.1.0.jar`) streams HUD values (HP, Food, Armor, Oxygen, EXP, PlaceholderAPI text slots, custom bars, and visibility flags) to **Bedrock Edition players**, powering the `.mcpack` exported from HUD Studio.

> **100% Free & Open Source:** No license key and no separate loader plugin required — just one `.jar` file.

### 1. Server Requirements

| Dependency | Status | Notes |
|---|---|---|
| **Paper / Purpur / Folia** `1.21.x – 26.x` | Required | Built on Java 21 (`folia-supported: true`) |
| **GeyserMC** + **Floodgate** | Required | Detects Bedrock players cleanly without touching Java players |
| **PlaceholderAPI** | Recommended | Required for PAPI text slots, custom bars, and visibility conditions |
| **PacketEvents** `2.14+` | Recommended | Keeps KaizerMultiBar's boss bar on top when using the `bossbar` channel |

### 2. Installation

1. Download `KaizerMultiBar-2.1.0.jar` from **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)** and drop it into `plugins/`.
2. Export your HUD from **KaizerHUD Studio** (`Ctrl+E` → `output.zip`):
   - Copy `GeyserMC/packs/<namespace>.mcpack` into your Geyser `packs/` folder.
   - Copy `plugins/KaizerMultiBar/config.yml` into `plugins/KaizerMultiBar/`.
3. **Full server restart** (GeyserMC loads `.mcpack` files only on startup; `/reload` is not enough).

### 3. Data Channels (`bossbar.channel`)

| Channel | Transport | Pros | Notes |
|---|---|---|---|
| `bossbar` *(default)* | Boss bar | Persistent data; never clashes with other plugins' messages | Recommended with `PacketEvents 2.14+` |
| `title` | Hidden title | No custom boss bar needed; other plugins' boss bars work normally | Any active title from another plugin clears when HUD updates; repeats every `channel-resend-ticks` (`100` = 5s; `0` = change-only); does not need PacketEvents |

> The value in `plugins/KaizerMultiBar/config.yml` **must match** the **Bedrock data channel** you selected when exporting from KaizerHUD Studio (the exported `config.yml` sets this automatically).

### 4. `config.yml` Reference

```yaml
# permissions | kaizermultibar.show
bossbar:
  enabled: true
  toggle-command: /kzbos
  combine-into-one: true
  update-interval: 5          # ticks between HUD updates
  length-unit: bytes          # "bytes" (UTF-8, matches Bedrock %.Ns) or "chars"
  channel: bossbar            # bossbar (default) | title
  channel-resend-ticks: 100   # title channel only (0 = only on change)
  bars-length: 100            # sum of bar pad-lengths (auto-written by Studio)

  bars:
    health_bar: { text: "@1%kaizerbar_hpprefix%%kaizerbar_hp%", pad-length: 6 }
    food_bar:   { text: "@2%kaizerbar_foodprefix%%kaizerbar_food%", pad-length: 6 }
    armor_bar:  { text: "@3a%kaizerbar_armor%", pad-length: 6 }
    oxygen_bar: { text: "@4o%kaizerbar_oxy%", pad-length: 6 }
    exp_bar:    { text: "@5ex%kaizerbar_exp%", pad-length: 6 }

  slots:
    # slot_1:
    #   text: "%your_placeholder%"
    #   pad-length: 50

bar-steps: 16
status-prefix:
  health:
    default: "h"
    special:
      FREEZING: { enabled: true, prefix: "fz" }
    effects:
      enabled: true
      ABSORPTION:   { enabled: true, prefix: "ab" }
      HEALTH_BOOST: { enabled: true, prefix: "hb" }
      REGENERATION: { enabled: true, prefix: "r" }
      WITHER:       { enabled: true, prefix: "w" }
      POISON:       { enabled: true, prefix: "p" }
  food:
    default: "f"
    effects:
      enabled: true
      HUNGER:     { enabled: true, prefix: "g" }
      SATURATION: { enabled: true, prefix: "s" }
```

### 5. Commands & Permissions

| Command / Permission | Description | Default |
|---|---|---|
| `/kzbos` | Toggle HUD visibility per player | `kaizermultibar.command` (`op`) |
| `/kzbos reload` | Reload `config.yml` without restarting *(still restart Geyser after `.mcpack` edits)* | `kaizermultibar.command` (`op`) |
| `kaizermultibar.show` | Allow non-Bedrock / Java players to view KaizerMultiBar bossbar if desired | `false` |

### 6. Disabling Bedrock HUD Output on Other Java HUD Plugins

If you run a Java HUD plugin alongside KaizerMultiBar, disable its output for Bedrock players so bossbars do not clash:
- **BetterHUD (`config.yml`):**
  ```yaml
  disable-to-bedrock-player: true
  ```
- **MythicHUD (`config.yml`):**
  ```yaml
  disable-geyser-players: true
  ```
- **HappyHUD:** Restrict HUD visibility via permissions so Bedrock players are excluded.
- **CustomNameplates (`CustomNameplates/configs/bossbar.yml`):** add `floodgate: false` under `conditions`:
  ```yaml
  bossbar_1:
    conditions:
      condition_1:
        type: permission
        refresh-interval: 20
        value:
          - bossbar.show
        floodgate: false
  ```

---

## ภาษาไทย

**`KaizerMultiBar`** (`KaizerMultiBar-2.1.0.jar`) เป็นปลั๊กอินฝั่งเซิร์ฟเวอร์ที่ส่งข้อมูล HUD (HP / อาหาร / เกราะ / อากาศ / EXP / ข้อความ PAPI / Custom bars / เงื่อนไขแสดงผล) ไปยัง **ผู้เล่น Bedrock Edition** เพื่อแสดงผลร่วมกับ `.mcpack` ที่ Export จาก HUD Studio

> **ฟรี 100% (Open Source GPL-3.0):** ไม่ต้องใส่ License Key และไม่มี Loader แยกแล้ว ใช้ไฟล์ `.jar` เดียวจบ

### 1. สิ่งที่เซิร์ฟเวอร์ต้องมี

| ปลั๊กอิน | สถานะ | หมายเหตุ |
|---|---|---|
| **Paper / Purpur / Folia** `1.21.x – 26.x` | จำเป็น | บิลด์ด้วย Java 21 และรองรับ Folia (`folia-supported: true`) |
| **GeyserMC** + **Floodgate** | จำเป็น | ตรวจจับผู้เล่น Bedrock อัตโนมัติ (ไม่รบกวนผู้เล่น Java) |
| **PlaceholderAPI** | แนะนำ | ต้องมีหากใช้ข้อความ PAPI, Custom bar หรือเงื่อนไข Visibility |
| **PacketEvents** `2.14+` | แนะนำ | ช่วยดัน bossbar ของเราให้อยู่บนสุดเมื่อใช้โหมด `bossbar` |

### 2. วิธีติดตั้ง

1. ดาวน์โหลด `KaizerMultiBar-2.1.0.jar` จาก **[GitHub Releases](https://github.com/tomzangsad/KaizerHUD-Studio/releases/latest)** ไปวางในโฟลเดอร์ `plugins/`
2. Export งานจาก **KaizerHUD Studio** (`Ctrl+E` → `output.zip`):
   - นำ `GeyserMC/packs/<namespace>.mcpack` ไปใส่ในโฟลเดอร์ `packs/` ของ Geyser
   - นำ `plugins/KaizerMultiBar/config.yml` ไปใส่ใน `plugins/KaizerMultiBar/`
3. **รีสตาร์ทเซิร์ฟเวอร์เต็มรูปแบบ** (GeyserMC โหลด `.mcpack` ตอนเปิดเซิร์ฟเท่านั้น การ `/reload` จะไม่โหลดแพ็คใหม่)

### 3. ช่องทางส่งข้อมูล (`bossbar.channel`)

| ช่องทาง | ส่งผ่าน | ข้อดี | ข้อควรรู้ |
|---|---|---|---|
| `bossbar` *(ค่าเริ่มต้น)* | Boss bar | ข้อมูลค้างตลอด ไม่ทับข้อความปลั๊กอินอื่น | แนะนำให้มี `PacketEvents 2.14+` ช่วยจัดลำดับบนสุด |
| `title` | Hidden title | ไม่มี Boss bar ของเรา ทำให้ Boss bar ปลั๊กอินอื่นขึ้นปกติ | Title ที่ค้างอยู่ของปลั๊กอินอื่นจะถูกลบเมื่อข้อมูลอัปเดต; ส่งซ้ำทุก `channel-resend-ticks` (`100` = 5 วิ, `0` = เมื่อเปลี่ยน); ไม่ต้องใช้ PacketEvents |

> ค่า `channel` ใน `plugins/KaizerMultiBar/config.yml` **ต้องตรงกับ** ช่องทางที่เลือกตอน Export จากโปรแกรม (ไฟล์ `config.yml` ที่ Export ออกมาจะตั้งค่านี้ให้ตรงอยู่แล้ว)

### 4. โครงสร้าง `config.yml` หลัก

```yaml
# permissions | kaizermultibar.show
bossbar:
  enabled: true
  toggle-command: /kzbos
  combine-into-one: true
  update-interval: 5          # อัปเดตทุกกี่ tick
  length-unit: bytes          # "bytes" (UTF-8 ให้ตรงกับ %.Ns ของ Bedrock) หรือ "chars"
  channel: bossbar            # bossbar (ค่าเริ่ม) | title
  channel-resend-ticks: 100   # เฉพาะโหมด title (0 = ส่งเฉพาะตอนเปลี่ยน)
  bars-length: 100            # ความยาวรวมของ bars (โปรแกรมคำนวณให้)
```

### 5. คำสั่งและ Permission

| คำสั่ง / Permission | หน้าที่ | ค่าเริ่มต้น |
|---|---|---|
| `/kzbos` | ซ่อน/แสดง HUD รายบุคคล | `kaizermultibar.command` (`op`) |
| `/kzbos reload` | รีโหลด `config.yml` *(ถ้าแก้ `.mcpack` ต้องรีสตาร์ทเซิร์ฟเท่านั้น)* | `kaizermultibar.command` (`op`) |
| `kaizermultibar.show` | อนุญาตให้ผู้เล่นที่ไม่ได้ตรวจจับว่าเป็น Bedrock เห็น HUD (ถ้าต้องการ) | `false` |

### 6. การปิดปลั๊กอิน HUD ฝั่ง Java ไม่ให้ชนกับผู้เล่น Bedrock

หากเปิดใช้ปลั๊กอิน HUD ฝั่ง Java ควบคู่ไปด้วย **ต้องปิดการแสดงผลสำหรับผู้เล่น Bedrock/Floodgate** ดังนี้:
- **BetterHUD (`config.yml`):**
  ```yaml
  disable-to-bedrock-player: true
  ```
- **MythicHUD (`config.yml`):**
  ```yaml
  disable-geyser-players: true
  ```
- **HappyHUD:** ใช้ระบบ Permission เพื่อกันไม่ให้แสดงผลกับผู้เล่น Bedrock
- **CustomNameplates (`CustomNameplates/configs/bossbar.yml`):** เพิ่ม `floodgate: false` ใน `conditions`:
  ```yaml
  bossbar_1:
    conditions:
      condition_1:
        type: permission
        refresh-interval: 20
        value:
          - bossbar.show
        floodgate: false
  ```
