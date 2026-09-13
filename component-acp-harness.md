<!-- okf
type: components
title: ACP harness — สั่งงาน AI agent หลายตัวจากที่เดียว
description: ระบบ lane สำหรับรัน external AI coding agent หลายตัวผ่าน Agent Client Protocol พร้อมกลไกประสานงานและควบคุมโดยมนุษย์
resource: src/acp/
tags: [acp, harness, lane, mcp, peer-send, orchestrator, kryptonctl]
timestamp: 2026-09-13T02:15:00+07:00
-->

# ACP harness

## Summary

ACP harness คือฟีเจอร์หลักของ Krypton: พื้นที่เดียวที่ขับ external AI coding agent หลายตัวผ่าน **Agent Client Protocol (ACP)** ให้รันเทียบกันและประสานงานกันแบบขนานได้โดยไม่ต้องออกจาก terminal

agent แต่ละตัวรันใน **lane** ของตัวเอง แยก session, transcript และสถานะจากกัน รองรับ Claude Code, Gemini CLI, Codex, Factory Droid, Cursor Agent, JetBrains Junie และ Oh My Pi (OMP) เลือก model ต่อ lane ได้จาก picker ในตัว ส่วน lane ที่ไม่ใช่ Claude จะได้ MCP tools ผ่าน `.mcp.json` ที่ระบบ generate ให้ (bridge ตาม spec 83)

## การประสานงานระหว่าง lane

- **Peering** — lane ส่งข้อความหากันผ่าน MCP tools `peer_send` / `peer_list` โดยข้อความเข้าคิวใน inbox ของ lane ปลายทาง แล้วถูกอ่านตอน lane นั้นว่างงาน (idle turn) ถัดไป การ peering ข้าม harness view ได้
- **Mention fan-out** — พิมพ์ `@mention` หลาย lane เพื่อกระจาย prompt เดียวกันพร้อมกัน
- **Soft awaiting-peer** — lane รอคำตอบจาก peer ได้โดยไม่ block composer
- **Handoff memory** — เก็บจุด resume ข้าม session ผ่าน `#handoff` / `#resume` (เรียก MCP tools `handoff_*` — ดู [คำสั่ง # ในตัว](concept-built-in-commands) และ [MCP tools ในตัว](concept-built-in-mcp-tools))
- **`#review`** — งาน review วิ่งบน `peer_send` ธรรมดา ไม่มี lane mode พิเศษ (ดู ADR/spec 145)

## การควบคุมโดยมนุษย์

- **Attention triage** — agent ยกเฉพาะการตัดสินใจที่ยากจริง กลับตัวลำบาก หรือกำกวม ขึ้นคิว review ของมนุษย์แบบ non-blocking (แนวคิดและกลไกเต็มที่ [Attention flag และแนวคิด attention triage](concept-attention-triage))
- **Directive management** — เขียน directive กลาง preview ผล แล้ว apply ให้ lane ได้จาก dialog เดียว
- **Orchestrator console** — lane พิเศษ (≤1 ต่อ harness) เปิด console เต็มจอด้วย `#orchestrator` ไว้ dispatch งาน ตอบ permission ของ lane อื่นโดยไม่ต้องสลับหน้า และ interrupt/kill/restart lane — หลักการคือ *AI เป็นเจ้าของการประสานงาน มนุษย์เป็นเจ้าของ judgement และปุ่ม kill*
- **`kryptonctl`** — CLI ควบคุม Krypton ที่กำลังรันผ่าน authenticated loopback HTTP ใช้ดู harness/lane ส่ง prompt รอจน lane เสร็จ และอ่าน transcript ได้ แต่เป็น controller เท่านั้น ปลอมตัวเป็น lane หรือส่ง peer message ไม่ได้

## Loopback surfaces (อ่านอย่างเดียว)

backend (`src-tauri/src/hook_server.rs`) เสิร์ฟหน้า read-only ให้เปิดใน OS browser: lane-monitor dashboard, artifact gallery, docs browser (`#docs`), หน้าอ้างอิงคำสั่ง `#` (`#commands`) และ MCP tools (`#tools`) ทั้งหมดใช้ visual identity เดียวกัน (สเปกใน `DESIGN.binance.md`)

## Key relationships

- โค้ด frontend อยู่ที่ `src/acp/` เสิร์ฟโดย hook server ฝั่ง [Rust backend](component-rust-backend)
- ถ้า project และ agent อยู่บนเครื่องอื่น ใช้ [Remote ACP Harness ผ่าน SSH](workflow-remote-acp-harness)
- สเปกรายฟีเจอร์อยู่ใต้ `docs/` และการตัดสินใจอยู่ใน `docs/adr/` — ดู [แหล่งข้อมูล](sources)

## Sources

- `README.md` — ภาพรวม harness, รายชื่อ agent, `kryptonctl`
- `docs/72-acp-harness-view.md`, `docs/106-inter-lane-messaging.md`, `docs/180-orchestrator-console.md` และสเปกชุด `docs/1xx-*`
- `docs/adr/0005-harness-controller-uses-authenticated-loopback-http.md`, `docs/adr/0011-orchestrator-privileged-lane-and-acting-console.md`
