<!-- okf
type: sources
title: บันทึกการปรับปรุง wiki
description: ประวัติการเปลี่ยนแปลง wiki เรียงตามเวลา พร้อมหลักฐานอ้างอิง
resource: https://github.com/wk-j/krypton/wiki
tags: [log, maintenance]
timestamp: 2026-07-03T22:40:00+07:00
-->

# บันทึกการปรับปรุง wiki

## 2026-07-03 — แก้ลิงก์ภายในให้ชี้หน้า render แทนไฟล์ดิบ

- **การกระทำ:** ตัดนามสกุล `.md` ออกจากลิงก์ภายในทุกหน้า (`[x](overview.md)` → `[x](overview)`) เพราะ GitHub Wiki เสิร์ฟหน้า render ด้วยชื่อหน้าแบบไม่มีนามสกุล — ลิงก์ที่มี `.md` จะพาไปไฟล์ markdown ดิบแทน
- **หน้าที่แก้:** ทุกหน้า (พบจากรายงานของผู้ใช้ว่าลิงก์ใน `_Sidebar` เปิดไฟล์ดิบ)
- **หลักฐาน:** พฤติกรรมจริงของ GitHub Wiki บน `https://github.com/wk-j/krypton/wiki`

## 2026-07-03 — สร้าง wiki ชุดแรก

- **การกระทำ:** สร้างโครง wiki เริ่มต้นตามหมวดความรู้หกหมวด (overview / components / workflows / concepts / decisions / sources) และแทนที่ `Home.md` placeholder ที่ GitHub สร้างให้
- **หน้าที่สร้าง:** `Home.md`, `index.md`, `overview.md`, `component-acp-harness.md`, `component-compositor-and-input.md`, `component-rust-backend.md`, `workflow-development.md`, `concept-config-and-themes.md`, `decision-architecture-constraints.md`, `sources.md`, `_Sidebar.md`, `log.md`
- **หลักฐาน:** `README.md`, `CLAUDE.md`, `docs/PROGRESS.md` (last updated 2026-06-24), `docs/04-architecture.md`, `docs/06-configuration.md`, `docs/adr/0003`, `docs/adr/0011`
