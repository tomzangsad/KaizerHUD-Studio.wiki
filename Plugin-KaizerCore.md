# Plugin: KaizerCore

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**KaizerCore** (`1.1.0+`) is the single all-in-one server plugin for **KaizerHUD Studio** (Paper / Purpur / Folia `1.21.x–26.x`, Java 21+).

### Features
- **HUD Studio & Minimap:** Hidden Title Multi-Bank Bedrock HUD (~2,000 bytes), per-token PlaceholderAPI fallback + **MiniMessage** color tags (`<gray>`, `<#RRGGBB>`, `<gradient:...>`) in PAPI values, live Java/Bedrock Minimap (16-direction arrow, Nether cave mode, EssentialsX/CMI/HuskHomes home pins).
- **GUI Studio, Dialogue Studio & KaizerLive Sync:** Mouse-cursor Java menus (`TextDisplay`, including Java 26.x `ATTACK` packet protection), Bedrock server forms, RPG NPC dialogues, World Map with pan/zoom, cooldowns/limits, and `/kcore link` live push/pull.
- **BedrockHex V2 (`bedrock.hex`):** Loads `bedrockhex.json` for OKLab RGB gradients across Chat, Scoreboard, Tab, Actionbar, Titles, Bossbar, Items/Lore (`bedrock.hex.item-glyphs`), GUI Titles, NPCs, and Holograms.
- **Universal Display & FancyHolograms Bridge (`bedrock.display-bridge`):**
  - `BedrockDisplayBridge`: renders `ITEM_DISPLAY` (CraftEngine/IA/Nexo furniture, 3D spinning `type: item` elements, vanilla items/tools) and `BLOCK_DISPLAY` (via Paper runtime `Block.stateById`) on `kaizer:item_display` with 60fps MoLang billboards.
  - `BedrockTextDisplayBridge`: adds pixel-accurate **`LEFT` / `RIGHT` alignment** and smooth **`VERTICAL` / `HORIZONTAL` single-axis billboard tracking** to Geyser 2.12+'s `TEXT_DISPLAY` renderer.
- **Native 1-Entity ModelEngine 4 & BetterModel 3.x (`BedrockModelBridge`)**, **Custom 2D/3D Elytra (`bedrock.custom-elytras`)**, **Built-in MoreRows (`bedrock.more-rows`)**, **Thrown Trident Fix (`bedrock.fix-thrown-tridents`)**, and **Java font-art item tooltips on Bedrock (`bedrock.custom-tooltips`, from the J2B Tooltip tab)**.
- **Velocity Proxy Support (`bedrock.proxy-link: true`):** Pairs with [KaizerProxy](Plugin-KaizerProxy) on Velocity when Geyser runs on the proxy (reads J2B manifests from `plugins/KaizerCore/packs/` and `bedrock.pack-folders`).

### Commands & Permissions
- `/kcore open <menu> [player]`, `close`, `list`, `reload`, `fov <deg>`, `speed <x>` (`/kui` alias works too)
- `/kcore hud [toggle|reload|status]` (`/kzbos` alias works too)
- `/kcore minimap [on|off|status]`
- `/kcore hex <test|status|mode|material|preview|reload>`
- `/kcore trident <y|back|debug> [value]`
- `/kcore link` · `unlink` · `live`
- **Permissions:** `kaizerui.use`, `kaizerui.admin`, `kaizerui.live`, `kaizerui.minimap`, `kaizerui.update`, `kaizerui.hex.chat`, `kaizermultibar.command`, `kaizermultibar.show`

---

## ภาษาไทย

**KaizerCore** (`1.1.0+`) คือปลั๊กอินเซิร์ฟเวอร์ครบวงจรตัวเดียวสำหรับ **KaizerHUD Studio** (Paper / Purpur / Folia `1.21.x–26.x`, Java 21+)

### ความสามารถหลัก
- **HUD Studio + มินิแมพ / World Map** ทั้งฝั่ง Java และ Bedrock พร้อมรองรับ **MiniMessage** ในค่า PAPI และ fallback ทีละ token กัน placeholder พัง
- **GUI Studio, Dialogue Studio + KaizerLive Sync** (`/kcore link`)
- **BedrockHex V2:** ไล่สี RGB OKLab บน Bedrock ครบทุกช่องทางข้อความ (เลือกเปิด/ปิด glyph ไอเทมได้ผ่าน `bedrock.hex.item-glyphs`)
- **Universal Display & FancyHolograms Bridge:** รองรับครบ `TEXT_DISPLAY` (จัดแนวซ้าย/ขวาตรงขอบ + หมุน `VERTICAL`/`HORIZONTAL`), `BLOCK_DISPLAY`, `ITEM_DISPLAY`, เฟอร์นิเจอร์ CraftEngine/IA/Nexo และลูกโลกหมุน 3D
- **ModelEngine 4 & BetterModel 3.x แบบ 1 Entity**, **Custom 2D/3D Elytra**, **MoreRows ในตัว**, **แก้สามง่ามลอย 3D** และ **tooltip ไอเทมแบบวาดด้วยฟอนต์ของ Java บน Bedrock (`bedrock.custom-tooltips` จากแท็บ Tooltip ของ J2B)**
- **รองรับ Velocity Proxy (`bedrock.proxy-link: true`):** ทำงานคู่กับ [KaizerProxy](Plugin-KaizerProxy) เมื่อรัน Geyser บน Velocity (อ่าน manifest J2B จาก `plugins/KaizerCore/packs/` และ `bedrock.pack-folders`)

### คำสั่งหลัก
- `/kcore open|close|list|reload|fov|speed` (`/kui` ยังใช้ได้)
- `/kcore hud [toggle|reload|status]` (`/kzbos` ยังใช้ได้)
- `/kcore minimap [on|off|status]`
- `/kcore hex <test|status|mode|material|preview|reload>`
- `/kcore trident <y|back|debug> [value]`
- `/kcore link` · `unlink` · `live`
