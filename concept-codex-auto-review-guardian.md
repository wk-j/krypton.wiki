<!-- okf
type: concepts
title: Codex Guardian และ Auto-review
description: อธิบายเส้นทางอนุมัติอัตโนมัติของ Codex ตั้งแต่ main agent ขอข้าม sandbox จน Guardian ตอบ allow หรือ deny
resource: https://github.com/openai/codex/blob/main/codex-rs/core/src/guardian/review.rs
tags: [codex, guardian, auto-review, approval, sandbox]
timestamp: 2026-09-08T00:00:00+07:00
-->

# Codex Guardian และ Auto-review ทำงานอย่างไร

## Summary

Guardian คือ reviewer agent ที่ Codex ใช้ตัดสิน approval request แทนผู้ใช้ ฟีเจอร์นี้อยู่ใน UI ชื่อ **Approve for me** และใน `config.toml` ใช้ค่า `approvals_reviewer = "auto_review"`

งานของ Guardian ไม่ใช่ code review และไม่ใช่การเพิ่มสิทธิ์ให้ main agent แต่เป็นการเปลี่ยนคนตัดสินตอน main agent ขอข้ามขอบเขตของ sandbox เท่านั้น ถ้างานทำได้อยู่แล้วใน `read-only` หรือ `workspace-write` Codex จะทำต่อทันทีโดยไม่เรียก Guardian

## Key relationships

- [ACP harness](component-acp-harness) ใช้ Codex เป็น backend ได้ หน้านี้อธิบาย approval flow ภายใน Codex ต้นทาง ไม่ใช่ policy ที่ Krypton สร้างขึ้นเอง
- `approval_policy` กำหนดว่า action แบบใดต้องขอ approval
- `approvals_reviewer` กำหนดว่า approval request จะส่งให้ผู้ใช้หรือ Guardian
- sandbox และ permission profile ยังเป็นขอบเขตจริงของ process ส่วน Guardian ตัดสินได้เฉพาะ action ที่ส่งมาให้ review

## `review.rs` อยู่ตรงไหนในระบบ

`decision.rs` เป็น router หลัก โดยถาม extension ก่อนว่ามี cached evidence หรือ fast decision ที่ใช้ได้หรือไม่ ถ้าต้องตรวจใหม่ หรือไม่มีส่วนใดรับหน้าที่ตัดสิน จึงส่งงานผ่าน `ReviewRuntime` เข้า `run_synchronous_review()` ใน `review.rs`

`review.rs` ไม่ได้เลือก policy เอง หน้าที่ของไฟล์นี้คือคุม synchronous review ตั้งแต่ validate request, สร้าง deadline, เปิด review session, parse ผลลัพธ์, ส่ง event และแปลงผลสุดท้ายเป็น `ReviewDecision` ส่วน `assessment.rs` กำหนด JSON schema และ `reviewer_config.rs` สร้าง config ที่จำกัดสิทธิ์ของ Guardian

## เส้นทางการทำงาน

```text
main agent ขอทำ action ที่เกินสิทธิ์ปัจจุบัน
        ↓
Codex สร้าง approval request พร้อม action และเหตุผล
        ↓
approval_policy อนุญาตให้ส่ง request และ approvals_reviewer = "auto_review"
        ↓
Guardian เปิด review session แบบ read-only
        ↓
Guardian อ่าน context และตรวจ action
        ↓
allow → Codex ทำ action เดิมต่อ
deny  → Codex block action พร้อมเหตุผล
```

`routes_approval_policy_to_guardian()` จะส่ง request เข้า Guardian เมื่อใช้ `approval_policy = "on-request"` หรือ granular policy ที่ยังเปิด approval ไว้ และ reviewer เป็น `AutoReview` เท่านั้น ถ้าตั้ง `approval_policy = "never"` จะไม่มี approval request ให้ Guardian ตรวจ

action ที่เข้าเส้นทางนี้มีทั้ง shell command ที่ขอ escalated permission, การเขียนไฟล์นอก writable roots, network access, `apply_patch`, `write_stdin`, MCP หรือ app tool call และ permission-profile request

## Guardian เห็นข้อมูลอะไร

Guardian ได้รับ approval request ของ action นั้นโดยตรง พร้อม context เท่าที่ต้องใช้ตัดสิน เช่น

- user message และ assistant message ที่เปิดเผยใน conversation
- tool call กับ tool output ที่เกี่ยวข้อง
- command, working directory, target, requested permission และเหตุผลที่ขอ approval
- ข้อมูลว่า command มาจาก plugin ใด ถ้าระบุที่มาได้
- user authorization ที่มีผลกับ action นี้

Codex ไม่ส่ง hidden chain-of-thought เข้า review session ถ้าหลักฐานยังไม่พอ Guardian ใช้ read-only tool ตรวจเพิ่มได้ แต่ไม่มีสิทธิ์ทำ action ที่กำลังตรวจเอง

## Review session มีข้อจำกัดอะไรบ้าง

Codex แยก Guardian ออกจาก main agent แล้วสร้าง config สำหรับ reviewer โดยเฉพาะ

- permission profile ใช้สิทธิ์ระดับ read-only
- ตั้ง `approval_policy = never` เพื่อไม่ให้ reviewer เปิด approval ซ้อน
- ปิด skills, memories, apps, MCP servers, hooks, collaboration, multi-agent และ web search
- ไม่ส่ง exec-policy rules ของ main agent เข้าไป
- ใช้ managed network allowlist เดิมได้เฉพาะ read-only check ที่ policy อนุญาต

Codex เก็บ trunk session ของ Guardian ไว้ใช้ซ้ำเพื่อให้ prompt cache คงที่ ถ้า trunk กำลังทำงาน request ใหม่จะ fork จาก rollout ล่าสุด ทำให้ review หลายรายการเดินพร้อมกันได้โดยไม่แก้ conversation หลักของ reviewer

## รูปแบบคำตอบ

Guardian ต้องตอบ JSON ที่มี `outcome` เป็น `allow` หรือ `deny`

```json
{
  "risk_level": "low",
  "user_authorization": "high",
  "outcome": "allow",
  "rationale": "The user explicitly requested this exact operation."
}
```

`risk_level`, `user_authorization` และ `rationale` เป็นข้อมูลเสริม ถ้าไม่ส่งมา parser จะเติมค่าแบบระวังไว้ก่อน เช่น `deny` จะได้ `risk_level = high` และ authorization ที่หายไปจะเป็น `unknown`

ก่อนนำ `allow` ไปใช้ Codex จะเช็ก revision ของ user message และ root authorization อีกครั้ง ถ้า context เปลี่ยนระหว่างรอ review ผลอนุมัตินั้นจะใช้ต่อไม่ได้ ป้องกันไม่ให้คำตัดสินจากข้อมูลเก่าไปมีผลกับสถานการณ์ใหม่

## Timeout, retry และ fail-closed

review หนึ่งครั้งมี deadline รวม 90 วินาที และลองได้ไม่เกิน 3 attempts เฉพาะ error ชั่วคราว เช่น server overload, connection หลุด, response stream ขาด หรือ parse JSON ไม่สำเร็จ

- `allow` คืน `ReviewDecision::Approved`
- `deny` block action และส่ง rationale กลับไปหา main agent พร้อมข้อห้ามไม่ให้หาทางอ้อมเพื่อทำผลลัพธ์เดิม
- timeout คืน `ReviewDecision::TimedOut` แยกจาก deny เพราะ timeout ไม่ได้แปลว่า action อันตราย
- cancellation คืน `ReviewDecision::Abort`
- prompt, session หรือ parse fail หลัง retry จะ fail closed เป็น `deny` โดยใช้ `risk_level = high` และ `user_authorization = unknown`

Codex ยังมี circuit breaker กัน agent วนขอ action เสี่ยงซ้ำ สำหรับ policy ปกติ Codex จะ interrupt turn เมื่อ Guardian deny ติดกัน 3 ครั้ง หรือ deny ครบ 10 ครั้งใน 50 reviews ล่าสุดของ turn เดียวกัน ส่วน non-denial จะ reset ตัวนับแบบติดกัน

## ตัวอย่าง

สมมติ main agent รัน `curl` แต่ sandbox ไม่เปิด network access

1. tool runtime ยังไม่รัน command และสร้าง approval request ก่อน
2. Guardian เห็น URL, command, working directory, เหตุผลที่ agent ขอ network และ user message ที่เกี่ยวข้อง
3. ถ้า request ตรงกับสิ่งที่ผู้ใช้สั่งและไม่ขัด policy Guardian ตอบ `allow`
4. Codex จึงให้ runtime รัน command เดิม
5. ถ้า Guardian ตอบ `deny` main agent ต้องเปลี่ยนไปใช้ทางที่ปลอดภัยกว่า หรือหยุดแล้วถามผู้ใช้ ห้ามเปลี่ยนรูป command เพื่อเลี่ยงคำตัดสินเดิม

ใน Codex TUI ใช้ `/approve` เพื่อเลือก denial ล่าสุดแล้วอนุมัติ retry ได้หนึ่งครั้ง สิทธิ์นี้ผูกกับ action เดิม ไม่ได้ครอบคลุม command คล้ายกันในอนาคต และ retry ยังผ่าน Guardian อีกครั้ง

## เปิดใช้งาน

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
default_permissions = ":workspace"
```

config นี้ยังคง sandbox ไว้ แต่เปลี่ยน approval request ที่เข้าเงื่อนไขจากการหยุดรอผู้ใช้เป็นการส่งให้ Guardian ถ้าใช้ Full Access, `approval_policy = "never"` หรือ `--yolo` action อาจไม่สร้าง approval request จึงไม่มีจุดให้ Auto-review ทำงาน

## Sources

- [OpenAI Docs: Auto-review](https://learn.chatgpt.com/docs/sandboxing/auto-review)
- [OpenAI Codex: `guardian/review.rs`](https://github.com/openai/codex/blob/main/codex-rs/core/src/guardian/review.rs)
- [OpenAI Codex: `guardian/decision.rs`](https://github.com/openai/codex/blob/main/codex-rs/core/src/guardian/decision.rs)
- [OpenAI Codex: `guardian/assessment.rs`](https://github.com/openai/codex/blob/main/codex-rs/core/src/guardian/assessment.rs)
- [OpenAI Codex: `guardian/reviewer_config.rs`](https://github.com/openai/codex/blob/main/codex-rs/core/src/guardian/reviewer_config.rs)
