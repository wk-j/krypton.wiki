---
type: decisions
title: ข้อจำกัดเชิงสถาปัตยกรรมและเหตุผล
description: กติกาที่ทุกฟีเจอร์ต้องเคารพ — keyboard-first, native window เดียว, ไม่มี framework — พร้อม trade-off ที่แลกมา
resource: CLAUDE.md
tags: [architecture, constraints, adr, performance, macos]
timestamp: 2026-07-03T22:40:00+07:00
---

# ข้อจำกัดเชิงสถาปัตยกรรมและเหตุผล

## Summary

Krypton มีกติกาตายตัวชุดหนึ่งที่ทุกฟีเจอร์ต้องเคารพ:

- **Keyboard-first** — ทุกฟีเจอร์ต้องมี keyboard shortcut เมาส์เป็นเรื่องรอง
- **Native window เดียว** — หน้าต่างทั้งหมดเป็น DOM element ห้ามสร้าง OS/Tauri window เพิ่มเด็ดขาด (การโปร่งใสและ compositor ทั้งระบบตั้งอยู่บนสมมติฐานนี้)
- **แบ่งหน้าที่ชัด** — Rust จัดการ PTY/config/เสียง และส่ง byte ดิบเท่านั้น ส่วนการตีความ VT, chrome, layout และ mode system เป็นของ frontend
- **ไม่มี CSS framework** — vanilla CSS ตั้งชื่อแบบ BEM (`.krypton-window__titlebar`, `.krypton-window--focused`)
- **ไม่มี frontend framework** — vanilla TypeScript จัดการ DOM ตรง ๆ
- **การวางตำแหน่งหน้าต่าง** ใช้ `position: absolute` + `transform: translate()` เพื่อเลี่ยง layout thrashing
- **งบ performance** — keypress-to-render < 16ms, animation 60 FPS, idle CPU < 1%

## การตัดสินใจที่มาจากบทเรียนบน macOS

ข้อห้ามหลายข้อไม่ใช่รสนิยมแต่เป็นบั๊กจริงที่เจอมาแล้ว:

- **ห้ามใช้ `backdrop-filter: blur()`** — ทำให้หน้าต่างค้างบน WKWebView แบบโปร่งใส
- **ห้ามใช้ fullscreen API ของ macOS** — ทำลายความโปร่งใส ต้องตั้ง position+size เองแทน
- fd 0/1/2 ต้องถูกจองตอน startup ไม่งั้น log จะกลายเป็น keystroke ปลอมใน shell แรก (รายละเอียดใน [Rust backend](component-rust-backend.md))

## ADR

การตัดสินใจเชิงสถาปัตยกรรมที่เป็นทางการอยู่ใน `docs/adr/` (มี 11 ฉบับ ณ 2026-07) ตัวอย่างที่ควรรู้:

- `0003` — code wiki ของ `#wiki` เก็บเป็น markdown ในตัว repo เป้าหมาย (`docs/wiki/`) ไม่เก็บใน harness memory เพื่อให้ git-versioned และมนุษย์อ่าน/diff ได้
- `0005`, `0006` — `kryptonctl` คุยกับแอปผ่าน authenticated loopback HTTP
- `0009` — priority ของ diff review เป็นสิ่งที่ lane รายงานเอง (self-reported)
- `0011` — Orchestrator เป็น lane อภิสิทธิ์ตัวแรก และ console เป็น surface แรกที่ mutate ข้าม lane ได้ โดยตีกรอบไว้จงใจ

## Key relationships

- กติกาเหล่านี้กำกับทั้ง [Compositor และระบบ input](component-compositor-and-input.md) และ [Rust backend](component-rust-backend.md)
- แนวปฏิบัติว่า docs คือ spec ตัวจริง อยู่ใน [workflow การพัฒนา](workflow-development.md)

## Sources

- `CLAUDE.md` — หัวข้อ Architecture Constraints และ Platform Gotchas
- `docs/04-architecture.md` — เหตุผลละเอียดของแต่ละกับดัก
- `docs/adr/` — ADR ทั้งหมด
