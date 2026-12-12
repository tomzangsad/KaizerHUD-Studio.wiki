# Plugin: KaizerCore

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**KaizerCore** (`1.1.2+`) is the single all-in-one server plugin for **KaizerHUD Studio** (Paper / Purpur / Folia `1.21.x–26.x`, Java 21+).

### Features
- **Addon System (`plugins/KaizerCore/addons/*.jar`) & Optional Skript Bridge:** Drop in custom Java Addons (`kz.kaizercore.api.addon`) with zero-restart hot-reload (`/kcore addons`) or wire live UI logic via [Skript](Addons-and-Skript) (`softdepend: [Skript]`, zero overhead when absent) — works across both Java and Bedrock.
- **Real Mouse Java Menus (1.21.6+) & Bedrock Dynamic HUD (`java.real-mouse`, `bedrock.dynamic-hud`):** Opens native Java Dialog windows with a real cursor and zero-flicker Bedrock Dynamic HUD overlays (Windows & Mobile touch) with auto-hidden 9-slot hotbar, translucent backdrop (`alpha: 0.52`), multi-line RGB tooltips, crisp Thai/thin-script rendering, in-place tab switching, inline pixel controls (remembered across rejoin/respawn), and automatic Hologram fallback for older Java clients.
- **Live Kaizer Market (`/market`) & 3D Icon Fonts (`CustomIconIndex`):** Built-in **zAuctionHouse v4** integration (`AuctionHook`) with live search, categories, sorting, pagination, native sell prompt (`+ SELL`), and 3D purchase confirmation (`market_confirm`), plus automatic `18×18` / `38×38` Java custom 2D/3D and vanilla 3D icon font sheets synced to **CraftEngine, ItemsAdder, Nexo, and Oraxen**.
- **HUD Studio & Minimap:** Hidden Title Multi-Bank Bedrock HUD (~2,000 bytes), per-token PlaceholderAPI fallback + **MiniMessage** color tags (`<gray>`, `<#RRGGBB>`, `<gradient:...>`) in PAPI values, live Java/Bedrock Minimap (16-direction arrow, Nether cave mode, EssentialsX/CMI/HuskHomes home pins).
- **GUI Studio, Dialogue Studio & KaizerLive Sync:** Hologram cursor menus (`TextDisplay`), Bedrock server forms, RPG NPC dialogues (`/kcore dlg`), World Map with pan/zoom, cooldowns/limits, and `/kcore link` live push/pull.
- **BedrockHex V2 (`bedrock.hex`):** Loads `bedrockhex.json` for OKLab RGB gradients across Chat, Scoreboard, Tab, Actionbar, Titles, Bossbar, Items/Lore (`bedrock.hex.item-glyphs`), GUI Titles, NPCs, and Holograms.
- **Universal Display & FancyHolograms Bridge (`bedrock.display-bridge`):**
  - `BedrockDisplayBridge`: renders `ITEM_DISPLAY` (CraftEngine/IA/Nexo furniture, 3D spinning `type: item` elements, vanilla items/tools) and `BLOCK_DISPLAY` (via Paper runtime `Block.stateById`) on `kaizer:item_display` with 60fps MoLang billboards.
  - `BedrockTextDisplayBridge`: adds pixel-accurate **`LEFT` / `RIGHT` alignment** and smooth **`VERTICAL` / `HORIZONTAL` single-axis billboard tracking** to Geyser 2.12+'s `TEXT_DISPLAY` renderer.
- **Native 1-Entity ModelEngine 4 & BetterModel 3.x (`BedrockModelBridge`)**, **Custom 2D/3D Elytra (`bedrock.custom-elytras`)**, **Built-in MoreRows (`bedrock.more-rows`)**, **Thrown Trident Fix (`bedrock.fix-thrown-tridents`)**, and **Java font-art item tooltips on Bedrock (`bedrock.custom-tooltips`, from the J2B Tooltip tab)**.
- **Velocity Proxy Support (`bedrock.proxy-link: true`):** Pairs with [KaizerProxy](Plugin-KaizerProxy) on Velocity when Geyser runs on the proxy (reads J2B manifests from `plugins/KaizerCore/packs/` and `bedrock.pack-folders`).

### Commands & Permissions
- `/kcore open <menu> [player]`, `close`, `list`, `reload`, `fov <deg>`, `speed <x>`, `mousetest [small|medium|large]` (`/kui` alias works too)
- `/kcore addons <list|info <id>|reload [id]>` — manage Java Addon JARs & check Skript bridge status
- `/kcore dlg start <id> [page] [player]` · `stop [player]` · `list` · `reload`
- `/kcore hud [toggle|reload|status]` (`/kzbos` alias works too)
- `/kcore minimap [on|off|status]`
- `/kcore hex <test|status|mode|material|preview|reload>`
- `/kcore trident <y|back|debug> [value]`
- `/kcore link` · `unlink` · `live`
- **Permissions:** `kaizerui.use`, `kaizerui.admin`, `kaizerui.live`, `kaizerui.minimap`, `kaizerui.update`, `kaizerui.hex.chat`, `kaizermultibar.command`, `kaizermultibar.show`

---

## ภาษาไทย

**KaizerCore** (`1.1.2+`) คือปลั๊กอินเซิร์ฟเวอร์ครบวงจรตัวเดียวสำหรับ **KaizerHUD Studio** (Paper / Purpur / Folia `1.21.x–26.x`, Java 21+)

### ความสามารถหลัก
- **ระบบ Addon (`plugins/KaizerCore/addons/*.jar`) และเชื่อม Skript อัตโนมัติ:** นำไฟล์ Addon `.jar` มาวางเพิ่มระบบเกมพร้อม Hot-Reload (`/kcore addons`) หรือเขียนสคริปต์ `.sk` ด้วย [Skript](Addons-and-Skript) (`softdepend: [Skript]` ไม่ลงไม่กินเครื่อง) ทำงานได้ทั้ง Java และ Bedrock
- **เมนูเมาส์จริง Java (1.21.6+) และ Bedrock Dynamic HUD (`java.real-mouse`, `bedrock.dynamic-hud`):** เปิดหน้าต่าง Java Dialog พร้อมเมาส์จริง และหน้าต่าง Bedrock Dynamic HUD แบบไม่กระพริบ (ทั้ง Windows และมือถือ) ซ่อน Hotbar 9 ช่องอัตโนมัติ พื้นหลังดำโปร่งแสง Tooltip หลายบรรทัดไล่สี RGB ฟอนต์ไทยคมชัด สลับแท็บได้ทันที ตัวควบคุมแบบพิกเซลจำค่าข้ามการเข้าเกมได้ และตกกลับไปเป็นโฮโลแกรมอัตโนมัติบน Java รุ่นเก่า
- **ตลาดผู้เล่นจริง Kaizer Market (`/market`) และฟอนต์ไอคอน 3D (`CustomIconIndex`):** เชื่อม **zAuctionHouse v4** ครบระบบ (ค้นหา แยกหมวด เรียงลำดับ หน้ายืนยันการซื้อ `market_confirm` ลงขาย `+ SELL` ไม่เด้งหน้ากล่องเดิม) พร้อมสร้างชีตฟอนต์ไอคอน `18×18` / `38×38` ฝั่ง Java อัตโนมัติรองรับทั้ง **CraftEngine, ItemsAdder, Nexo และ Oraxen**
- **HUD Studio + มินิแมพ / World Map** ทั้งฝั่ง Java และ Bedrock พร้อมรองรับ **MiniMessage** ในค่า PAPI และ fallback ทีละ token กัน placeholder พัง
- **GUI Studio, Dialogue Studio (`/kcore dlg`) + KaizerLive Sync** (`/kcore link`)
- **BedrockHex V2:** ไล่สี RGB OKLab บน Bedrock ครบทุกช่องทางข้อความ (เลือกเปิด/ปิด glyph ไอเทมได้ผ่าน `bedrock.hex.item-glyphs`)
- **Universal Display & FancyHolograms Bridge:** รองรับครบ `TEXT_DISPLAY` (จัดแนวซ้าย/ขวาตรงขอบ + หมุน `VERTICAL`/`HORIZONTAL`), `BLOCK_DISPLAY`, `ITEM_DISPLAY`, เฟอร์นิเจอร์ CraftEngine/IA/Nexo และลูกโลกหมุน 3D
- **ModelEngine 4 & BetterModel 3.x แบบ 1 Entity**, **Custom 2D/3D Elytra**, **MoreRows ในตัว**, **แก้สามง่ามลอย 3D** และ **tooltip ไอเทมแบบวาดด้วยฟอนต์ของ Java บน Bedrock (`bedrock.custom-tooltips` จากแท็บ Tooltip ของ J2B)**
- **รองรับ Velocity Proxy (`bedrock.proxy-link: true`):** ทำงานคู่กับ [KaizerProxy](Plugin-KaizerProxy) เมื่อรัน Geyser บน Velocity (อ่าน manifest J2B จาก `plugins/KaizerCore/packs/` และ `bedrock.pack-folders`)

### คำสั่งหลัก
- `/kcore open|close|list|reload|fov|speed|mousetest` (`/kui` ยังใช้ได้)
- `/kcore addons <list|info <id>|reload [id]>` — จัดการ Java Addon และดูสถานะ Skript
- `/kcore dlg start <id> [page] [player]` · `stop [player]` · `list` · `reload`
- `/kcore hud [toggle|reload|status]` (`/kzbos` ยังใช้ได้)
- `/kcore minimap [on|off|status]`
- `/kcore hex <test|status|mode|material|preview|reload>`
- `/kcore trident <y|back|debug> [value]`
- `/kcore link` · `unlink` · `live`
