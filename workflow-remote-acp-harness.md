<!-- okf
type: workflows
title: Remote ACP Harness ผ่าน SSH
description: วิธีเปิด ACP Harness ให้ agent ทำงานบนเครื่อง remote พร้อมกลไกติดตั้ง helper อัตโนมัติ การเชื่อมต่อ และข้อจำกัด
resource: docs/247-remote-acp-harness.md
tags: [acp, harness, ssh, remote-runtime, workflow]
timestamp: 2026-09-13T02:15:00+07:00
-->

# Remote ACP Harness ผ่าน SSH

## Summary

Remote ACP Harness ให้ Krypton แสดง UI และเก็บสถานะ lane ไว้บนเครื่อง local แต่ย้าย agent process, การอ่านเขียนไฟล์ และคำสั่ง Git ไปทำบนเครื่อง remote ผ่าน SSH เหมาะกับงานที่ source code หรือ toolchain อยู่บน server แต่ยังต้องการใช้ Harness จากเครื่องหลัก

ทุก lane ใน Harness เดียวกันใช้ remote workspace เดียวกัน จะผสม lane local กับ remote ใน Harness เดียวไม่ได้

Krypton ติดตั้ง `krypton-remote` helper ให้เองตอนเชื่อมต่อครั้งแรก ไม่ต้อง copy binary, ติดตั้ง Rust, ใช้ `sudo` หรือแก้ remote `PATH`

## สิ่งที่ต้องมีบนเครื่อง remote

- SSH server ที่เข้าได้จากเครื่อง local
- project directory ที่มีอยู่จริงและใช้ absolute path
- agent CLI ที่ต้องการใช้ เช่น `codex`, `claude`, `gemini` หรือ `cursor-agent`
- การ login หรือ API credential ของ agent CLI นั้นบนเครื่อง remote

`krypton-remote` ไม่ต้องติดตั้งเอง แต่ Krypton จะไม่ copy agent CLI หรือ credential จากเครื่อง local ไปให้

## เปิดจาก SSH session ที่ใช้อยู่

1. เปิด terminal window ใน Krypton แล้ว SSH เข้าเครื่องปลายทางตามปกติ
2. `cd` ไปยัง project ที่ต้องการทำงาน ถ้า shell ส่ง OSC 7 อยู่ Krypton จะจำ remote CWD ไว้โดยไม่รันคำสั่งแทรกใน terminal
3. โฟกัส terminal window นั้นแล้วกด `Leader Shift+S`
4. เลือก `Current SSH` ถ้า Krypton หา remote CWD ไม่ได้ ให้กรอก absolute project path
5. กด `Enter` รอเชื่อมต่อ แล้วเลือก agent จาก lane picker

Krypton ใช้ SSH session เดิมเป็นแหล่งข้อมูลของ user, host, port, identity file, ProxyJump และ ControlMaster เท่านั้น ACP traffic จะเปิดช่อง `ssh -T` แยกต่างหาก ไม่เขียนคำสั่งหรือข้อมูล protocol ลงใน interactive shell ที่กำลังใช้อยู่

## เปิดจาก profile

เพิ่ม profile ใน `~/.config/krypton/krypton.toml` เมื่อต้องเข้าเครื่องเดิมบ่อย ๆ

```toml
[[acp_harness.remote_profiles]]
name = "buildbox"
host = "buildbox"
project_dir = "/srv/repos/krypton"
connect_timeout_seconds = 15
```

`host` เป็น alias จาก `~/.ssh/config` ส่วน user, port, identity และ ProxyJump ตั้งไว้ใน OpenSSH config ตามปกติ หลังบันทึก config ให้ใช้ Reload Config หรือเปิด Krypton ใหม่ แล้วกด `Leader Shift+S` เพื่อเลือก profile

## ตอนเชื่อมต่อเกิดอะไรขึ้น

1. Rust backend resolve ค่า OpenSSH ด้วย `ssh -G` และตรวจว่ามี ControlMaster ที่ยืมใช้ได้หรือไม่ ถ้าไม่มี Krypton จะเปิด socket ของตัวเอง
2. ระบบตรวจ `~/.cache/krypton/remote/<app-version>/krypton-remote` บน remote ด้วยคำสั่ง `version`
3. ถ้า helper ยังไม่มีหรือ version ไม่ตรง ระบบใช้ `uname` ตรวจ OS และ CPU architecture
4. target ที่ตรงกับเครื่อง local จะใช้ binary ที่ bundle มากับแอป target อื่นจะดาวน์โหลดจาก Krypton release พร้อมไฟล์ SHA-256 แล้วตรวจ checksum ก่อนอัปโหลด
5. Krypton stream binary ผ่าน SSH stdin ไปยัง temporary file ตั้ง mode `0700` แล้ว rename ไปยัง cache แบบ atomic
6. ระบบตรวจ version ซ้ำ จากนั้นเปิด `krypton-remote serve --stdio` แบบไม่มี PTY และส่ง protocol `Hello`
7. `krypton-remote` เปิด agent process และทำ workspace operation บน remote ส่วน ACP request correlation, permission, transcript, lane state และ UI ยังอยู่บน local

เมื่อเชื่อมครั้งถัดไป ถ้า version probe ผ่าน Krypton จะใช้ไฟล์ใน cache ทันที ไม่ดาวน์โหลดหรืออัปโหลดซ้ำ

## Platform ที่รองรับ

| Remote OS | CPU | Release target |
| --- | --- | --- |
| macOS | Apple Silicon | `aarch64-apple-darwin` |
| macOS | Intel | `x86_64-apple-darwin` |
| Linux | arm64 | `aarch64-unknown-linux-gnu` |
| Linux | x86_64 | `x86_64-unknown-linux-gnu` |

Windows remote ยังไม่รองรับ หากเครื่อง local กับ remote เป็นคนละ target การเชื่อมครั้งแรกต้องมี asset และไฟล์ `.sha256` ของ version เดียวกับแอปอยู่ใน GitHub release

## ขอบเขตความปลอดภัย

- ใช้ `BatchMode=yes` จึงไม่รับ password, passphrase หรือ host-key prompt ใน Harness ถ้ายังไม่เคยยืนยัน ให้รัน `ssh <host>` ใน terminal ก่อนหนึ่งครั้ง
- project path, agent command, argument และ environment ส่งเป็น JSON หลัง protocol เชื่อมแล้ว ไม่ต่อข้อความเหล่านี้เข้า remote shell command
- Krypton ไม่เปิด ACP endpoint สาธารณะ Harness MCP ใช้ SSH reverse forward ที่ bind เฉพาะ loopback
- ไม่เปิด SSH agent forwarding เพิ่ม ถ้า `~/.ssh/config` เปิด `ForwardAgent` อยู่ ระบบจะแจ้ง warning
- เมื่อยืม ControlMaster จาก terminal เดิม Krypton จะไม่ปิด master นั้น ตอน Harness ปิด ระบบปิดเฉพาะ master ที่ Krypton สร้างเอง
- agent process อยู่ใน process group ของ helper เมื่อช่อง SSH ปิด helper จะ terminate process ที่ยังเหลืออยู่

## การ reconnect

ถ้า SSH หลุด Harness จะเปลี่ยนเป็น `disconnected` และเก็บ transcript, draft, queue, session id กับ permission ไว้ งานที่กำลังส่งอยู่จะเป็น outcome-unknown และระบบจะไม่ replay prompt ให้อัตโนมัติ

กด `Enter` บน disconnected header หรือเลือก `Reconnect Remote Harness` จาก command palette ระบบจะเปิด helper ใหม่ แล้วลอง `session/resume`, `session/load` และ fresh session ตามลำดับ

## ฟีเจอร์ที่ยังใช้ไม่ได้ใน remote mode

งานหลักของ ACP lane ใช้ได้ รวมถึง permission, remote fs callback, project MCP config, Harness memory tunnel, Git branch และ diff ที่เปิดจาก Harness

surface ที่ยังผูกกับ local filesystem จะปิดไว้เพื่อไม่ให้ path ชื่อเดียวกันไปอ่านหรือแก้ไฟล์ผิดเครื่อง ได้แก่ File Manager, Vault, Pencil, Hurl, ticket, docs, artifact, daily note, Xenon, usage persistence, local image resolution และการเปิดไฟล์ remote ด้วย local editor

## แก้ปัญหาเบื้องต้น

| อาการ | จุดที่ควรตรวจ |
| --- | --- |
| `Permission denied` หรือ host-key error | เปิด terminal แล้วใช้ `ssh <host>` ให้สำเร็จก่อน จากนั้นลองใหม่ |
| `unsupported remote platform` | ตรวจว่า remote เป็น macOS/Linux และใช้ arm64/x86_64 |
| release asset หรือ checksum เป็น `404` | version ของแอปต้องมี `krypton-remote-<target>` และ `.sha256` ใน GitHub release |
| เปิด Harness ได้แต่สร้าง lane ไม่สำเร็จ | ติดตั้งและ login agent CLI บน remote แล้วตรวจว่า non-interactive SSH หา command นั้นเจอ |
| remote project path ไม่ถูกต้อง | profile และ Current SSH ต้องส่ง absolute path ที่มีอยู่จริง |

## Key relationships

- ภาพรวม lane, permission และ peering อยู่ที่ [ACP harness](component-acp-harness)
- SSH transport และ helper อยู่ใน [Rust backend](component-rust-backend)
- profile ใช้ระบบ config เดียวกับ [Config และ theme](concept-config-and-themes)

## Sources

- [Implementation spec 247](https://github.com/wk-j/krypton/blob/master/docs/247-remote-acp-harness.md)
- [`remote_harness.rs`](https://github.com/wk-j/krypton/blob/master/src-tauri/src/remote_harness.rs)
- [`krypton-remote`](https://github.com/wk-j/krypton/tree/master/src-tauri/remote-runtime)
- [Remote profile configuration](https://github.com/wk-j/krypton/blob/master/docs/06-configuration.md#acp-harness-configuration)
- [ACP Harness usage](https://github.com/wk-j/krypton/blob/master/docs/72-acp-harness-view.md#remote-execution-target-spec-247)
- [Release asset workflow](https://github.com/wk-j/krypton/blob/master/.github/workflows/remote-runtime-release.yml)
