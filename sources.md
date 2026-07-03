---
type: sources
title: แหล่งข้อมูลหลักใน repository
description: แผนที่เอกสารสำคัญใน repo — spec, ADR, design spec และ code wiki ในตัว repo
resource: docs/
tags: [docs, adr, design-spec, progress, code-wiki]
timestamp: 2026-07-03T22:40:00+07:00
---

# แหล่งข้อมูลหลักใน repository

## Summary

เอกสารใน repo จัดเป็นชั้น ๆ และถือเป็น **spec ตัวจริง** (ถ้าโค้ดกับเอกสารขัดกัน ให้แก้เอกสารให้ตรงของจริง):

- `README.md` — ภาพรวมสำหรับคนนอก: ฟีเจอร์, harness, tech stack
- `CLAUDE.md` — แนวทางถาวรสำหรับ AI agent ที่ทำงานกับ repo นี้ (สถาปัตยกรรมย่อ, กติกา, คำสั่ง)
- `docs/PROGRESS.md` — สถานะ milestone และบันทึกงานที่เพิ่ง land — จุดเริ่มค้นว่าฟีเจอร์ไหนทำถึงไหน
- `docs/01`–`07` — เอกสารแกน: introduction, requirements, architecture, data flow, configuration, milestones
- `docs/<NN>-<feature>.md` — implementation spec รายฟีเจอร์ ไล่เลขถึงราว 184 (ณ 2026-07) ชุด `1xx` ส่วนใหญ่คือ ACP harness
- `docs/adr/` — Architecture Decision Records 11 ฉบับ
- `DESIGN.md` / `DESIGN.nasa.md` / `DESIGN.amber.md` / `DESIGN.binance.md` — visual identity spec ของแต่ละ surface (default cyberpunk, Vault Viewer, Agent view, และหน้า browser-served ตามลำดับ)

## docs/wiki — code wiki ในตัว repo (คนละชั้นกับ GitHub Wiki นี้)

`docs/wiki/` คือ *code wiki* ที่ AI lane เขียนสะสมระหว่างทำงานผ่านคำสั่ง `#wiki` ของ harness (ตาม ADR 0003) — เป็นชั้น "ทำไม" ภาษาอังกฤษ เก็บ rationale และ trade-off ของการแก้โค้ด เชื่อมด้วยลิงก์ `[[page]]`

ส่วน GitHub Wiki ที่คุณกำลังอ่านอยู่นี้เป็น knowledge layer ภาษาไทยสำหรับผู้อ่านที่อยากเข้าใจภาพรวมของ repo ทั้งสองชั้นอยู่คนละ git repository และไม่ sync กันอัตโนมัติ

## Key relationships

- ภาพรวมของระบบที่เอกสารพวกนี้บรรยาย — ดู [ภาพรวม](overview.md)
- วินัยการอัปเดตเอกสารเมื่อ implement ฟีเจอร์ — ดู [workflow การพัฒนา](workflow-development.md)

## Sources

- `docs/PROGRESS.md`, `docs/adr/`, `docs/wiki/index.md`
- `docs/adr/0003-code-wiki-lives-in-target-repo-not-harness-memory.md`
