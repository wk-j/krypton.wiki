<!-- okf
type: concepts
title: Attention flag และแนวคิด attention triage
description: กลไก attention_flag ที่ให้ agent ยกการตัดสินใจสำคัญขึ้นคิว review ของมนุษย์แบบ non-blocking — แนวคิดเบื้องหลัง trust model และความเสี่ยงที่ยอมรับ
resource: docs/128-attention-triage.md
tags: [attention, triage, judgement, mcp, harness-memory, reversibility]
timestamp: 2026-07-09T00:00:00+07:00
-->

# Attention flag และแนวคิด attention triage

## Summary

เมื่อรัน agent lane หลายตัวพร้อมกัน คอขวดที่แท้จริงไม่ใช่เครื่องหรือ token แต่คือ **ความสนใจของมนุษย์** ซึ่งเป็น serial bottleneck ตัวเดียวของทั้ง fleet (กรอบคิดจาก *The Orchestration Tax*, Addy Osmani 2026) dashboard ทั่วไปแก้ปัญหานี้ผิดทาง — มันโชว์ *activity* (lane ไหนยุ่ง ใช้ token เท่าไร) ซึ่งทำให้ "รู้สึกยุ่ง" แต่ไม่บอกเลยว่าอะไร **ต้องการ judgement ของมนุษย์** จริง ๆ

Attention triage กลับหลักคิด: ให้ **agent เป็นคนรายงานเอง** ว่า turn ไหนมีการตัดสินใจที่มนุษย์น่าจะอยากชี้ขาด ผ่าน MCP tool `attention_flag` แล้วรายการเหล่านั้นไปเข้าคิวกลาง (demand queue) ให้มนุษย์เปิดดูเป็นชุดเมื่อพร้อม — ไม่มีอะไร block งานของ agent และไม่มีอะไรเด้งแทรกมนุษย์

หลักการสามข้อที่ยึดไว้ (บันทึกใน ADR-0001):

1. **Self-report ล้วน** — agent ตัดสินเองว่าอะไรควร flag ไม่มี observer LLM คอยจับตา และไม่มีกฎ deterministic (เช่นบังคับ flag เมื่อ diff ใหญ่)
2. **Non-blocking เสมอ** — agent เลือกทางที่คิดว่าดีที่สุด (`chosen`) แล้ว **ทำงานต่อทันที** การ flag เกิดท้าย turn ไม่มีโหมด "หยุดรอมนุษย์ตอบ"
3. **Router ไม่ใช่ gatekeeper** — turn ที่ไม่ถูก flag ไม่ได้แปลว่า "อนุมัติอัตโนมัติ" มันแค่ตกลง silent pile ที่ยังตรวจย้อนหลังได้ ระบบนี้จัดลำดับว่ามนุษย์ควรดูอะไรก่อน ไม่ได้ตัดสินแทนมนุษย์

## อะไรนับว่าควร flag

เกณฑ์คือ "ทางแยกจริง" (genuine fork) ซึ่งมีสามรูปแบบ:

- เลือกจากแนวทางที่เป็นไปได้ **ตั้งแต่สองทางขึ้นไป** ที่ผู้ใช้อาจตัดสินใจต่างออกไป
- **เดา** เพื่อคลี่ความกำกวมในเจตนาของผู้ใช้ ในเรื่องที่เปลี่ยนผลลัพธ์ สถาปัตยกรรม หรือ workflow ที่ผู้ใช้เห็น
- ทำสิ่งที่ **แพงหรือย้อนกลับยาก**

การ calibrate เป็นสองด้านเท่ากัน: ปล่อยทางแยกจริงผ่านไปเงียบ ๆ เสียหายพอ ๆ กับ flag เรื่องจุกจิก — งาน routine ที่เครื่องตรวจได้เอง (~80%) ให้ข้าม, flag ได้มากสุดหนึ่งรายการต่อ turn, และห้าม flag เพื่อ "กันตัวเอง" เกณฑ์นี้ผ่านการปรับจูนจริงมาแล้ว: เวอร์ชันแรกเขียน prompt แบบเน้นข้อห้ามจนโมเดลแทบไม่กล้าเรียกเลย (spec 134 แก้โดยนำด้วยตัวอย่างทางแยกที่เป็นบวก และทำ error framing ให้สมมาตร)

## กลไกการทำงาน

### ฝั่ง agent — `attention_flag`

Tool นี้เปิดให้ **ทุก lane** ที่ได้ MCP server `krypton-harness-memory` โดยอัตโนมัติ (default-on ตั้งแต่ spec 130 — ดูรายการ tool ทั้งหมดที่ [MCP tools ในตัว](concept-built-in-mcp-tools)) payload มีหกฟิลด์:

| ฟิลด์ | ความหมาย |
|-------|-----------|
| `question` | ทางแยกที่ต้องการ judgement — ต้องบอก "เดิมพันจริง" เป็นภาษาคน ไม่ใช่แค่ชื่อ API |
| `chosen` | ทางที่ agent เลือกไปแล้ว (เพราะ non-blocking มันเดินหน้าต่อด้วยทางนี้) |
| `rationale` | เหตุผล — ต้องอธิบาย *ผลที่ตามมา* ไม่ใช่แค่กลไกทางเทคนิค |
| `traded_off` | ทางเลือกที่ตัดทิ้งพร้อมเหตุผล — **บังคับ ห้ามว่าง** |
| `uncertainty` | สิ่งที่ agent ไม่แน่ใจ / อะไรจะทำให้เปลี่ยนใจ — **บังคับ ห้ามว่าง** |
| `reversibility` | `reversible` / `costly` / `irreversible` |

ข้อบังคับ `traded_off` / `uncertainty` เป็นแค่ **presence floor** — บังคับให้ฟิลด์มีอยู่เพื่อกัน "การ์ดสวยหรู" (rosy card) ที่เล่าแต่ด้านดี แต่ระบบตรวจ *คุณภาพ* ของเนื้อหาไม่ได้ ด่านจริงคือมนุษย์ที่อ่านสองฟิลด์นี้ตอน review (UI จึง render เต็มเสมอ ไม่มีการพับ) ฟิลด์ free-text ทั้งหมดถูกกำกับให้เขียน **เป็นภาษาไทย สำหรับคนที่ไม่ได้อ่านโค้ด**

Tool คืน `item_id` ให้ lane เก็บไว้ — ถ้าภายหลังคำถามคลี่คลายเอง lane เรียก `attention_resolve { item_id }` เพื่อถอนรายการ (ถูกลดสถานะเป็น self-resolved ตกลง silent pile ไม่ถูกลบ)

### ฝั่งมนุษย์ — demand queue และ overlay

รายการที่ flag เข้า **demand queue** เรียงตามน้ำหนักการย้อนกลับ: `irreversible` > `costly` > `reversible` เสมอกันให้อันเก่ากว่ามาก่อน (ทางแยกที่ค้างนานยิ่งพอกงาน rework ปลายน้ำ) — และ **จงใจไม่ใช้** `lane peek heat` เพราะ heat วัดความยุ่ง ไม่ใช่น้ำหนัก judgement

สัญญาณ ambient มีชิ้นเดียว: **backpressure gauge** ใน workspace footer — ตัวเลขนิ่ง ๆ ไม่กระพริบ สีตาม reversibility tier ที่หนักสุดในคิว (cyan / amber / red) และรวมยอดจากทุก harness tab ซ่อนตัวเมื่อคิวว่าง

มนุษย์เรียก overlay ด้วย **`Leader ;`** ดูการ์ดทีละใบ (`j`/`k` เลื่อน) แต่ละใบมีสามทางเลือก:

| ปุ่ม | การกระทำ | ผลต่อ lane |
|------|-----------|--------------|
| `a` | **Acknowledge** — เห็นชอบทาง `chosen` | lane ได้รับแจ้งว่าอนุมัติ (เหมือนกด Approve บน PR) ด้วยถ้อยคำที่ no-op-friendly — ถ้างานเสร็จแล้วไม่บังคับให้ตอบกลับ |
| `r` | **Redirect** — พิมพ์คำสั่งแก้ทางหนึ่งบรรทัด | ส่งถึง lane ตอน idle turn ถัดไป |
| `o` / `Enter` | **Dig** — เปิด transcript ของ lane ดูเต็ม ๆ | รายการยังค้างในคิว |

ไม่ทำอะไรเลย = defer (รายการอยู่ในคิวต่อ) — **ไม่มีปุ่ม dismiss** โดยเจตนา

### Silent pile และการตรวจย้อนหลัง

ทุก turn ที่จบโดยไม่ flag ถูกนับเป็น silent turn ต่อ lane overlay แสดง header เช่น `Claude-3 · 2 flagged · 12 silent` และกด `o` เข้าไปสุ่มตรวจ transcript ได้ — นี่คือกลไกขั้นต่ำที่ทำให้คำว่า "silent pile ยังตรวจได้" เป็นจริง

## ความเสี่ยงที่ยอมรับโดยรู้ตัว

- **Cognitive surrender** — lane ที่ประเมินงานตัวเองผิด ("ไม่มีอะไรต้องถาม") บนการเปลี่ยนแปลงอันตราย จะไม่สร้างรายการใดเลย นี่คือราคาของ self-report ล้วน ตัวบรรเทาเดียวคือ silent-turn audit ข้างต้น
- **Redirect มาช้า** — เพราะ lane ไม่เคยหยุดรอ คำสั่งแก้ทางอาจไปถึงช้าหลาย turn งาน rework ที่เกิดถือเป็นงานเครื่องราคาถูก แลกกับ attention มนุษย์ที่ประหยัดได้

ทางเลือกที่พิจารณาแล้วปฏิเสธ: observer LLM อิสระ (เป็น machinery ใหม่ที่ต้อง maintain และผิดได้พอกัน), deterministic floor (ผู้ใช้เลือกเชื่อ self-report), และ blocking mode (พา fleet กลับไปสภาพ "ทุก lane ค้างรอคุณ" ซึ่งคือปัญหาที่ feature นี้ตั้งใจแก้)

## Key relationships

- ภาพรวม harness และการควบคุมโดยมนุษย์ — [ACP harness](component-acp-harness)
- สัญญา tool `attention_flag` / `attention_resolve` ในชุด built-in — [MCP tools ในตัว](concept-built-in-mcp-tools)
- hook server ที่ dispatch tool call — [Rust backend](component-rust-backend)

## Sources

- `docs/128-attention-triage.md` — สเปกหลัก (รวม follow-up ของ spec 130 default-on, spec 134 prompt reframe, spec 183 acknowledge feedback)
- `docs/adr/0001-attention-triage-self-reported-router.md` — การตัดสินใจเชิง trust model และความเสี่ยงที่ยอมรับ
- `docs/138-attention-gauge-weight-dynamic.md` — gauge สีตามน้ำหนัก reversibility
- `src/acp/attention-triage.ts` — `AttentionTriageStore` (คิว, การจัดลำดับ, silent pile)
- `src/acp/attention-overlay.ts` — overlay UI และ `renderJudgementCard`
- `src-tauri/src/hook_server.rs` — descriptor และ dispatch ของ `attention_flag` / `attention_resolve`
- *The Orchestration Tax*, Addy Osmani (2026) — กรอบคิดต้นทาง
