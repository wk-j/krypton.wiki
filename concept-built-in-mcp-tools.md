<!-- okf
type: concepts
title: MCP tools ในตัวของ harness
description: 12 เครื่องมือ MCP ที่ Krypton ให้ทุก lane ผ่านเซิร์ฟเวอร์ krypton-harness-memory — หมวดหมู่ สัญญาใช้งาน และวิธีเปิดหน้าอ้างอิง
resource: src-tauri/src/hook_server.rs
tags: [mcp, harness-memory, handoff, peering, artifact, attention, review, tools]
timestamp: 2026-07-04T16:40:00+07:00
-->

# MCP tools ในตัวของ harness

## Summary

นอกจาก MCP server ที่ผู้ใช้ตั้งเองใน `.mcp.json` (bridge สำหรับ lane ที่ไม่ใช่ Claude ตาม spec 83) Krypton ยังมี **MCP server ในตัว** ชื่อ `krypton-harness-memory` ที่ผูกกับ lane แต่ละตัวผ่าน hook server บน localhost

เซิร์ฟเวอร์นี้เปิด endpoint ต่อ lane:

```text
http://127.0.0.1:<hookPort>/mcp/harness/<harnessId>/lane/<laneLabel>
```

ตอน `session/new` ของ ACP harness จะส่ง descriptor นี้เข้า `mcpServers` ให้ lane ที่ adapter รองรับ HTTP MCP ทุกตัวได้เห็นเครื่องมือชุดเดียวกัน **12 รายการ** — ไม่แยกตาม backend หรือ model

แหล่งความจริงของชื่อ tool, คำอธิบาย (agent-facing description) และ JSON Schema อยู่ใน Rust ที่ `bus_tool_descriptors()` ใน `hook_server.rs` หน้า `/tools` ใน browser ดึง payload เดียวกันมาแสดง จึงไม่ drift จากสิ่งที่ lane เรียกจริง

**สิ่งที่หน้านี้ไม่ครอบคลุม:** MCP tools จาก server ภายนอกที่ผู้ใช้ configure เอง (เช่น filesystem, browser, git) — แต่ละ lane อาจได้ชุดต่างกันตาม `.mcp.json` และความสามารถของ adapter

## วิธีดูรายการและสัญญาเต็ม

- พิมพ์ **`#commands`** ใน composer ของ harness — เปิดหน้า read-only `GET /commands` ใน OS browser (Binance-dark visual ตาม `DESIGN.binance.md`) — ดูรายละเอียดคำสั่ง `#` ทั้งหมดที่ [คำสั่ง # ในตัว](concept-built-in-commands)
- พิมพ์ **`#tools`** ใน composer ของ harness — เปิดหน้า read-only `GET /tools` ใน OS browser (Binance-dark visual ตาม `DESIGN.binance.md`)
- หรือเรียก **`GET /tools.json`** จาก hook server โดยตรง — ได้ JSON พร้อมฟิลด์ `category` สำหรับจัดกลุ่มบนหน้า (ฟิลด์นี้ไม่ปนเข้า MCP `tools/list` จริง)
- คำสั่ง **`#mcp`** แสดงแค่สถานะการเชื่อมต่อ MCP ไม่ใช่รายละเอียดสัญญา

หน้า `/tools` ไม่ต้องรอ harness ลงทะเบียน — descriptor มาจาก compile-time data จึงเต็มทันทีที่ hook server รัน

## หมวดหมู่และเครื่องมือ (12 รายการ)

### Memory — handoff ข้าม session

ใช้เฉพาะเมื่อผู้ใช้สั่ง `#handoff` / `#resume` ไม่ใช่ scratchpad ร่วมทุก turn (ดู spec 165)

| Tool | บทบาทสั้น ๆ |
|------|----------------|
| `handoff_set` | เขียนเอกสาร handoff เดียวของ lane นี้ (ทับทั้งฉบับ) — สรุปสั้นใน `summary` เนื้อหาเต็มใน `detail` |
| `handoff_get` | อ่าน handoff ของ lane อื่นได้ แต่เขียนได้แค่ของตัวเอง — ถือเป็นสแนปช็อตที่อาจเก่า ต้องตรวจกับ repo จริงก่อนลงมือ |
| `handoff_list` | รายชื่อ lane ในแท็บนี้ที่มี handoff พร้อม headline สรุป |

### Peering — ส่งข้อความระหว่าง lane

| Tool | บทบาทสั้น ๆ |
|------|----------------|
| `peer_send` | ส่งข้อความไป lane อื่น (รวมข้าม harness view / คนละ repo ได้) — ผู้รับประมวลผลตอน idle turn ถัดไป มี lifecycle `done` และตัวเลือก `auto_accept` สำหรับ sibling ใน harness เดียวกัน |
| `peer_list` | ดู lane ที่มีชีวิตอยู่ พร้อม `displayName`, `cwd`, `inboxDepth`, `activeDirective` ฯลฯ — ใช้ก่อน `peer_send` เสมอ |

นโยบายสำคัญ: เรียก peering **เฉพาะเมื่อผู้ใช้ขอ** consult/peer — ห้ามส่งเองโดยไม่ได้รับมอบหมาย หลัง `peer_send` ให้จบ turn รอคำตอบเป็นข้อความใหม่

### Artifacts — มุมมอง HTML ใน browser

| Tool | บทบาทสั้น ๆ |
|------|----------------|
| `artifact_new` | สร้างไฟล์ HTML scaffold (มี styling พร้อม) คืน `id` และ `path` |
| `artifact_register` | ลงทะเบียน artifact หลังแก้เนื้อหาใน `<main data-artifact-content>` — โผล่การ์ดใน transcript |
| `artifact_cancel` | ยกเลิก artifact ที่ยังไม่ register |

ใช้เมื่อผู้ใช้ขอมุมมอง visual/interactive เท่านั้น — ไม่แทน prose ปกติใน turn

### Attention — คิว judgement ของมนุษย์

| Tool | บทบาทสั้น ๆ |
|------|----------------|
| `attention_flag` | ยก **หนึ่ง** การตัดสินใจที่มนุษย์น่าจะอยากชี้แจง หลังเจอทางแยกจริง — non-blocking มี `chosen` แล้วทำงานต่อ |
| `attention_resolve` | ปิด item ที่ lane เคย flag เองเมื่อคำถามชัดแล้ว |

คิวจัดลำดับตาม `reversibility` (irreversible มาก่อน) — ไม่ pause agent ดูแนวคิดเบื้องหลังและวงจรใช้งานเต็มที่ [Attention flag และแนวคิด attention triage](concept-attention-triage)

### Review — บันทึกผล review และชี้ diff

| Tool | บทบาทสั้น ๆ |
|------|----------------|
| `review_outcome` | บันทึกสรุปรอบ `#review` ที่ convene จริง (blocker/warning counts) — เป็น observation ไม่ใช่คะแนน |
| `mark_review_priority` | บอก Diff Window ว่าช่วงไหนของ diff ควรอ่านก่อน (`high`) หรือพับได้ (`routine`) |

### Issues — สถานะงานแก้ GitHub issue

| Tool | บทบาทสั้น ๆ |
|------|----------------|
| `issue_progress` | อัปเดต phase บน issue ที่ lane กำลังแก้ (`investigating` … `done`) พร้อม `issue_key` แบบ `owner/repo#123` |

## ความต่างจาก MCP ภายนอก

| | Built-in (`krypton-harness-memory`) | User-configured (`.mcp.json`) |
|--|-----------------------------------|--------------------------------|
| จำนวน tool | 12 ตัวคงที่ทุก lane | ขึ้นกับ server ที่ตั้ง |
| แหล่ง descriptor | Rust compile-time | แต่ละ external server |
| ขอบเขต | ประสาน harness, handoff, artifact, triage | ทั่วไป (filesystem, shell, …) |
| หน้าอ้างอิงในแอป | `/tools` | ไม่มีหน้ารวมใน Krypton |

## Key relationships

- ภาพรวม harness และ peering — [ACP harness](component-acp-harness)
- hook server ที่ host MCP และ `/tools` — [Rust backend](component-rust-backend)
- เอกสาร implementation spec — `docs/186-mcp-tool-reference-page.md`, `docs/73-acp-harness-mcp-memory.md`, `docs/165-memory-handoff-only.md`

## Sources

- `src-tauri/src/hook_server.rs` — `bus_tool_descriptors()`, `tool_category()`, routes `/tools` และ `/tools.json`
- `src/acp/hash-commands.ts` — คำสั่ง `#tools`
- `docs/186-mcp-tool-reference-page.md` — สเปกหน้าอ้างอิง built-in tools
- `docs/83-acp-shared-mcp-config.md` — bridge MCP สำหรับ non-Claude lanes
