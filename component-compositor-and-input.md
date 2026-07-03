---
type: components
title: Compositor และระบบ input ฝั่ง frontend
description: ระบบจัดการหน้าต่าง DOM, ระบบคีย์บอร์ดแบบ modal, layout engine และ animation ของฝั่ง TypeScript
resource: src/
tags: [compositor, input-router, layout, animation, xterm]
timestamp: 2026-07-03T22:40:00+07:00
---

# Compositor และระบบ input ฝั่ง frontend

## Summary

frontend ทั้งหมดเป็น TypeScript ล้วน (ไม่มี framework) จัดการ DOM ตรง ๆ โดยมีระบบย่อยหลักสี่ตัว:

- **Compositor** (`src/compositor.ts`) — วงจรชีวิตของหน้าต่าง, การจัด layout, Quick Terminal overlay และ tab/pane เป็นเจ้าของ `WindowState[]` และ `sessionMap` (map จาก session ไปยังตำแหน่ง pane เพื่อ route output จาก PTY แบบ O(1))
- **Input Router** (`src/input-router.ts`) — ระบบคีย์บอร์ดแบบ modal มีโหมด Normal, Compositor, Resize, Move, Swap, Selection, Hint, TabMove, CommandPalette, Dashboard กด leader key (`Cmd+P`) เพื่อเข้าโหมด Compositor และ Escape เพื่อกลับ Normal
- **Layout Engine** (`src/layout.ts`) — สองอัลกอริทึม: Grid (จัด tile อัตโนมัติแบบสมดุล) และ Focus (แบ่ง 65/35 โดยหน้าต่างที่ pin อยู่ฝั่งขวา)
- **Animation** (`src/animation.ts`) — transition ผ่าน WAAPI (morph, slide, crossfade) พร้อม buffer key input ระหว่างที่ animation เล่นอยู่ เพื่อไม่ให้ keypress หาย

จุดที่ต้องเข้าใจเวลาแก้เรื่องคีย์บอร์ด: `customKeyHandler` ดักคีย์ *ก่อน* ที่ xterm.js จะเห็น — การ return `false` หมายถึงกันไม่ให้ xterm.js ประมวลผลคีย์นั้น และคีย์ compositor แบบ single-action จะพากลับโหมด Normal อัตโนมัติหลังทำงานเสร็จ

## Key relationships

- รับ byte stream จาก PTY ผ่าน event `pty-output` ของ [Rust backend](component-rust-backend.md) แล้วส่งให้ xterm.js ตีความ
- ต้องเคารพกติกาใน [ข้อจำกัดเชิงสถาปัตยกรรม](decision-architecture-constraints.md) โดยเฉพาะ keyboard-first, single native window และงบ performance
- สี theme ถูก apply เป็น CSS custom properties — ดู [Config และ theme](concept-config-and-themes.md)

## Sources

- `CLAUDE.md` — สรุปหน้าที่ของแต่ละ module
- `docs/04-architecture.md` — โครงสร้าง DOM และความรับผิดชอบราย module
- `docs/05-data-flow.md` — เส้นทางของ keystroke, resize และการสลับ workspace
