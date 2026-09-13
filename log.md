<!-- okf
type: sources
title: บันทึกการปรับปรุง wiki
description: ประวัติการเปลี่ยนแปลง wiki เรียงตามเวลา พร้อมหลักฐานอ้างอิง
resource: https://github.com/wk-j/krypton/wiki
tags: [log, maintenance]
timestamp: 2026-09-13T02:15:00+07:00
-->

# บันทึกการปรับปรุง wiki

## 2026-09-13 — เพิ่มหน้า Remote ACP Harness ผ่าน SSH

- **การกระทำ:** สร้างหน้า [Remote ACP Harness ผ่าน SSH](workflow-remote-acp-harness) อธิบายวิธีเปิดจาก SSH session และ profile, กลไกติดตั้ง `krypton-remote` อัตโนมัติ, การแบ่งงานระหว่าง local/remote, security boundary, reconnect, platform ที่รองรับ และวิธีแก้ปัญหา พร้อมเพิ่มลิงก์ใน `index.md` และ `component-acp-harness.md`
- **หลักฐาน:** [spec 247](https://github.com/wk-j/krypton/blob/master/docs/247-remote-acp-harness.md), [`remote_harness.rs`](https://github.com/wk-j/krypton/blob/master/src-tauri/src/remote_harness.rs), [`krypton-remote`](https://github.com/wk-j/krypton/tree/master/src-tauri/remote-runtime), [release workflow](https://github.com/wk-j/krypton/blob/master/.github/workflows/remote-runtime-release.yml), commit [`5024502`](https://github.com/wk-j/krypton/commit/502450215b6856325c777dec1f48504c7267c735)

## 2026-07-16 — audit: refresh หน้าคำสั่ง # และแก้ตัวนับ MCP tools

- **การกระทำ:** ปิด conflict ที่บันทึกไว้ในรายการก่อนหน้า — rewrite ตารางทั้งสามหมวดของ [คำสั่ง # ในตัวของ harness](concept-built-in-commands) จาก 24 เป็น **33 คำสั่ง** ตาม `HASH_COMMANDS` ปัจจุบัน (แทน `#fix-issue` เดิมด้วยชุด GitHub-issue verbs เจ็ดตัวจาก specs 178/190–192, เพิ่ม `#ticket`, `#analyses`, `#salty` และกติกา no-ref resolve ไปที่ working ticket) พร้อมลำดับ workflow ย่อของ Salty/Dispatch/Handle และแก้ตัวนับในหน้า [MCP tools ในตัวของ harness](concept-built-in-mcp-tools) จาก 12 เป็น **13 รายการ** (ตารางมีครบ 13 อยู่แล้ว ผิดเฉพาะเลขสรุปสี่จุด) อัปเดตคำอธิบายทั้งสองรายการใน `index.md`
- **หลักฐาน:** `src/acp/hash-commands.ts` (`HASH_COMMANDS` 33 รายการ, `commandMeta()` หมวด session 10 / surface 6 / agent 17), `bus_tool_descriptors()` ใน `src-tauri/src/hook_server.rs` (13 tools), `docs/194-working-ticket-picker.md`, `docs/195-salty-tiered-orchestration.md`

## 2026-07-16 — เพิ่มหน้า workflow #salty (spec 195)

- **การกระทำ:** สร้างหน้า [Workflow #salty — orchestration แบบแบ่งชั้น model](workflow-salty-orchestration) อธิบายทีมงานสี่บทบาท (mechanical/thinker/codex-peer/+fellow), ลำดับ plan → pushback → จ่ายงานตามชั้น → ตรวจ + cross-review → สังเคราะห์, กลไก model ต่อ lane แบบไม่เดา, และข้อแตกต่างจาก gist ต้นทาง (ไม่มี merge worktree, attention flag แทนการถามทุกครั้ง) อัปเดต `index.md`
- **หลักฐาน:** `docs/195-salty-tiered-orchestration.md`, `src/acp/salty.ts`, `docs/PROGRESS.md` (landing 2026-07-16), gist ต้นทางของ SaltyAom
- **ความ stale ที่พบระหว่างทำ (ยังไม่แก้):** หน้า [คำสั่ง # ในตัวของ harness](concept-built-in-commands) นับ "24 คำสั่ง" และยังมี `#fix-issue` — โค้ดปัจจุบัน (`HASH_COMMANDS`) มี 33 คำสั่ง รวมชุด GitHub-issue verbs (specs 178/190–192), `#ticket` (spec 194), `#analyses` และ `#salty` ใหม่ — ควร refresh หน้านั้นทั้งตารางในรอบ maintenance ถัดไป

## 2026-07-09 — เพิ่มหน้า attention flag / attention triage

- **การกระทำ:** สร้างหน้า [Attention flag และแนวคิด attention triage](concept-attention-triage) อธิบายแนวคิด (attention มนุษย์เป็น serial bottleneck, self-report, router ไม่ใช่ gatekeeper, non-blocking), กลไก `attention_flag` / `attention_resolve` (หกฟิลด์, presence floor, demand queue เรียงตาม reversibility), overlay `Leader ;` + gauge, silent pile และความเสี่ยงที่ยอมรับ อัปเดต `index.md` และ cross-link จาก `component-acp-harness.md`, `concept-built-in-mcp-tools.md`
- **หลักฐาน:** `docs/128-attention-triage.md`, `docs/adr/0001-attention-triage-self-reported-router.md`, `docs/138-attention-gauge-weight-dynamic.md`, `src/acp/attention-triage.ts`, `src/acp/attention-overlay.ts`

## 2026-07-05 — เพิ่มหน้าการติดตามการใช้งาน LLM provider

- **การกระทำ:** สร้างหน้า [การติดตามการใช้งาน LLM provider](component-usage-tracking) อธิบายสองระบบ (โควตา/เครดิตระดับบัญชี vs. token ต่อ session), poller ต่อ provider, cache/429 backoff, ชิปเครดิตบนขอบหน้าต่าง และฟีเจอร์ Fable weekly meter (parse array `limits`) อัปเดต `index.md`
- **หลักฐาน:** `src-tauri/src/usage.rs` (`usage_fetch_*`, `scoped_windows_from`), `src/usage-store.ts`, `src/usage-view.ts`, `docs/187-claude-fable-weekly-usage.md`, `docs/151/152/153`, commit `069d61b`

## 2026-07-04 — แก้หน้าคำสั่ง #: docs และ fix-issue อยู่ใน palette แล้ว

- **การกระทำ:** อัปเดตหน้า [คำสั่ง # ในตัว](concept-built-in-commands) ให้ตรงโค้ด — `#docs` และ `#fix-issue` ย้ายเข้า palette (24 คำสั่ง) เหลือแค่ `#console` เป็นนามแฝงที่ไม่โผล่ใน palette
- **หลักฐาน:** `src/acp/hash-commands.ts` — ย้าย `docs` / `fix-issue` จาก `DISPATCH_ONLY_COMMANDS` เข้า `HASH_COMMANDS`

## 2026-07-04 — เพิ่มหน้าคำสั่ง # ในตัว

- **การกระทำ:** สร้างหน้า [คำสั่ง # ในตัวของ harness](concept-built-in-commands) อธิบาย 22 คำสั่ง palette, dispatch-only (`#docs`, `#fix-issue`), สามหมวด session/surface/agent และ workflow สั้น ๆ อัปเดต `index.md`, `component-acp-harness.md`, cross-link จากหน้า MCP tools
- **หลักฐาน:** `src/acp/hash-commands.ts`, `docs/185-hash-command-reference-page.md`

## 2026-07-04 — เพิ่มหน้า MCP tools ในตัวและอัปเดต cross-link

- **การกระทำ:** สร้างหน้า [MCP tools ในตัวของ harness](concept-built-in-mcp-tools) อธิบาย 12 built-in tools ของ `krypton-harness-memory` หกหมวด วิธีเปิด `#tools` และความต่างจาก MCP ภายนอก อัปเดต `index.md`, `component-acp-harness.md`, `component-rust-backend.md`
- **หลักฐาน:** `docs/186-mcp-tool-reference-page.md`, `bus_tool_descriptors()` ใน `src-tauri/src/hook_server.rs`, `docs/165-memory-handoff-only.md`

## 2026-07-03 — แก้ลิงก์ภายในให้ชี้หน้า render แทนไฟล์ดิบ

- **การกระทำ:** ตัดนามสกุล `.md` ออกจากลิงก์ภายในทุกหน้า (`[x](overview.md)` → `[x](overview)`) เพราะ GitHub Wiki เสิร์ฟหน้า render ด้วยชื่อหน้าแบบไม่มีนามสกุล — ลิงก์ที่มี `.md` จะพาไปไฟล์ markdown ดิบแทน
- **หน้าที่แก้:** ทุกหน้า (พบจากรายงานของผู้ใช้ว่าลิงก์ใน `_Sidebar` เปิดไฟล์ดิบ)
- **หลักฐาน:** พฤติกรรมจริงของ GitHub Wiki บน `https://github.com/wk-j/krypton/wiki`

## 2026-07-03 — สร้าง wiki ชุดแรก

- **การกระทำ:** สร้างโครง wiki เริ่มต้นตามหมวดความรู้หกหมวด (overview / components / workflows / concepts / decisions / sources) และแทนที่ `Home.md` placeholder ที่ GitHub สร้างให้
- **หน้าที่สร้าง:** `Home.md`, `index.md`, `overview.md`, `component-acp-harness.md`, `component-compositor-and-input.md`, `component-rust-backend.md`, `workflow-development.md`, `concept-config-and-themes.md`, `decision-architecture-constraints.md`, `sources.md`, `_Sidebar.md`, `log.md`
- **หลักฐาน:** `README.md`, `CLAUDE.md`, `docs/PROGRESS.md` (last updated 2026-06-24), `docs/04-architecture.md`, `docs/06-configuration.md`, `docs/adr/0003`, `docs/adr/0011`
