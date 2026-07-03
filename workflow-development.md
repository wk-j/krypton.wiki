---
type: workflows
title: Workflow การพัฒนาและ build
description: คำสั่งที่ใช้พัฒนา ตรวจสอบ และ build Krypton ทั้งฝั่ง frontend และ Rust
resource: Makefile
tags: [development, build, cargo, npm, tauri, make]
timestamp: 2026-07-03T22:40:00+07:00
---

# Workflow การพัฒนาและ build

## Summary

งานประจำวันใช้คำสั่งชุดนี้จาก root ของ repo:

```sh
npm install       # ติดตั้ง dependency ฝั่ง frontend
npx tauri dev     # รันแอปเต็มระบบ (Rust backend + Vite dev server) — หรือ make dev
npm run check     # type-check frontend อย่างเดียว (tsc --noEmit)
npm run build     # build frontend (tsc --noEmit && vite build)
npx tauri build   # build app bundle สำหรับแจกจ่าย — หรือ make build
make install      # build แล้วติดตั้ง Krypton.app + kryptonctl (macOS)
make clean        # cargo clean + rm -rf dist
```

`make install` ติดตั้งแอปลง `/Applications` และ `kryptonctl` ลง `~/.local/bin` (เปลี่ยนปลายทาง CLI ได้ด้วย `CLI_INSTALL_DIR=/path make install`)

ฝั่ง Rust ทำงานจากใน `src-tauri/`:

```sh
cargo build
cargo clippy              # lint — ต้องผ่านโดยไม่มี warning
cargo fmt                 # format (indent 4 ช่อง)
cargo test                # รัน test ทั้งหมด
cargo test test_name      # รันทีละ test
cargo test -- --nocapture # ให้เห็น stdout/stderr ตอน test
```

## วินัยเรื่องเอกสาร

โปรเจกต์นี้ถือว่า `docs/` คือ spec ตัวจริง — ถ้า implementation เพี้ยนไปจาก spec ให้แก้เอกสารให้ตรงความจริง ฟีเจอร์จะนับว่าเสร็จเมื่อเอกสารที่เกี่ยวข้องสะท้อนของจริงแล้วเท่านั้น และเมื่อปิด milestone ต้องอัปเดต `docs/PROGRESS.md`

ฟีเจอร์ใหม่ที่แตะหลายไฟล์หรือหลาย subsystem ต้องเขียน implementation spec ที่ `docs/<NN>-<feature-name>.md` และรอ approve ก่อนเริ่มเขียนโค้ด (ตาม skill `/design-first`)

## Key relationships

- โครงสร้างที่คำสั่งพวกนี้ build อธิบายใน [ภาพรวม](overview.md)
- กติกา code style และข้อห้าม อยู่ใน [ข้อจำกัดเชิงสถาปัตยกรรม](decision-architecture-constraints.md)

## Sources

- `CLAUDE.md` — รายการคำสั่งและ code style
- `README.md`, `Makefile` — คำสั่ง build และติดตั้ง
- `docs/PROGRESS.md` — สถานะ milestone
