<!-- okf
type: workflows
title: Krypton ทำงานกับ GitHub issue อย่างไร
description: ตั้ง working ticket ส่ง issue ให้ ACP lane วิเคราะห์ แก้ โพสต์ comment และติดตามสถานะแบบสด
resource: docs/178-github-issue-fixing.md
tags: [github, issue, acp, lane, workflow, gh]
timestamp: 2026-08-30T00:00:00+07:00
-->

# Krypton ทำงานกับ GitHub issue อย่างไร

## Summary

Krypton ไม่ได้มี GitHub client อีกชุดอยู่ในหน้าจอ ACP harness เมื่อผู้ใช้เลือก action ที่เกี่ยวกับ issue ตัว harness จะสร้าง prompt ตาม workflow แล้วส่งเข้า ACP lane จากนั้น agent ใน lane จึงอ่านหรือเขียนข้อมูลบน GitHub ผ่านเครื่องมือที่มีอยู่ เช่น `gh` และ `curl` รวมถึงแก้โค้ด build และรัน test ใน repository ปัจจุบัน

เส้นทางหลักจึงเป็นแบบนี้:

```text
GitHub issue → action ใน Krypton → prompt เข้า ACP lane
             → agent ใช้ gh / curl / เครื่องมือแก้โค้ด
             → issue_progress ส่งสถานะกลับเข้า Krypton
```

ข้อดีของโครงสร้างนี้คือ transcript, permission mode และผลจากเครื่องมือทุกตัวอยู่ใน lane เดียวกับงาน ผู้ใช้จึงเห็นว่า agent อ่านอะไร แก้ไฟล์ไหน หรือกำลังรอ permission ตรงจุดใด

## เลือก working ticket

พิมพ์ `#ticket` ใน composer เพื่อเปิดรายการ issue ที่ยังเปิดอยู่ Krypton เรียก `gh issue list` จาก `projectDir` และให้ `gh` หา repository จาก Git remote ปัจจุบัน รายการแสดงได้สูงสุด 50 issue และค้นหาจากเลข issue, title หรือ label ได้

ใน dialog ใช้ปุ่มได้ดังนี้:

| ปุ่ม | ผลลัพธ์ |
|------|---------|
| `↑` / `↓` หรือ `Ctrl+P` / `Ctrl+N` | เลื่อน issue ที่เลือก |
| พิมพ์ข้อความ / `Backspace` | กรองรายการ |
| `Enter` | ตั้ง issue เป็น working ticket โดยยังไม่เริ่มงาน |
| `Cmd/Ctrl+1` | วิเคราะห์ issue ใน active lane |
| `Cmd/Ctrl+2` | ให้ active lane โพสต์ comment |
| `Cmd/Ctrl+3` | แก้ issue ใน active lane |
| `Esc` | ปิด dialog |

working ticket เป็น context กลางหนึ่งรายการต่อ harness ทุก lane จะเห็น pin ของ issue นี้ใน turn ถัดไป และใช้คำสั่ง GitHub issue โดยไม่ต้องใส่ URL ซ้ำได้ การตั้ง ticket ยังไม่ถือว่ามอบหมายงานหรือผูก issue กับ lane การผูกจะเกิดเมื่อ lane รายงานงานจริงผ่าน `issue_progress`

นอกจาก picker แล้ว ตั้งค่าโดยตรงได้ด้วย `#ticket owner/repo#123` หรือ URL แบบ `https://github.com/owner/repo/issues/123` ใช้ `#ticket refresh` เพื่อโหลดข้อมูลใหม่ และ `#ticket clear` เพื่อล้าง ticket ปัจจุบัน

## เริ่มงานใน lane ปัจจุบันหรือ lane ใหม่

Krypton แยกสองกรณีนี้ชัดเจน:

### ทำต่อใน active lane

ปุ่ม Analyze, Post comment และ Fix here ใน ticket dialog รวมถึงคำสั่ง `#analyze-github-issue`, `#post-github-comment` และ `#fix-github-issue` จะส่ง prompt เข้า lane ที่เปิดอยู่ ไม่สร้าง lane ใหม่ วิธีนี้เก็บ transcript, permission และ context เดิมไว้ด้วยกัน

ก่อนเริ่มงาน Krypton ตรวจว่า lane มี client และอยู่ในสถานะ `idle` หรือ `awaiting_peer` ถ้า lane ยังทำงานอยู่หรือหยุดไปแล้ว action ที่เริ่มงานจะใช้ไม่ได้ แต่ผู้ใช้ยังตั้ง working ticket ได้

### ส่งให้ lane ใหม่

ใช้ `#dispatch-github-issue owner/repo#123` เมื่อต้องการ lane ใหม่สำหรับ issue นั้น Krypton จะอ่าน title และ body ผ่าน `gh issue view` ถ้าทำได้ จากนั้นสร้าง issue-to-lane binding ตั้ง goal ของ lane แล้วส่ง prompt แก้ issue เข้าไป

ทุก surface ใช้ `dispatchIssue()` เส้นทางเดียวกัน ทั้ง command palette, `#dispatch-github-issue`, control operation `github.dispatch-issue` และการสั่งจาก browser extension ถ้า issue ผูกกับ lane ที่ยังทำงานอยู่แล้ว Krypton จะเปิด lane เดิมแทนการสร้างงานซ้ำ

## คำสั่งที่ใช้กับ GitHub issue

| คำสั่ง | ทำอะไร | ผลต่อ GitHub |
|--------|--------|----------------|
| `#create-github-issue <รายละเอียด> [-R owner/repo]` | ร่าง title และ body แล้วสร้าง issue ใหม่ | สร้าง issue ทันที |
| `#analyze-github-issue [ref]` | อ่าน issue, comment และลิงก์ที่เกี่ยวข้อง ตรวจโค้ด ดาวน์โหลด attachment และเขียน analysis bundle | เพิ่ม label `status: Analyzed` เมื่อวิเคราะห์เสร็จ |
| `#fix-github-issue [ref]` | แก้โค้ดและรัน build/test ใน lane ปัจจุบัน | ไม่โพสต์ comment หรือปิด issue เอง |
| `#tag-github-issue [ref] [labels...]` | เลือกและเพิ่ม label | แก้ label ทันที |
| `#post-github-comment [ref]` | ร่าง comment ภาษาไทยแล้วโพสต์ใน issue thread | โพสต์ public comment ทันที |
| `#handle-github-issue [ref]` | รวม analyze, fix และ comment ไว้ใน prompt เดียว | อาจเพิ่ม label และโพสต์ comment ตามผลของงาน |
| `#dispatch-github-issue <ref>` | ส่ง issue ไป lane ใหม่ | ไม่แก้ issue โดยตรง แต่เริ่ม workflow แก้โค้ด |

`[ref]` รับได้ทั้ง `owner/repo#123` และ URL ของ issue ถ้าไม่ใส่ ref ระบบจะใช้ working ticket ปัจจุบัน

`#handle-github-issue` เป็น composed prompt ไม่ใช่ transaction หรือ pipeline แยกหลาย turn ตัว resolver จะนำ prompt ของ analyze, fix และ comment มารวมกันก่อนส่งให้ lane เพียงครั้งเดียว Agent จะข้ามขั้น fix เมื่อพบว่า issue ไม่ใช่ bug ที่ต้องแก้ เช่น เป็นคำถาม ซ้ำกับ issue อื่น หรือแก้ไปแล้ว

## สิ่งที่ Analyze เก็บไว้

`#analyze-github-issue` อ่าน issue ด้วย `gh issue view`, ตรวจ linked issue หรือ pull request และดาวน์โหลด resource ที่แนบมากับ body หรือ comment จากนั้นเขียนผลไว้ที่:

```text
.krypton/analyses/<owner>/<repo>/<number>/
```

ไฟล์ที่พบบ่อยคือ `root-cause.md` และ `fix-plan.md` โฟลเดอร์นี้เป็น working knowledge ในเครื่องและอยู่ใน `.gitignore` จึงไม่เข้า commit หรือ pull request เปิดผลย้อนหลังใน browser ได้ด้วย `#analyses`

เมื่อวิเคราะห์เสร็จ prompt กำหนดให้เพิ่ม label `status: Analyzed` ถ้า repository ยังไม่มี label นี้ agent จะสร้างก่อนแล้วค่อยเพิ่มให้ issue ขั้นนี้เขียนข้อมูลบน GitHub ทันที

## การเขียนข้อมูลบน GitHub

ตัว dialog ไม่เรียก GitHub API เพื่อโพสต์ข้อมูลเอง แต่ prompt บอกให้ agent ใช้คำสั่งที่ตรงกับ action เช่น:

```sh
gh issue edit 123 -R owner/repo --add-label "status: Analyzed"
gh issue comment 123 -R owner/repo --body "<comment>"
gh issue create -R owner/repo --title "<title>" --body "<body>"
```

การสร้าง issue, เพิ่ม label และโพสต์ comment มีผลทันทีบน GitHub โดยเฉพาะ comment และ issue ใหม่ที่เผยแพร่ใน public repository จะแก้ย้อนกลับได้ยาก Agent จึงต้องตรวจเนื้อหาให้ครบก่อนรันคำสั่ง และยังอยู่ภายใต้ permission mode ของ lane เช่นเดียวกับเครื่องมืออื่น

การแก้โค้ดอย่างเดียวไม่ทำให้ Krypton ปิด issue, โพสต์ comment หรือเปิด pull request อัตโนมัติ ต้องเลือกคำสั่งที่เขียนกลับ GitHub โดยตรง หรือใช้ `#handle-github-issue` ที่รวมขั้น comment ไว้แล้ว

## ติดตามสถานะงาน

ระหว่างทำงาน lane เรียก MCP tool `issue_progress` โดยระบุ `issue_key` แบบ `owner/repo#123` และ phase ปัจจุบัน:

```text
investigating → fixing → testing → review → pr_opened → done
                                                   ↘ blocked
```

ส่ง `summary` และ `pr_url` เพิ่มได้ Krypton ใช้ `issue_key` หา binding ที่ถูกต้องแทนการเดาจากงานล่าสุดของ lane ถ้ายังไม่มี binding ระบบจะผูก issue กับ lane ที่รายงานให้อัตโนมัติ แต่ถ้า issue ผูกกับ lane อื่นที่ยังทำงานอยู่ ระบบจะปฏิเสธเพื่อไม่ให้สถานะของสองงานปนกัน

binding และสถานะล่าสุดบันทึกลง disk จึงยังเห็นข้อมูลเดิมหลัง restart แม้ lane เดิมจะกลายเป็น `stopped` หน้า Krypton แสดง issue ที่ผูกกับ lane ส่วน browser extension แสดง status card บนหน้า GitHub issue และรับการเปลี่ยนแปลงผ่าน authenticated loopback control API กับ SSE event `issue_status`

status card ใน browser ใช้เพื่อ dispatch และติดตามงาน ไม่ได้เขียน comment หรือ label เอง ส่วน metadata จากหน้า GitHub อ่านจาก DOM ของ session ที่เปิดอยู่ จึงไม่ต้องส่ง GitHub token ให้ content script

## สิ่งที่ต้องเตรียม

- ติดตั้ง GitHub CLI (`gh`) และ login บัญชีที่มีสิทธิ์ใน repository
- เปิด Krypton จาก Git working tree ที่มี remote ชี้ไป repository เป้าหมาย เพื่อให้ `#ticket` หา repo ได้ถูกต้อง
- ตรวจ permission mode ของ lane ก่อน action ที่จะเขียนข้อมูลบน GitHub

ถ้า `gh` หายหรือยังไม่ได้ login:

- `#ticket` เปิดรายการ issue ไม่ได้และจะแสดง `gh issue list failed`
- การ dispatch ยังส่ง URL เข้า lane ได้ในบางเส้นทาง แต่ lane ต้องหาวิธีอ่าน issue เอง
- คำสั่งสร้าง issue, เพิ่ม label หรือโพสต์ comment จะทำไม่สำเร็จจนกว่า agent จะมี GitHub credential ที่ใช้ได้

ปัจจุบัน parser รองรับ issue บน `github.com` เท่านั้น ยังไม่รองรับ GitHub Enterprise host อื่น

## Key relationships

- [ACP harness](component-acp-harness) เป็นเจ้าของ lane, transcript, permission และ issue binding
- [คำสั่ง `#` ในตัวของ harness](concept-built-in-commands) รวม grammar และรายชื่อคำสั่งทั้งหมด
- [MCP tools ในตัวของ harness](concept-built-in-mcp-tools) อธิบายช่องทางที่ lane ใช้ส่ง `issue_progress` กลับมา
- `ActiveWorkTicket` เป็น context กลาง ส่วน `IssueBinding` ระบุว่า lane ใดรับผิดชอบงาน ทั้งสองอย่างแยกจากกัน
- ฝั่ง Rust ทำหน้าที่ route event และเก็บข้อมูล ส่วน frontend เป็น state authority ของ binding และสถานะที่แสดง

## Sources

- [GitHub issue fixing specification](https://github.com/wk-j/krypton/blob/master/docs/178-github-issue-fixing.md)
- [Issue progress auto-bind specification](https://github.com/wk-j/krypton/blob/master/docs/190-issue-progress-auto-bind.md)
- [Composable GitHub issue verbs](https://github.com/wk-j/krypton/blob/master/docs/191-composable-verbs-github-issue-toolset.md)
- [Issue analysis viewer](https://github.com/wk-j/krypton/blob/master/docs/192-issue-analysis-viewer.md)
- [Working ticket picker](https://github.com/wk-j/krypton/blob/master/docs/194-working-ticket-picker.md)
- [Ticket picker actions](https://github.com/wk-j/krypton/blob/master/docs/203-ticket-picker-actions.md)
- [ACP harness issue workflow](https://github.com/wk-j/krypton/blob/master/src/acp/acp-harness-view.ts)
- [GitHub issue prompt builders](https://github.com/wk-j/krypton/blob/master/src/acp/harness-prompts.ts)
- [`issue_progress` MCP tool](https://github.com/wk-j/krypton/blob/master/src-tauri/src/hook_server.rs)
