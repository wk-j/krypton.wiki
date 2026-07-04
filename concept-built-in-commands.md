<!-- okf
type: concepts
title: คำสั่ง # ในตัวของ harness
description: คำสั่ง hash ที่ composer ของ ACP harness จัดการเอง — 22 รายการใน palette บวก dispatch-only และวิธีเปิดหน้าอ้างอิง #commands
resource: src/acp/hash-commands.ts
tags: [hash-commands, harness, composer, session, surface, agent, workflow]
timestamp: 2026-07-04T16:50:00+07:00
-->

# คำสั่ง # ในตัวของ harness

## Summary

ใน composer ของ ACP harness พิมพ์ **`#`** ตามด้วยชื่อคำสั่งเพื่อเรียก **built-in hash commands** — ต่างจาก slash commands (`/…`) ที่มาจาก agent adapter และ mention (`@lane`) ที่กระจาย prompt ไปหลาย lane

คำสั่ง `#` ทั้งหมดถูก dispatch โดย harness เองใน `AcpHarnessView.runHashCommand` รายการอยู่ที่ `HASH_COMMANDS` ใน `src/acp/hash-commands.ts` เป็น single source of truth สำหรับ palette autocomplete และหน้าอ้างอิง `/commands`

- **22 คำสั่ง** โผล่ใน palette (พิมพ์ `#` แล้วเลือกได้)
- **2 คำสั่ง dispatch-only** — `#docs` และ `#fix-issue` ไม่โผล่ใน palette แต่ทำงานถ้าพิมพ์เต็ม
- **นามแฝง** — `#console` ทำงานเหมือน `#orchestrator`

หลายคำสั่งฝั่ง agent ไม่ได้แค่เปิดหน้าหรือรีสตาร์ท แต่ **ฉีด system prompt** เข้า lane (เช่น `#handoff`, `#review`, `#polly`) — ข้อความ prompt จริงดูได้ในหน้า `#commands`

## วิธีดูรายการและ prompt เต็ม

- พิมพ์ **`#commands`** ใน composer — เปิด `GET /commands` ใน OS browser (Binance-dark ตาม `DESIGN.binance.md`)
- หน้าดึง **`GET /commands.json`** — manifest ที่ frontend build จาก roster และ prompt builder ชุดเดียวกับที่ dispatch ใช้ จึงไม่ drift
- Palette แสดงแค่ชื่อ + คำอธิบายหนึ่งบรรทัด + grammar ของ args

หน้า `/commands` ต้องมี harness ลงทะเบียนกับ hook server แล้ว (ต่างจาก `/tools` ที่ descriptor มาจาก Rust compile-time)

## หมวด Session — จัดการ session, memory, คิว

ควบคุม lane ปัจจุบัน ไม่เปิด workflow หลาย lane

| คำสั่ง | Args | ทำอะไร |
|--------|------|--------|
| `#new` | — | เริ่ม session ใหม่ **เก็บ memory** ของ lane |
| `#new!` | — | เริ่ม session ใหม่ **ล้าง memory** |
| `#goal` | `[set <text> \| clear]` | ตั้งหรือล้าง focus goal ของ lane |
| `#cancel` | — | หยุด turn ปัจจุบัน หรือยกเลิกบทสนทนา peer ที่ค้าง |
| `#restart` | — | รีสตาร์ท backend process ของ lane |
| `#mem` | `[clear]` | คำสั่ง memory (เช่น ล้าง memory ของ lane) |
| `#mcp` | — | พิมพ์สถานะ MCP server ของ harness |
| `#queue` | `[clear \| edit N]` | จัดการ prompt ที่คิวไว้ |
| `#unqueue` | `[N]` | เอา prompt ล่าสุด (หรือลำดับที่ N) ออกจากคิว |

## หมวด Surface — เปิดหน้าอ่านอย่างเดียวใน browser

| คำสั่ง | Args | ทำอะไร |
|--------|------|--------|
| `#dashboard` | — | เปิด lane-monitor dashboard สด |
| `#gallery` | — | เปิด artifact gallery (pending + live) |
| `#commands` | — | เปิดหน้าอ้างอิงคำสั่ง `#` นี้ |
| `#tools` | — | เปิดหน้าอ้างอิง [MCP tools ในตัว](concept-built-in-mcp-tools) |
| `#docs` | — | เปิด docs browser ของ repo *(dispatch-only — ไม่โผล่ palette)* |

## หมวด Agent — workflow, handoff, orchestration

คำสั่งเหล่านี้มักฉีด system prompt หรือประสานหลาย lane

| คำสั่ง | Args | ทำอะไร | หมายเหตุ |
|--------|------|--------|----------|
| `#handoff` | — | เขียนเอกสาร handoff ลง memory เพื่อ resume ภายหลัง | workflow · lane เดียว |
| `#resume` | — | อ่าน handoff แล้วทำงานต่อจากจุดที่ค้าง | workflow · lane เดียว |
| `#wiki` | `[<hint>]` | สรุปบทสนทนาเข้า code wiki ที่ `<cwd>/docs/wiki/` | workflow · ไม่ใช่ harness memory |
| `#recall` | `<question>` | ถามคำถามจาก code wiki ใน repo | agent prompt |
| `#directive` | `<what to create/change>` | ร่าง harness directive ที่ใช้ซ้ำได้ | agent prompt |
| `#review` | `[<lane>…] [-- <doc \| note>]` | review แบบหลาย reviewer ผ่าน `peer_send` | workflow · N lanes |
| `#orchestrator` | — | ตั้ง lane นี้เป็น orchestrator seat + เปิด console | นามแฝง: `#console` |
| `#polly` | `<task>` | orchestration สาม worker (Cursor + Claude + Codex) | workflow · ~3 lanes |
| `#debby` | `<question>` | brainstorming สองหัว (Claude + Codex) | workflow · ~3 lanes |
| `#fix-issue` | `<url \| owner/repo#123>` | ดึง GitHub issue แล้วส่งให้ lane ใหม่แก้ | workflow · +1 lane · *dispatch-only* |

### ลำดับ workflow โดยย่อ

- **Handoff:** เขียน memory → (ภายหลัง) อ่านกลับ → ทำงานต่อ
- **Wiki:** อ่านบทสนทนา → distill ความรู้คงทน → เขียนหน้า wiki
- **Review:** เลือก reviewer lanes → `peer_send` คำขอ review → รวม verdict → สรุป
- **Polly:** จัด worker pool → fan-out ผ่าน peer → cross-review → synthesis
- **Debby:** จัด heads (claude + codex) → ถามคำถาม → เปรียบเทียบ + debate → synthesis
- **Fix issue:** parse ref → `gh` ดึง title → spawn lane → dispatch แก้ issue

## ความต่างจาก slash และ mention

| | `#` built-in | `/` slash | `@` mention |
|--|-------------|-----------|-------------|
| แหล่ง | harness (`hash-commands.ts`) | agent adapter | harness |
| จุดประสงค์ | ควบคุม harness / workflow | คำสั่งของ agent | กระจาย prompt ไปหลาย lane |
| อ้างอิงในแอป | `/commands` | ไม่มีหน้ารวม | — |

## Key relationships

- ภาพรวม harness — [ACP harness](component-acp-harness)
- MCP tools ที่ lane เรียกระหว่าง workflow — [MCP tools ในตัว](concept-built-in-mcp-tools)
- Loopback surfaces รวม `/commands` — [Rust backend](component-rust-backend)

## Sources

- `src/acp/hash-commands.ts` — `HASH_COMMANDS`, `buildCommandManifest()`, `commandMeta()`
- `src/acp/acp-harness-view.ts` — `runHashCommand` dispatch
- `docs/185-hash-command-reference-page.md` — สเปกหน้า `/commands`
- `docs/139-default-memory-handoff.md`, `docs/144-code-wiki-commands.md`, `docs/180-orchestrator-console.md`
