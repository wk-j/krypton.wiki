---
type: concepts
title: Config และ theme
description: ระบบ config แบบ TOML, theme built-in/custom และกลไก hot-reload
resource: docs/06-configuration.md
tags: [config, toml, theme, hot-reload, css-custom-properties]
timestamp: 2026-07-03T22:40:00+07:00
---

# Config และ theme

## Summary

config ของผู้ใช้อยู่ที่ `~/.config/krypton/krypton.toml` — ถ้ายังไม่มี ระบบจะสร้างพร้อมค่า default ให้ตอนรันครั้งแรก endpoint loopback สำหรับ `kryptonctl` เปิดเป็น default ผ่าน `[acp_controller].enabled`

ฝั่ง theme:

- theme built-in มีสองตัว: `krypton-dark` และ `legacy-radiance`
- theme custom วางเป็นไฟล์ TOML ใน `~/.config/krypton/themes/*.toml`
- สีของ theme ถูก apply เป็น CSS custom properties ชื่อ `--krypton-*` บน `document.documentElement`

ทั้ง config และ theme **hot-reload ได้**: backend เฝ้าดู config directory ด้วย filesystem watcher (debounce 300ms) แก้ไฟล์ `.toml` แล้วผลปรากฏทันทีโดยไม่ต้อง restart ผ่าน event `config-changed` / `theme-changed`

## Key relationships

- ฝั่งที่โหลดและเฝ้าดูไฟล์คือ [Rust backend](component-rust-backend.md)
- ฝั่งที่รับ event แล้ว apply ตัวแปร CSS คือ [Compositor และระบบ input](component-compositor-and-input.md)

## Sources

- `docs/06-configuration.md` — reference ของ config TOML ทั้งหมดพร้อมตัวอย่าง
- `docs/10-theme-specification.md` — สเปกรูปแบบ theme
- `README.md` — ตำแหน่งไฟล์ config และ `[acp_controller].enabled`
