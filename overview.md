---
type: overview
title: ภาพรวมของ Krypton
description: Krypton คืออะไร ประกอบด้วยส่วนหลักอะไรบ้าง และแต่ละส่วนต่อกันอย่างไร
resource: README.md
tags: [tauri, rust, typescript, xterm, acp, terminal-emulator]
timestamp: 2026-07-03T22:40:00+07:00
---

# ภาพรวมของ Krypton

## Summary

Krypton คือ terminal emulator ที่ออกแบบให้ใช้งานด้วยคีย์บอร์ดเป็นหลัก มาพร้อมหน้าตาสไตล์ cyberpunk และมีจุดขายหลักคือ **ACP harness** — พื้นที่เดียวสำหรับสั่งงานและประสาน AI coding agent หลายตัวพร้อมกัน สร้างด้วย **Rust + Tauri v2** ฝั่ง backend และ **TypeScript + xterm.js** ฝั่ง frontend

หัวใจของสถาปัตยกรรมคือการใช้ native window เพียงบานเดียว: หน้าต่าง Tauri แบบเต็มจอ ไร้ขอบ และโปร่งใส ทำหน้าที่เป็น shell ล่องหน ส่วน "หน้าต่าง terminal" ทั้งหมดที่ผู้ใช้เห็นเป็น DOM element ที่มี chrome วาดเอง ลอยอยู่บนพื้นผิว workspace โปร่งใส

## คำศัพท์สำคัญ

- **Workspace** — virtual desktop หนึ่งจอ (การจัดวางหน้าต่าง terminal แบบเต็มหน้าจอ)
- **Window** — terminal instance ที่เป็น DOM element พร้อม chrome ของตัวเอง (*ไม่ใช่* native OS window)
- **Lane** — ช่องของ AI agent หนึ่งตัวใน ACP harness มี session, transcript และสถานะของตัวเอง

## Key relationships

ระบบแบ่งเป็นสองซีกที่คุยกันผ่าน Tauri IPC:

- ซีก Rust backend ดูแล PTY, config/theme และเสียง — ดู [Rust backend](component-rust-backend.md)
- ซีก TypeScript frontend เป็น compositor, ระบบคีย์บอร์ด และ layout — ดู [Compositor และระบบ input](component-compositor-and-input.md)
- ฟีเจอร์เด่นคือ harness สำหรับ AI agent หลายตัว — ดู [ACP harness](component-acp-harness.md)
- กติกาการออกแบบที่ทั้งระบบต้องเคารพ — ดู [ข้อจำกัดเชิงสถาปัตยกรรม](decision-architecture-constraints.md)

รูปแบบ IPC มีสองแบบ: **commands** (request/response เช่น `spawn_pty`, `get_config`) และ **events** (streaming เช่น `pty-output`, `theme-changed`) โดยฝั่ง Rust ทำหน้าที่ส่งต่อ byte ดิบจาก PTY เท่านั้น การตีความ VT sequence เป็นงานของ xterm.js ทั้งหมด

## Sources

- `README.md` — ภาพรวมฟีเจอร์และ tech stack
- `CLAUDE.md` — สถาปัตยกรรมย่อและคำศัพท์
- `docs/01-introduction.md`, `docs/04-architecture.md` — สเปกละเอียด
