# MCP & AI Assistants

[English](#english) · [ภาษาไทย](#ภาษาไทย)

---

## English

**Tell an AI what you want and watch it build in KaizerHUD Studio.** The studio ships a built-in **MCP server** (`kaizer-studio-mcp`). **Claude**, **Google Antigravity**, **Gemini CLI** and other [Model Context Protocol](https://modelcontextprotocol.io) apps can use it to make GUI menus, HUDs and dialogues **inside the app with you**. Every change shows up live on the canvas, and `Ctrl+Z` undoes it.

### Why use it

- **Start from one sentence:** "a warp menu for my survival server" is enough. The AI asks a few short questions (style, colour, size…) and then builds.
- **Real art, not grey boxes:** it draws a matching kit (panels, cards, normal + hover buttons) in one style: Bedrock new UI, dark fantasy, cyberpunk, anime glass, cozy pixel, esports minimal or parchment RPG.
- **It checks its own work:** a design score (contrast, spacing, overlaps, text that does not fit), plus a screenshot of the canvas that it looks at and fixes until the page is clean.
- **Everything stays editable:** the result is a normal Studio project, so you can keep editing it by hand.
- **Free, local, no account:** the server runs on your PC. The live bridge only listens on `127.0.0.1`.

### How it goes

1. You: *"Make me a shop menu."*
2. The AI asks what you want: a **form** to click through if your AI app supports it, otherwise a few questions in chat. Skip them by saying *"just build it"*.
3. It draws the art kit, lays out the page, adds hover pictures and motion, and links the pages.
4. It reviews the page (score ≥ 85–90) and checks a screenshot.
5. You test it in game (Live Sync draft) or export, and tell it what to change.

### Setup (2 minutes)

**You need:** KaizerHUD Studio, [Node.js 18+](https://nodejs.org) (no `npm install`), and an AI app that supports MCP.

1. Open KaizerHUD Studio (HUD, GUI or DLG workspace). Click the **MCP** button at the top right of the title bar ①.

   ![Where the MCP button is: top right of the title bar, next to the window buttons](https://raw.githubusercontent.com/wiki/tomzangsad/KaizerHUD-Studio/images/mcp/mcp-1-open-connect.png)

2. The **Connect AI (MCP Live Bridge)** window opens:

   ![Connect AI window: live status, config JSON and the Copy Config JSON button](https://raw.githubusercontent.com/wiki/tomzangsad/KaizerHUD-Studio/images/mcp/mcp-2-copy-config.png)

   - ② **Live Bridge Active**: the app is ready, so AI edits will show live on the canvas.
   - ③ **The config** for your PC. The path already points to the MCP server that the app installed, so you never type it yourself.
   - ④ **Copy Config JSON**: click it, then paste the result into your AI app (next step). **Open MCP Folder** shows where the server files are.

3. Add it to your AI app:

| AI app | Where to put it |
|---|---|
| **Claude Desktop** | Settings → Developer → Edit Config (`%APPDATA%\Claude\claude_desktop_config.json` on Windows), paste the JSON, then restart Claude Desktop |
| **Claude Code** | Run `claude mcp add kaizer-studio -s user -- node "<path from the dialog>/index.mjs"` once (or put the JSON in `.mcp.json`) |
| **Google Antigravity** | Agent panel → **…** → **MCP Servers** → **Manage MCP Servers** → **View raw config** (the **Copy Config File Path** button shows where it is; global file `~/.gemini/config/mcp_config.json`, or `.agents/mcp_config.json` for one workspace). Add the `kaizer-studio` entry inside `mcpServers` and save. |
| **Gemini CLI** | Run `gemini mcp add -s user kaizer-studio node "<path from the dialog>/index.mjs"` once (or add the entry to `mcpServers` in `~/.gemini/settings.json`), then type `/mcp` to check |
| **Cursor and other MCP apps** | Their MCP settings, with the same JSON (Cursor: `~/.cursor/mcp.json`) |

```json
{
  "mcpServers": {
    "kaizer-studio": {
      "command": "node",
      "args": ["<path from the Connect AI dialog>/index.mjs"]
    }
  }
}
```

4. **Check it:** type *"Use kaizer-studio and run studio_status."* With the app open, it answers `live: true` and names the open workspace.

### Starter templates (copy, fill in, send)

**1. First message of a session**
```text
Use the kaizer-studio MCP. KaizerHUD Studio is open.
Start with studio_status, then ask me what I want to make before you build anything.
```

**2. A new GUI menu** (leave a line empty and the AI asks you)
```text
Use kaizer-studio to build a GUI menu.
- What it is for: [shop / warps / kits / daily rewards / leaderboard / crate / settings / main hub]
- Style: [bedrock_ore / dark_fantasy / cyberpunk / anime_glass / cozy_pixel / esports_minimal / parchment_rpg]
- Main colour: [gold / green / #ff4499 …]
- Contents: [e.g. 8 items: diamond 500$, iron 50$ … / warps: spawn, pvp, shop]
- Players: [Java and Bedrock / mostly Bedrock]
Make a matching art kit, add hover pictures and a subtle opening animation,
review it until the design score is at least 88, then show me a screenshot.
```

**3. A set of linked pages**
```text
Use kaizer-studio to make a menu set for my server [name]:
a main hub that opens [shop], [warps] and [kits]. Every page needs Back and Close.
Same style on every page (one art kit). Show me the UI flow (get_ui_flow) when you are done.
```

**4. A HUD**
```text
Use kaizer-studio to design a HUD (switch to the HUD workspace).
Show: [HP bar, mana bar, level, money %vault_eco_balance%, coords].
Style: [style or "ask me"]. Keep the hotbar and the Bedrock mobile buttons clear,
then check it with the safe-zone overlay.
```

**5. An NPC dialogue**
```text
Use kaizer-studio Dialogue Studio. Start from the closest example (dlg_list_examples), then make it:
NPC [name], a [quest giver / shopkeeper] with [3] pages and choices that [accept / decline / open the shop].
Validate it at the end.
```

**6. Polish a page you already have**
```text
Use kaizer-studio to review the open GUI page: run gui_review_menu, look at a screenshot with the hitbox overlay,
fix every problem (contrast, spacing, overlaps, missing hover or Back), then show me the before / after score.
```

**7. VIP-only part**
```text
On the open menu, make [the gold button and its label] visible only when [%vault_rank% is VIP].
```

**8. Try it on the server / export**
```text
Validate the project, then push a Live Sync draft so testers can open it in game. Do not publish.
```

### Ready-made prompts

The server also ships prompts. In **Claude Code**, type `/` and pick:
`/mcp__kaizer-studio__build_menu`, `review_menu`, `redesign_polish`, `build_hud_theme`, `vip_section`.
In **Claude Desktop**, find them under the **+** button with the kaizer-studio server. In **Gemini CLI** they are slash commands too (type `/` and look for `build_menu`).
If you leave the style empty, the AI asks you first.

### The AI asks before it builds

Without a style or purpose, the AI calls `gui_design_brief` first. It asks about purpose, style, mood, main colour, layout density, size, Java / Bedrock, animation and notes.

- **A form:** if your AI app supports MCP forms (elicitation, protocol `2025-06-18`), you get a form to click through.
- **Chat:** otherwise the AI asks the same questions in one message, and you can answer in your own words ("cyber punk, pink, big").
- **No repeats:** things you already said are not asked again.
- **Skip:** say *"just build it"* to skip the questions.

> The design brief, the form and the `bedrock_ore` style come in the release after v1.2.0.

### Tips for great results

- **Say what is on the page:** real item names, prices and commands, not only "a shop".
- **Say who plays:** Bedrock phone players need bigger buttons and shorter labels, and the AI follows that.
- **Ask for a screenshot after each round,** and correct it like a designer: *"titles bigger, less gold, 3 columns"*.
- **Keep one art kit per project,** so every page matches.
- **Keep Studio open while it works:** you see it build live and can undo any step.

### Live vs offline

- **App open (live):** every edit appears instantly with highlight pulses and toasts. `Ctrl+Z` undoes it. `studio_capture_preview` lets the AI *see* the canvas.
- **App closed (offline):** the AI edits the project files directly (`projects/`, `gui_projects/`, `dlg_projects/`). They open normally next time.

### What the AI can do

| Area | Tools |
|---|---|
| **Ask first** | `gui_design_brief` — the short brief before designing (form or chat) |
| **HUD** | `hud_*` — projects, groups, elements, budget check, validation, export |
| **GUI** | `list/create/upsert_menu`, `gui_batch_elements`, `gui_group` (conditions, repeat lists), `link_menus`, `get_ui_flow`, `gui_review_menu` (design score), `gui_set_animation`, `gui_live` (Live Sync drafts), `validate_project`, `export_plugin_yaml` |
| **Dialogue** | `dlg_*` — projects, 6 examples, themes, pages, answers, links, validation, export |
| **Art** | `art_generate_ui_kit` (7 styles), `art_render_svg`, `art_draw_pixel_art`, `art_compose_layers`, bars, animations, hotbar widgets |
| **Studio-wide** | `studio_status`, `studio_switch_workspace`, `studio_capture_preview`, layout helpers, undo/redo, save |

### Safety

- The live bridge listens on `127.0.0.1` only (never the network), with a new random token each launch.
- Publishing to your real server (`gui_live` publish) always asks you first. Drafts only go to testers.

### Troubleshooting

| Problem | Fix |
|---|---|
| The AI app does not show kaizer-studio | Check that the path in the JSON is the one from the Connect AI dialog, then restart the AI app (Antigravity: refresh in Manage MCP Servers; Gemini CLI: `/mcp`). Run `node -v`: it must be 18 or newer. |
| `studio_status` says `live: false` | Open KaizerHUD Studio (any workspace). Offline mode still works on saved projects. |
| No form appears | Your AI app does not support MCP forms yet, so the AI asks in chat instead. |
| The AI builds without asking | Say *"ask me with gui_design_brief first"*. |

---

## ภาษาไทย

**บอก AI ว่าอยากได้อะไร แล้วดูมันสร้างให้ใน KaizerHUD Studio ได้เลย** โปรแกรมมี **MCP server** ในตัว (`kaizer-studio-mcp`) ให้ **Claude**, **Google Antigravity**, **Gemini CLI** และแอป AI อื่นที่รองรับ [Model Context Protocol](https://modelcontextprotocol.io) ใช้สร้างเมนู GUI, HUD และบทสนทนา NPC **ในแอปไปพร้อมกับคุณ** ทุกการแก้จะขึ้นบน canvas ทันที และกด `Ctrl+Z` ย้อนได้

### ทำไมต้องลอง

- **เริ่มได้จากประโยคเดียว:** แค่บอกว่า "เมนู warp สำหรับเซิร์ฟ survival" ก็พอ AI จะถามสั้น ๆ ไม่กี่ข้อ (สไตล์ สี ขนาด ฯลฯ) แล้วลงมือสร้าง
- **ได้งานศิลป์จริง ไม่ใช่กล่องเทา:** AI วาด kit ทั้งชุด (panel, การ์ด, ปุ่มปกติ + hover) ในสไตล์เดียวกัน เลือกได้ทั้ง UI ใหม่ของ Bedrock, dark fantasy, cyberpunk, anime glass, cozy pixel, esports minimal และ parchment RPG
- **ตรวจงานตัวเอง:** AI ให้คะแนนดีไซน์ (ความชัดของสี ระยะห่าง ปุ่มทับกัน ข้อความล้น) และดูภาพหน้าจอจริงแล้วแก้จนเรียบร้อย
- **แก้ต่อเองได้:** ผลลัพธ์เป็นโปรเจกต์ Studio ปกติ แก้ต่อด้วยมือได้ตามสบาย
- **ฟรี รันในเครื่อง ไม่ต้องสมัครบัญชี:** server ทำงานบนเครื่องคุณ และ live bridge ฟังเฉพาะ `127.0.0.1`

### ใช้งานจริงเป็นแบบนี้

1. คุณพิมพ์ว่า *"ทำเมนูร้านค้าให้หน่อย"*
2. AI ถามความต้องการ ถ้าแอป AI รองรับจะเป็น **ฟอร์มให้กดเลือก** ถ้าไม่รองรับจะถามในแชทไม่กี่ข้อ ถ้าพิมพ์ว่า *"สร้างเลย"* ก็ข้ามคำถามได้
3. AI วาด kit จัดหน้า ใส่รูป hover และการเคลื่อนไหว แล้วเชื่อมหน้าต่าง ๆ เข้าด้วยกัน
4. AI ตรวจคะแนนดีไซน์ (ให้ได้ 85–90 ขึ้นไป) แล้วดูภาพหน้าจอ
5. คุณลองในเกม (ส่ง draft ผ่าน Live Sync) หรือ export แล้วบอก AI ว่าอยากแก้ตรงไหน

### ติดตั้ง (2 นาที)

**ต้องมี:** KaizerHUD Studio, [Node.js 18+](https://nodejs.org) (ไม่ต้อง `npm install`) และแอป AI ที่รองรับ MCP

1. เปิด KaizerHUD Studio (workspace HUD, GUI หรือ DLG) แล้วคลิกปุ่ม **MCP** มุมขวาบนของแถบชื่อหน้าต่าง ①

   ![ปุ่ม MCP อยู่มุมขวาบนของแถบชื่อหน้าต่าง ข้างปุ่มย่อ/ปิดหน้าต่าง](https://raw.githubusercontent.com/wiki/tomzangsad/KaizerHUD-Studio/images/mcp/mcp-1-open-connect.png)

2. หน้าต่าง **Connect AI (MCP Live Bridge)** จะเปิดขึ้นมา:

   ![หน้าต่าง Connect AI: สถานะ live, config JSON และปุ่ม Copy Config JSON](https://raw.githubusercontent.com/wiki/tomzangsad/KaizerHUD-Studio/images/mcp/mcp-2-copy-config.png)

   - ② **Live Bridge Active**: แอปพร้อมใช้งาน สิ่งที่ AI แก้จะขึ้นบน canvas ทันที
   - ③ **Config ของเครื่องคุณ**: path ชี้ไปที่ MCP server ที่แอปติดตั้งไว้ให้แล้ว ไม่ต้องพิมพ์เอง
   - ④ **Copy Config JSON**: กดแล้วนำไปวางในแอป AI (ขั้นถัดไป) ส่วนปุ่ม **Open MCP Folder** ใช้เปิดดูโฟลเดอร์ไฟล์ server

3. วางในแอป AI:

| แอป AI | วางตรงไหน |
|---|---|
| **Claude Desktop** | Settings → Developer → Edit Config (บน Windows คือ `%APPDATA%\Claude\claude_desktop_config.json`) วาง JSON แล้วปิดเปิด Claude Desktop ใหม่ |
| **Claude Code** | รัน `claude mcp add kaizer-studio -s user -- node "<path จากหน้าต่าง Connect AI>/index.mjs"` ครั้งเดียว (หรือวาง JSON ใน `.mcp.json`) |
| **Google Antigravity** | แผง Agent → **…** → **MCP Servers** → **Manage MCP Servers** → **View raw config** (ปุ่ม **Copy Config File Path** บอกว่าไฟล์อยู่ไหน ไฟล์ส่วนกลางคือ `~/.gemini/config/mcp_config.json` หรือใช้ `.agents/mcp_config.json` เฉพาะ workspace) เพิ่ม `kaizer-studio` ไว้ใน `mcpServers` แล้วบันทึก |
| **Gemini CLI** | รัน `gemini mcp add -s user kaizer-studio node "<path จากหน้าต่าง Connect AI>/index.mjs"` ครั้งเดียว (หรือเพิ่มใน `mcpServers` ของ `~/.gemini/settings.json`) แล้วพิมพ์ `/mcp` เพื่อเช็ก |
| **Cursor และแอป MCP อื่น ๆ** | ในหน้าตั้งค่า MCP ของแอปนั้น ใช้ JSON เดียวกัน (Cursor: `~/.cursor/mcp.json`) |

```json
{
  "mcpServers": {
    "kaizer-studio": {
      "command": "node",
      "args": ["<path จากหน้าต่าง Connect AI>/index.mjs"]
    }
  }
}
```

4. **ทดสอบ:** พิมพ์ *"ใช้ kaizer-studio รัน studio_status ให้หน่อย"* ถ้าเปิดแอปอยู่ จะตอบว่า `live: true` พร้อมบอก workspace ที่เปิดอยู่

### Template เริ่มต้น (copy แล้วเติมช่องว่างแล้วส่ง)

**1. ข้อความแรกของการคุย**
```text
ใช้ kaizer-studio MCP นะ ตอนนี้เปิด KaizerHUD Studio อยู่
เริ่มจาก studio_status แล้วถามฉันก่อนว่าอยากทำอะไร ยังไม่ต้องสร้างอะไร
```

**2. เมนู GUI ใหม่** (บรรทัดไหนเว้นว่างไว้ AI จะถามเอง)
```text
ใช้ kaizer-studio สร้างเมนู GUI
- ใช้ทำอะไร: [ร้านค้า / warp / kits / รางวัลรายวัน / อันดับ / กล่องสุ่ม / ตั้งค่า / หน้าหลัก]
- สไตล์: [bedrock_ore / dark_fantasy / cyberpunk / anime_glass / cozy_pixel / esports_minimal / parchment_rpg]
- สีหลัก: [ทอง / เขียว / #ff4499 …]
- ของในหน้า: [เช่น 8 ชิ้น: เพชร 500$, เหล็ก 50$ … / warp: spawn, pvp, shop]
- ผู้เล่น: [Java และ Bedrock / ส่วนใหญ่ Bedrock]
ทำ art kit ให้เข้าชุด ใส่รูป hover กับอนิเมชันตอนเปิดเบา ๆ
ตรวจจนคะแนนดีไซน์ได้อย่างน้อย 88 แล้วส่งภาพหน้าจอให้ดู
```

**3. เมนูหลายหน้าที่เชื่อมกัน**
```text
ใช้ kaizer-studio ทำชุดเมนูให้เซิร์ฟ [ชื่อ]
มีหน้าหลักที่เปิดไป [ร้านค้า], [warp] และ [kits] ทุกหน้าต้องมีปุ่มย้อนกลับและปิด
ทุกหน้าใช้สไตล์เดียวกัน (art kit ชุดเดียว) เสร็จแล้วแสดง UI flow (get_ui_flow) ให้ดู
```

**4. HUD**
```text
ใช้ kaizer-studio ออกแบบ HUD (สลับไป workspace HUD)
แสดง: [หลอดเลือด, หลอดมานา, เลเวล, เงิน %vault_eco_balance%, พิกัด]
สไตล์: [ชื่อสไตล์ หรือ "ถามฉันก่อน"] อย่าบัง hotbar และปุ่มมือถือของ Bedrock
เสร็จแล้วเช็กด้วย overlay safe-zone
```

**5. บทสนทนา NPC**
```text
ใช้ Dialogue Studio ของ kaizer-studio เริ่มจากตัวอย่างที่ใกล้ที่สุด (dlg_list_examples) แล้วทำเป็น
NPC ชื่อ [ชื่อ] เป็น [คนให้เควส / พ่อค้า] มี [3] หน้า และมีตัวเลือก [รับเควส / ปฏิเสธ / เปิดร้าน]
ตอนท้ายสั่ง validate ด้วย
```

**6. ขัดเกลาหน้าที่มีอยู่แล้ว**
```text
ใช้ kaizer-studio ตรวจหน้า GUI ที่เปิดอยู่: รัน gui_review_menu แล้วดูภาพหน้าจอแบบ overlay hitbox
แก้ทุกปัญหา (สีไม่ชัด ระยะห่าง ปุ่มทับกัน ไม่มี hover หรือปุ่มย้อนกลับ) แล้วบอกคะแนนก่อนและหลังแก้
```

**7. ส่วนที่เห็นเฉพาะ VIP**
```text
ในเมนูที่เปิดอยู่ ทำให้ [ปุ่มสีทองกับข้อความของมัน] เห็นเฉพาะเมื่อ [%vault_rank% เป็น VIP]
```

**8. ลองบนเซิร์ฟ / export**
```text
validate โปรเจกต์ แล้วส่ง draft ผ่าน Live Sync ให้ tester เปิดในเกมได้ ห้าม publish
```

### Prompt สำเร็จรูป

server มี prompt ให้เลือกใช้ด้วย ใน **Claude Code** พิมพ์ `/` แล้วเลือก
`/mcp__kaizer-studio__build_menu`, `review_menu`, `redesign_polish`, `build_hud_theme`, `vip_section`
ใน **Claude Desktop** ดูได้ที่ปุ่ม **+** ใต้ server kaizer-studio ส่วนใน **Gemini CLI** ก็เป็นคำสั่ง slash เหมือนกัน (พิมพ์ `/` แล้วหา `build_menu`)
ถ้าไม่ใส่สไตล์ AI จะถามคุณก่อน

### AI ถามก่อนสร้าง

ถ้ายังไม่ได้บอกว่าจะทำหน้าอะไรหรือเอาสไตล์ไหน AI จะเรียก `gui_design_brief` ก่อน แล้วถามเรื่อง: ใช้ทำอะไร สไตล์ อารมณ์ สีหลัก ความแน่นของ layout ขนาด Java หรือ Bedrock อนิเมชัน และหมายเหตุ

- **ฟอร์ม:** ถ้าแอป AI รองรับฟอร์มของ MCP (elicitation โปรโตคอล `2025-06-18`) จะมีฟอร์มให้กดเลือก
- **แชท:** ถ้าไม่รองรับ AI จะถามคำถามเดียวกันในข้อความเดียว ตอบด้วยคำของคุณเองได้เลย ("cyber punk ชมพู ใหญ่ ๆ")
- **ไม่ถามซ้ำ:** สิ่งที่บอกไว้แล้วจะไม่ถามอีก
- **ข้ามได้:** พิมพ์ *"สร้างเลย"* เพื่อข้ามคำถาม

> ขั้นตอนถามก่อนสร้าง ฟอร์ม และสไตล์ `bedrock_ore` มาในเวอร์ชันถัดจาก v1.2.0

### เคล็ดลับให้ได้ผลดี

- **บอกของที่จะอยู่ในหน้า:** ชื่อไอเทม ราคา และคำสั่งจริง ไม่ใช่แค่ "ร้านค้า"
- **บอกว่าใครเล่น:** ผู้เล่น Bedrock บนมือถือต้องการปุ่มใหญ่และข้อความสั้น AI จะทำตาม
- **ขอดูภาพหน้าจอทุกรอบ** แล้วสั่งแก้แบบนักออกแบบ เช่น *"หัวข้อใหญ่ขึ้น ทองน้อยลง ทำเป็น 3 คอลัมน์"*
- **ใช้ art kit ชุดเดียวต่อหนึ่งโปรเจกต์** ทุกหน้าจะได้เข้ากัน
- **เปิด Studio ไว้ระหว่างที่ AI ทำงาน** จะได้เห็นมันสร้างสด ๆ และย้อนได้ทุกขั้น

### โหมด live กับ offline

- **เปิดแอปอยู่ (live):** ทุกการแก้ขึ้นในหน้าต่างทันที พร้อมไฮไลต์และ toast กด `Ctrl+Z` ย้อนได้ และ `studio_capture_preview` ทำให้ AI *เห็น* canvas
- **ปิดแอป (offline):** AI แก้ไฟล์โปรเจกต์โดยตรง (`projects/`, `gui_projects/`, `dlg_projects/`) เปิดแอปครั้งหน้าใช้ต่อได้ปกติ

### AI ทำอะไรได้บ้าง

| ส่วน | เครื่องมือ |
|---|---|
| **ถามก่อน** | `gui_design_brief` — ถามความต้องการสั้น ๆ ก่อนออกแบบ (ฟอร์มหรือแชท) |
| **HUD** | `hud_*` — โปรเจกต์ กลุ่ม elements เช็ก budget validate export |
| **GUI** | สร้าง/แก้เมนู, `gui_batch_elements`, `gui_group` (เงื่อนไข, ทำรายการซ้ำ), `link_menus`, `get_ui_flow`, `gui_review_menu` (คะแนนดีไซน์), `gui_set_animation`, `gui_live` (draft Live Sync), `validate_project`, `export_plugin_yaml` |
| **Dialogue** | `dlg_*` — โปรเจกต์ ตัวอย่าง 6 แบบ ธีม หน้า ตัวเลือก link validate export |
| **Art** | `art_generate_ui_kit` (7 สไตล์), `art_render_svg`, `art_draw_pixel_art`, `art_compose_layers`, หลอด, อนิเมชัน, widgets hotbar |
| **ทั้งแอป** | `studio_status`, สลับ workspace, ถ่ายภาพ preview, จัด layout, undo/redo, save |

### ความปลอดภัย

- bridge ฟังเฉพาะ `127.0.0.1` (ไม่เปิดออกเน็ตเวิร์ก) และใช้ token สุ่มใหม่ทุกครั้งที่เปิดแอป
- การ publish ขึ้นเซิร์ฟเวอร์จริง (`gui_live` publish) จะถามคุณก่อนเสมอ ส่วน draft จะไปถึงแค่ tester

### แก้ปัญหา

| อาการ | วิธีแก้ |
|---|---|
| แอป AI ไม่เห็น kaizer-studio | เช็กว่า path ใน JSON ตรงกับที่ได้จากหน้าต่าง Connect AI แล้วปิดเปิดแอป AI ใหม่ (Antigravity: กด refresh ใน Manage MCP Servers, Gemini CLI: พิมพ์ `/mcp`) จากนั้นรัน `node -v` ต้องได้ 18 ขึ้นไป |
| `studio_status` ตอบ `live: false` | เปิด KaizerHUD Studio (workspace ไหนก็ได้) ถ้าไม่เปิดแอป โหมด offline ก็ยังแก้โปรเจกต์ที่บันทึกไว้ได้ |
| ไม่มีฟอร์มขึ้น | แอป AI ยังไม่รองรับฟอร์มของ MCP จึงเปลี่ยนเป็นถามในแชทแทน |
| AI สร้างเลยโดยไม่ถาม | พิมพ์ว่า *"ถามฉันด้วย gui_design_brief ก่อน"* |
