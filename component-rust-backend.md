<!-- okf
type: components
title: Rust backend — PTY, config, เสียง และ hook server
description: หน้าที่ของฝั่ง Rust (Tauri v2) ตั้งแต่จัดการ PTY session ไปจนถึงเสิร์ฟ loopback API
resource: src-tauri/src/
tags: [rust, tauri, pty, portable-pty, rodio, axum, hot-reload]
timestamp: 2026-07-04T16:40:00+07:00
-->

# Rust backend

## Summary

ฝั่ง Rust (`src-tauri/src/`) รับผิดชอบสี่เรื่องหลัก:

- **PTY** — spawn/read/write/resize session ผ่าน `portable-pty` แล้วส่งต่อ byte ดิบขึ้น frontend ทาง event `pty-output` โดย*ไม่*ตีความ VT sequence เอง (เป็นงานของ xterm.js)
- **Config และ theme** — โหลด TOML จาก `~/.config/krypton/krypton.toml`, resolve theme (built-in และ custom) และเฝ้าดู config directory เพื่อ hot-reload (debounce 300ms ผ่าน crate `notify`)
- **เสียง** — `sound.rs` ใช้ `rodio` บน audio thread แยก เล่น WAV pack ที่ bundle มาเป็น Tauri resource
- **Hook server** (`hook_server.rs`, ใช้ axum) — เสิร์ฟ loopback surfaces ของ harness (lane monitor, artifact gallery, docs browser, `/commands`, `/tools`), MCP server ในตัว `krypton-harness-memory` ต่อ lane (`/mcp/harness/...`) และ control API ที่ `kryptonctl` ใช้

state ที่แชร์กันถูกห่อด้วย `Arc<RwLock<_>>` และ manage ผ่าน Tauri ส่วน command ทุกตัวคืนค่า `Result<T, String>` เพื่อให้ serialize ข้าม IPC ได้ และต้องลงทะเบียนใน `lib.rs` ผ่าน `.invoke_handler(tauri::generate_handler![...])`

## IPC surface

- **Commands**: `spawn_pty`, `write_to_pty`, `resize_pty`, `get_config`, `get_theme`, `list_themes`, `reload_config`, `open_url`, `get_pty_cwd`
- **Events**: `pty-output`, `theme-changed`, `config-changed`, `pty-progress`, `process-changed`

## กับดักเฉพาะ macOS ที่ backend ต้องแก้

- GUI bundle ของ macOS เริ่มรันโดย fd 0/1/2 ถูกปิด — ถ้าไม่จัดการ `openpty()` ครั้งแรกจะได้ master fd เป็น 0/1/2 แล้ว log/stderr จะไหลลง PTY กลายเป็น keystroke ปลอมใน shell แรก จึงมี `lib.rs::ensure_std_fds()` จอง fd ทั้งสามด้วย `/dev/null` ตอน startup
- GUI app ไม่ inherit env var จาก shell — `get_env_var` มี fallback spawn login shell แล้วเรียก `printenv` (ไม่ผูกกับ syntax ของ shell ใด จึงใช้ได้ทั้ง bash/zsh/fish)
- ต้องตั้งตำแหน่ง+ขนาดหน้าต่างเองแทน fullscreen API และมี trick `always_on_top(true)` แล้วปิดทันทีเพื่อแก้เรื่อง focus

## Key relationships

- คู่สนทนาอีกฝั่งของ IPC คือ [Compositor และระบบ input](component-compositor-and-input)
- hook server คือฐานของ loopback surfaces และ `kryptonctl` ใน [ACP harness](component-acp-harness)
- รูปแบบไฟล์ config อธิบายใน [Config และ theme](concept-config-and-themes)

## Sources

- `CLAUDE.md` — สรุปหน้าที่ backend และ platform gotchas
- `docs/04-architecture.md` — รายละเอียดเต็ม รวมหัวข้อ "macOS GUI Bundle stdio Hijacks PTY Master"
