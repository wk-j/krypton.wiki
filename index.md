<!-- okf
type: overview
title: สารบัญ wiki
description: ดัชนีหน้า wiki ทั้งหมด จัดตามหมวดความรู้หกหมวด
resource: https://github.com/wk-j/krypton/wiki
tags: [index, navigation]
timestamp: 2026-09-13T02:15:00+07:00
-->

# สารบัญ wiki

ดัชนีนี้คือ source of truth ของโครงสร้าง wiki — เมื่อเพิ่ม/ลบ/ย้ายหน้า ให้อัปเดตที่นี่ด้วยเสมอ

## Overview

- [ภาพรวมของ Krypton](overview) — Krypton คืออะไร ส่วนหลักต่อกันอย่างไร และคำศัพท์สำคัญ (workspace / window / lane)

## Components

- [ACP harness](component-acp-harness) — ระบบ lane สำหรับสั่งงาน AI coding agent หลายตัว, การประสานงานระหว่าง lane และเครื่องมือควบคุมโดยมนุษย์
- [Compositor และระบบ input](component-compositor-and-input) — หน้าต่าง DOM, ระบบคีย์บอร์ด modal, layout engine และ animation
- [Rust backend](component-rust-backend) — PTY, config/theme, เสียง และ hook server
- [การติดตามการใช้งาน LLM provider](component-usage-tracking) — ดึงโควตา/เครดิตของแต่ละ provider (Claude/Codex/Copilot/Cursor) รวมถึง Fable weekly meter และการนับ token ต่อ session

## Workflows

- [Workflow การพัฒนาและ build](workflow-development) — คำสั่งพัฒนา/ตรวจสอบ/build และวินัยเรื่องเอกสาร
- [Krypton ทำงานกับ GitHub issue อย่างไร](workflow-github-issues): ตั้ง working ticket ส่ง issue ให้ ACP lane วิเคราะห์ แก้ โพสต์ comment และติดตามสถานะแบบสด
- [Workflow #salty — orchestration แบบแบ่งชั้น model](workflow-salty-orchestration) — lane เดียววางแผน, executor ผูก model ตามความถนัด (Sonnet/Opus/Codex/Fable), ด่าน pushback ก่อนเขียนโค้ด
- [Remote ACP Harness ผ่าน SSH](workflow-remote-acp-harness) — เปิด Harness จาก SSH session หรือ profile, ติดตั้ง helper อัตโนมัติ และแยกงานที่รันบน local/remote

## Concepts

- [Attention flag และแนวคิด attention triage](concept-attention-triage) — agent ยกทางแยกสำคัญขึ้นคิว review ของมนุษย์แบบ non-blocking, trust model แบบ self-report และความเสี่ยงที่ยอมรับ
- [Codex Guardian และ Auto-review](concept-codex-auto-review-guardian): เส้นทางของ approval request ที่ข้าม sandbox ตั้งแต่ reviewer agent รับ context จนถึง fail-closed, retry และ circuit breaker
- [คำสั่ง # ในตัวของ harness](concept-built-in-commands) — 33 คำสั่งใน palette สามหมวด session/surface/agent, นามแฝง dispatch-only และ `#commands`
- [MCP tools ในตัวของ harness](concept-built-in-mcp-tools) — 13 เครื่องมือ `krypton-harness-memory`, หมวดหมู่ และวิธีเปิดหน้า `#tools`
- [Config และ theme](concept-config-and-themes) — ระบบ config TOML, theme และ hot-reload

## Decisions

- [ข้อจำกัดเชิงสถาปัตยกรรมและเหตุผล](decision-architecture-constraints) — กติกาตายตัวของโปรเจกต์ บทเรียนจาก macOS และ ADR ที่ควรรู้

## Sources

- [แหล่งข้อมูลหลักใน repository](sources) — แผนที่เอกสารใน repo และความต่างระหว่าง `docs/wiki/` กับ GitHub Wiki นี้

---

ประวัติการปรับปรุง wiki อยู่ที่ [log](log)
