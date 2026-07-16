<!-- okf
type: workflows
title: "Workflow #salty — orchestration แบบแบ่งชั้น model"
description: คำสั่ง #salty ให้ lane เดียววางแผนแล้วกระจายงานไปยัง executor ที่ผูก model ตามความถนัด (Sonnet/Opus/Codex/Fable) พร้อมด่าน pushback ก่อนลงมือเขียนโค้ด
resource: docs/195-salty-tiered-orchestration.md
tags: [salty, orchestration, harness, lanes, models, peer-send]
timestamp: 2026-07-16T18:30:00+07:00
-->

# Workflow `#salty` — orchestration แบบแบ่งชั้น model

## Summary

`#salty <task>` คือคำสั่ง orchestration ตัวที่สามของ ACP harness (พี่น้องของ `#polly` และ `#debby`) ดัดแปลงมาจาก [orchestrator workflow ของ SaltyAom](https://gist.github.com/SaltyAom/b6cb30b417573c80efda431dbff1dfb3) แนวคิดหลักคือ **แยกคนคิดออกจากคนทำ แล้วเลือกคนทำตามความถนัดของ model**: lane ที่สั่งจะกลายเป็น orchestrator ที่คิด/วางแผน/ตัดสินใจเท่านั้น (ไม่เขียนโค้ดเอง เว้นแต่ executor ล้มเหลวทั้งหมด) ส่วน harness จะเตรียม executor ให้อัตโนมัติ โดยงานทุกชิ้นต้องผ่าน **ด่าน pushback** — ส่งแผนให้ตัว reasoning ตรวจค้านก่อน — แล้วค่อยลงมือ

เหมือน `#polly`: harness ทำหน้าที่แค่เตรียม lane และฉีด prompt เดียว ตัว loop ทั้งหมดเป็นพฤติกรรมของ model แบบ best-effort ไม่ใช่กลไกที่ harness บังคับ (ตาม ADR-0012 — โปรเจกต์นี้ปฏิเสธ workflow runner ใน harness โดยเจตนา)

## ทีมงานในหนึ่งรอบ

| บทบาท | Backend @ model | สิทธิ์ bypass | ใช้ทำอะไร |
|--------|-----------------|---------------|-----------|
| orchestrator | lane ที่สั่ง (backend อะไรก็ได้) | — | คิด วางแผน ตัดสินใจ สังเคราะห์ผล ไม่เขียนโค้ด |
| mechanical | claude @ sonnet | มี | งานเล็ก งานซ้ำ ขอบเขตชัด ทำเร็ว |
| thinker | claude @ opus | ไม่มี (ตอบอย่างเดียว) | ตรวจค้านแผน (pushback), งาน reasoning หนัก, verify ผลงาน |
| codex-peer | codex (สืบทอด model จาก `lane_models.codex.active`) | มี | วิศวกรคู่คิดต่างมุมมอง — code review, debug, งาน security |
| fellow | claude @ fable | ไม่มี (ตอบอย่างเดียว) | เฉพาะโจทย์สถาปัตยกรรมที่ยากที่สุด — ต้องสั่ง `#salty +fellow` เอง |

ค่าเริ่มต้นคือ 4 lanes (orchestrator + mechanical + thinker + codex-peer) เพิ่ม fellow เมื่อขอเท่านั้นเพื่อคุมต้นทุน `#salty clear` ล้างบทบาททุก lane และคืน permission mode เดิมทั้งหมด

## ลำดับการทำงาน

1. **วางแผน** — แตกงานเป็นชิ้น เปิด plan/todo ให้มนุษย์ดูสดใน Plan panel ถ้าเจอความกำกวมที่เดินต่อไม่ได้ให้จบ turn ถามผู้ใช้ ถ้าเป็นทางแยกที่เดินต่อได้ให้เดินแล้วยกเข้า attention queue (ดู [Attention flag](concept-attention-triage))
2. **ด่าน pushback** — ส่งแผนให้ thinker ค้าน (งาน high-stakes หรือ security ให้ codex-peer ค้านด้วย) แล้วแก้แผนตามคำค้านก่อน dispatch — เอาความถูกต้องมาก่อนความเร็ว
3. **จ่ายงานตามชั้น** — งานปกติหนึ่งชิ้นส่งให้ executor **ตัวเดียว** (ไม่ fan-out) ผ่าน `peer_send` พร้อมสัญญางานหัวข้อตายตัว (`Title:` / `Purpose:` / `Scope:` / `Acceptance:` / `Files/areas:` / `Tests/Gates:` / `Report:`) ทำขนานได้เฉพาะเมื่อขอบเขตไฟล์ไม่ทับกัน เพราะทุก lane ใช้ worktree เดียวกัน
4. **ตรวจงาน** — อ่านรายงาน + รัน gate ที่ตรวจซ้ำได้ (ห้ามเดาความสำเร็จจาก git status) แล้วให้ executor **คนละตัว** cross-review diff ของกันและกัน ปัญหาระดับ blocker ส่งกลับ thread เดิมพร้อมสัญญาแก้ที่ชัดเจน
5. **สังเคราะห์** — สรุปว่าทำอะไรเพราะอะไร อ้างอิงเป็น `file:line` งานทั้งหมดกองอยู่ใน worktree เดียวเป็น unstaged change-set ชุดเดียวให้มนุษย์รีวิว — ไม่มีการ commit/merge อัตโนมัติ

## กลไกใหม่ที่ฟีเจอร์นี้เพิ่ม: model ต่อ lane

ก่อนหน้านี้ model ผูกกับ backend (`lane_models.<backend>.active`) — Claude สอง lane เป็น Sonnet กับ Opus พร้อมกันไม่ได้ `#salty` แก้ด้วยการตั้ง model ตอน spawn เป็นราย lane ผ่านเส้นทาง `session/set_model` เดียวกับ model picker เดิม โดยมีกติกา **ไม่เดา**: alias (`sonnet`/`opus`/`fable`) ต้อง match กับรายการที่ agent ประกาศแบบตรงตัวหรือ substring ที่ชี้ได้ตัวเดียวเท่านั้น ถ้า resolve ไม่ได้ lane นั้นจะใช้ model เดิมต่อ (degrade) แล้วรายงานสถานะจริงทั้งให้มนุษย์ (chip สีเหลือง) และให้ orchestrator รู้ใน prompt เพื่อเลี่ยงชั้นที่เสีย

กติกาความปลอดภัยที่ตามมา: รอบใหม่จะ **ใช้ lane เดิมซ้ำเฉพาะตัวที่ idle และถูกประทับบทบาทเดิมไว้แล้ว** (ไม่จับ lane ของผู้ใช้มาเปลี่ยน model กลางคัน), บทบาท Salty/Polly/Debby มีได้ทีละอย่างต่อ lane, และถ้าขาด thinker หรือไม่มี implementer เลยทั้งรอบจะยกเลิกทันทีแทนที่จะรันแบบขาดกระดูกสันหลัง

## สิ่งที่ต่างจาก workflow ต้นทาง

- **ไม่มีขั้น merge worktree** — gist ต้นทางให้แต่ละ executor ทำงานใน git worktree แยกแล้ว merge ตอนจบ แต่ lane ของ Krypton ใช้ worktree ร่วมกันโดยการตัดสินใจเดิมของโปรเจกต์ ผลลัพธ์เดียวกัน (unstaged ชุดเดียว) จึงได้มาโดยอัตโนมัติ
- **"ห้ามเดา intent" ถูกแปลงเป็นสองทาง** — คำถามที่บล็อกงานจริงถามผู้ใช้ทันที ส่วนทางแยกที่เดินต่อได้ใช้ attention flag แบบ non-blocking
- **ระดับ effort ของ Codex ไม่ใช่ state ของ harness** — เป็นคำแนะนำใน role prompt เท่านั้น ตรวจบังคับไม่ได้

## Key relationships

- ภาพรวมระบบ lane และการประสานงาน — [ACP harness](component-acp-harness)
- คำสั่ง `#` ทั้งหมดรวม `#polly`/`#debby` — [คำสั่ง # ในตัวของ harness](concept-built-in-commands)
- ทางแยกที่ orchestrator ยกให้มนุษย์ตัดสิน — [Attention flag และแนวคิด attention triage](concept-attention-triage)
- เครื่องมือ `peer_send` ที่ workflow นี้ใช้ส่งงาน — [MCP tools ในตัวของ harness](concept-built-in-mcp-tools)

## Sources

- [`docs/195-salty-tiered-orchestration.md`](https://github.com/wk-j/krypton/blob/master/docs/195-salty-tiered-orchestration.md) — implementation spec (ผ่าน peer review จาก Codex-2 ก่อน approve)
- [`src/acp/salty.ts`](https://github.com/wk-j/krypton/blob/master/src/acp/salty.ts) — role prompts, ตัว resolve model, request prompt
- [`src/acp/acp-harness-view.ts`](https://github.com/wk-j/krypton/blob/master/src/acp/acp-harness-view.ts) — `ensureSaltyExecutors`, `applySaltyModel`, dispatch `#salty`
- [SaltyAom orchestrator gist](https://gist.github.com/SaltyAom/b6cb30b417573c80efda431dbff1dfb3) — workflow ต้นทาง
- `docs/adr/0012-verb-composition-is-inline-token-substitution.md` — เหตุผลที่ loop เป็น prompt-driven ไม่ใช่ engine
