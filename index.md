---
type: overview
title: สารบัญ wiki
description: ดัชนีหน้า wiki ทั้งหมด จัดตามหมวดความรู้หกหมวด
resource: https://github.com/wk-j/krypton/wiki
tags: [index, navigation]
timestamp: 2026-07-03T22:40:00+07:00
---

# สารบัญ wiki

ดัชนีนี้คือ source of truth ของโครงสร้าง wiki — เมื่อเพิ่ม/ลบ/ย้ายหน้า ให้อัปเดตที่นี่ด้วยเสมอ

## Overview

- [ภาพรวมของ Krypton](overview.md) — Krypton คืออะไร ส่วนหลักต่อกันอย่างไร และคำศัพท์สำคัญ (workspace / window / lane)

## Components

- [ACP harness](component-acp-harness.md) — ระบบ lane สำหรับสั่งงาน AI coding agent หลายตัว, การประสานงานระหว่าง lane และเครื่องมือควบคุมโดยมนุษย์
- [Compositor และระบบ input](component-compositor-and-input.md) — หน้าต่าง DOM, ระบบคีย์บอร์ด modal, layout engine และ animation
- [Rust backend](component-rust-backend.md) — PTY, config/theme, เสียง และ hook server

## Workflows

- [Workflow การพัฒนาและ build](workflow-development.md) — คำสั่งพัฒนา/ตรวจสอบ/build และวินัยเรื่องเอกสาร

## Concepts

- [Config และ theme](concept-config-and-themes.md) — ระบบ config TOML, theme และ hot-reload

## Decisions

- [ข้อจำกัดเชิงสถาปัตยกรรมและเหตุผล](decision-architecture-constraints.md) — กติกาตายตัวของโปรเจกต์ บทเรียนจาก macOS และ ADR ที่ควรรู้

## Sources

- [แหล่งข้อมูลหลักใน repository](sources.md) — แผนที่เอกสารใน repo และความต่างระหว่าง `docs/wiki/` กับ GitHub Wiki นี้

---

ประวัติการปรับปรุง wiki อยู่ที่ [log](log.md)
