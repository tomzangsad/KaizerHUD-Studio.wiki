# MCP & AI Assistants

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

KaizerHUD Studio ships a built-in **MCP server** (`kaizer-studio-mcp`) so AI assistants — Claude, Cursor and other [Model Context Protocol](https://modelcontextprotocol.io) clients — can **build inside the app with you**: watch the AI place elements live on the canvas, undo with `Ctrl+Z`, or let it prepare whole projects while the app is closed.

### Setup (1 minute)

1. Open the studio you want (HUD, GUI or DLG) and click the **green MCP pill** on the title bar → **Connect AI (MCP)…** — it copies the exact config for your machine.
2. Paste it into your AI client's MCP config (example):

```json
{
  "mcpServers": {
    "kaizer-studio": {
      "command": "node",
      "args": ["<path-to-KaizerHUD-Studio>/mcp-server/index.mjs"]
    }
  }
}
```

Requires **Node.js 18+** — no `npm install` needed (zero dependencies).

### Live mode vs offline

- **App open (live):** every edit appears instantly in the open window with highlight pulses, toast feedback and `Ctrl+Z` undo. `studio_capture_preview` lets the AI *see* the canvas and iterate on the design.
- **App closed (offline):** the AI edits the project files directly (`projects/`, `gui_projects/`, `dlg_projects/`). They open normally next time.

### What the AI can do

| Studio | Tools |
|---|---|
| **HUD** | `hud_*` — projects, groups, elements, budget inspection, validation, export |
| **GUI** | `list/create/upsert_menu`, `gui_batch_elements`, `link_menus`, `gui_review_menu` (design score), `gui_live` (push drafts to the server), export plugin YAML |
| **Dialogue** | `dlg_*` — projects, 6 bundled examples, style/themes, pages, answers, links, validation, export |
| **Art** | `art_*` — render SVG, draw pixel art, compose procedural layers, generate bars/animations/widgets from scratch in any style |
| **Studio-wide** | `studio_status`, `studio_switch_workspace`, `studio_capture_preview`, layout helpers, undo/redo |

Good first prompt to try: *"Use the kaizer-studio MCP to build me a shop menu with a matching panel/button kit, then review it until the design score is above 85."*

### Safety

- The live bridge listens on `127.0.0.1` only (never the network) with a random per-launch token.
- Publishing to a real server (`gui_live` publish) always asks you first.

---

## ภาษาไทย

KaizerHUD Studio มี **MCP server** ในตัว (`kaizer-studio-mcp`) ให้ AI assistant — Claude, Cursor และ client อื่นที่รองรับ [Model Context Protocol](https://modelcontextprotocol.io) — **ช่วยสร้างในแอปร่วมกับคุณได้**: ดู AI วาง element สด ๆ บน canvas, กด `Ctrl+Z` ย้อนได้ หรือให้มันเตรียมโปรเจกต์ทั้งชุดตอนปิดแอปอยู่ก็ได้

### ติดตั้ง (1 นาที)

1. เปิด studio ที่ต้องการ (HUD, GUI หรือ DLG) แล้วคลิก **ปุ่ม MCP สีเขียว** บนแถบชื่อหน้าต่าง → **Connect AI (MCP)…** — โปรแกรม copy config ที่ถูกต้องของเครื่องคุณให้เลย
2. วางใน config ของ AI client (ตัวอย่าง):

```json
{
  "mcpServers": {
    "kaizer-studio": {
      "command": "node",
      "args": ["<path-to-KaizerHUD-Studio>/mcp-server/index.mjs"]
    }
  }
}
```

ต้องมี **Node.js 18+** — ไม่ต้อง `npm install` (ไม่มี dependency เลย)

### โหมด live กับ offline

- **เปิดแอปอยู่ (live):** ทุกการแก้ขึ้นในหน้าต่างทันที พร้อมไฮไลต์และ toast กด `Ctrl+Z` ย้อนได้ `studio_capture_preview` ทำให้ AI *เห็น* canvas แล้วปรับดีไซน์ต่อเองได้
- **ปิดแอป (offline):** AI แก้ไฟล์โปรเจกต์โดยตรง (`projects/`, `gui_projects/`, `dlg_projects/`) เปิดแอปครั้งหน้าใช้ต่อได้ปกติ

### AI ทำอะไรได้บ้าง

| Studio | เครื่องมือ |
|---|---|
| **HUD** | `hud_*` — โปรเจกต์, กลุ่ม, elements, เช็ก budget, validate, export |
| **GUI** | สร้าง/แก้เมนู, `gui_batch_elements`, `link_menus`, `gui_review_menu` (ให้คะแนนดีไซน์), `gui_live` (ส่ง draft ขึ้นเซิร์ฟเวอร์), export YAML |
| **Dialogue** | `dlg_*` — โปรเจกต์, ตัวอย่างสำเร็จรูป 6 แบบ, ธีม/สไตล์, หน้า, ตัวเลือก, link, validate, export |
| **Art** | `art_*` — วาด SVG, pixel art, layer procedural, generate หลอด/อนิเมชัน/widgets ในสไตล์ใดก็ได้ |
| **ทั้งแอป** | `studio_status`, สลับ workspace, ถ่ายภาพ preview, จัด layout, undo/redo |

ลองพิมพ์แรก ๆ: *"ใช้ kaizer-studio MCP สร้างเมนูร้านค้าพร้อม panel/ปุ่มชุดเดียวกัน แล้ว review จนคะแนนดีไซน์เกิน 85"*

### ความปลอดภัย

- bridge ฟังเฉพาะ `127.0.0.1` (ไม่เปิดออกเน็ตเวิร์ก) พร้อม token สุ่มใหม่ทุกครั้งที่เปิดแอป
- การ publish ขึ้นเซิร์ฟเวอร์จริง (`gui_live` publish) จะถามคุณก่อนเสมอ