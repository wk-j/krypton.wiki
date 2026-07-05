<!-- okf
type: components
title: การติดตามการใช้งาน LLM provider
description: ระบบดึงโควตา/เครดิตของแต่ละ LLM provider และการนับ token/ค่าใช้จ่ายต่อ session ของ ACP agent
resource: src-tauri/src/usage.rs
tags: [usage, quota, credit, token, claude, codex, copilot, cursor, oauth, fable]
timestamp: 2026-07-05T00:00:00+07:00
-->

# การติดตามการใช้งาน LLM provider

## Summary

Krypton ติดตามการใช้งาน LLM ด้วย **สองระบบที่แยกจากกันโดยสิ้นเชิง** อย่าสับสนกัน:

1. **โควตา/เครดิตระดับบัญชี (subscription usage)** — ดึงโควตาของบัญชี provider แต่ละเจ้า (หน้าต่าง 5 ชั่วโมง / รายสัปดาห์, ยอดใช้จ่าย, เพดาน request) มาแสดงเป็นเกจและชิปบอกเปอร์เซ็นต์ที่ใช้ไป
2. **token/ค่าใช้จ่ายต่อ session** — นับ token และค่าใช้จ่ายแบบสดของบทสนทนา ACP agent หนึ่ง ๆ ที่กำลังรัน จากอีเวนต์ `usage_update` ของ ACP

ทั้งสองระบบ **ไม่มี config ให้ผู้ใช้ตั้งค่า** — provider ตรวจจับจากไฟล์ credential ของ CLI ที่มีอยู่แล้วโดยอัตโนมัติ ส่วนรอบการ poll และเกณฑ์สีเป็นค่าคงที่ในโค้ด

## ระบบที่ 1 — โควตา/เครดิตระดับบัญชี

### Backend — `src-tauri/src/usage.rs`

เป็น poller อ่านอย่างเดียว แต่ละ provider มีคำสั่ง `#[tauri::command] async fn usage_fetch_<provider>()` ลงทะเบียนใน `lib.rs`:

- **Claude / Anthropic** (`usage_fetch_claude`) — GET `https://api.anthropic.com/api/oauth/usage` ด้วย OAuth token ที่โหลดจาก `~/.claude/.credentials.json` (มี fallback ไป macOS Keychain) header ต้องมี `User-Agent: claude-code/2.0` ไม่งั้นโดน rate-limit หนัก ถ้า scope ไม่มี `user:profile` หรือ token หมดอายุจะข้ามการยิงเน็ตแล้วคืน sentinel แทน
- **Codex (OpenAI/ChatGPT)** (`usage_fetch_codex`) — **ไม่ยิงเน็ต** อ่านไฟล์ rollout JSONL ล่าสุดใต้ `~/.codex/sessions` แล้วดึงอีเวนต์ `token_count` ที่มี `rate_limits` ล่าสุด (หน้าต่าง primary/secondary)
- **GitHub Copilot** (`usage_fetch_copilot`) — token จาก `~/.config/github-copilot/apps.json`/`hosts.json` GET `https://api.github.com/copilot_internal/user` อ่าน `quota_snapshots` (premium interactions / chat / completions)
- **Cursor** (`usage_fetch_cursor`) — JWT จาก macOS Keychain POST ไป Dashboard RPC ของ `api2.cursor.sh` อ่านยอดใช้จ่ายในรอบบิล (สเปก 152 ย้ายมาจาก endpoint นับ request แบบเดิม)

**cache และการรับมือ rate-limit:** ฝั่ง Claude มี in-memory cache (TTL 180 วินาที) และ disk cache ที่ `<cache_dir>/krypton/claude-usage.json` โดย key เป็น fingerprint ของ token (**ไม่เคยเขียน token ลงดิสก์**) เมื่อเจอ HTTP 429 จะตั้ง throttle ตาม `Retry-After` (สูงสุด 1 ชั่วโมง) แล้วส่ง sentinel `rate-limited:<epochMs>` ให้ frontend นับถอยหลัง Copilot/Cursor มี cache ของตัวเองเช่นกัน ข้อความ error เป็นค่าคงที่เท่านั้น (`not-connected`, `token-expired`, `usage-scope-missing`, `network-error`, `unexpected-response`, `http-<code>`, `no-recent-data`) ไม่เคยส่ง body ดิบของ HTTP ออกไป

### Frontend

- **store — `src/usage-store.ts`** — สะท้อน type ของ backend ทุกตัวเป็น TS interface `usageStore` (singleton) เปิด poll ต่อ provider (claude/copilot/cursor รอบ 180 วินาที, codex 60 วินาที) ผ่าน `invoke('usage_fetch_<provider>')` มีการกันยิงซ้ำ (de-dup) ฟังก์ชัน `summarizeUsage()` ย่อ payload เป็น `quotas` (label + เปอร์เซ็นต์ที่ใช้) พร้อม `mostConstrained` และสถานะความสด (`loading`/`live`/`stale`/`off`)
- **หน้ารายละเอียด — `src/usage-view.ts`** (`UsageContentView`) — วิดเจ็ตหนึ่งอันต่อ provider บน grid แสดงเกจ (สีเตือนที่ ≥80%, วิกฤตที่ ≥95%) มี tick ทุก 1 วินาทีเพื่ออัปเดตนับถอยหลัง/อายุข้อมูล คีย์: `r` รีเฟรช, `j/k` เลื่อน, `q`/Esc ปิด เปิดหน้าได้จาก leader key **`$`** หรือ command palette (`usage.open`)
- **ชิปเครดิตบนขอบหน้าต่าง (สเปก 153)** — `compositor.ts` แสดง `summary.quotas` เป็นชิป `<label> <pct>%` บน footer ของหน้าต่าง โดย provider ที่แสดงมาจาก `getUsageProviders()` ของ content view ที่โฟกัสอยู่ (ACP harness/view map จาก backend ของ lane ที่ active)

## ฟีเจอร์ Fable weekly meter (สเปก 187)

payload จาก `/api/oauth/usage` ของ Anthropic เพิ่ม array `limits` ขึ้นมาข้าง ๆ หน้าต่างแบบเดิม โดย **Fable โผล่เฉพาะใน array นี้เท่านั้น** ในรูป `{ kind: "weekly_scoped", scope.model.display_name: "Fable", percent, resets_at, … }` ไม่เคยเป็น field ระดับบนสุด

โค้ดจึง parse array นี้เป็นรายการหน้าต่างรายสัปดาห์แบบผูกกับ model (generic) แล้ว render เกจ/ชิปเพิ่มหนึ่งอันต่อ entry ทำให้ bucket ใหม่ ๆ ในอนาคตโผล่เองโดยไม่ต้องแก้โค้ด:

- parser `scoped_windows_from(limits)` ใน `usage.rs` เก็บเฉพาะ entry ที่ `kind == "weekly_scoped"` และมีชื่อ model ข้าม `session`/`weekly_all`/entry ที่ไม่มี model
- ถ้ามี scoped entry ของ model ไหน จะตัดหน้าต่างระดับบนสุดตัวเดิม (`seven_day_opus`/`seven_day_sonnet`) ของ model นั้นออก กันการ render ซ้ำระหว่างช่วงที่ API กำลังเปลี่ยน
- ฝั่ง frontend: `summarizeUsage` วน `weeklyScoped` เพิ่มเป็น quota, `renderClaude` แสดงเป็นเกจ `week · <name>`
- **ไม่มี IPC command ใหม่ ไม่มี config ใหม่** — payload ของ `usage_fetch_claude` เดิมแค่มี array `weeklyScoped` เพิ่มมา แล้วไหลผ่านกลไก poll/cache/ชิปเดิมทั้งหมด

## ระบบที่ 2 — token/ค่าใช้จ่ายต่อ session

แยกจากระบบโควตา ใช้ติดตาม token/ค่าใช้จ่ายของ turn เดียวใน ACP agent ที่กำลังรัน

- type `UsageInfo` ที่ `src/acp/types.ts` — `used`, `size` (context window), `cost`, input/output/cached tokens
- แหล่งข้อมูล: อีเวนต์ `session/update` แบบ `kind: "usage_update"` parse ใน `src/acp/client.ts` แล้ว emit เป็นอีเวนต์ `usage`
- แสดงผลใน `acp-view.ts` (`renderUsage`) เป็น `used / size · pct%`, `↑input ↓output` และค่าใช้จ่าย

## Key relationships

```
แหล่งข้อมูล                              Backend (usage.rs)         IPC                        Frontend
Claude: api.anthropic.com/oauth/usage    usage_fetch_claude         invoke("usage_fetch_*")    usageStore → summarizeUsage
  (+ parse limits[] → Fable weekly)                                                             → UsageContentView (เกจ)
Codex: ~/.codex/sessions/*.jsonl         usage_fetch_codex                                     → ชิปเครดิตบนขอบหน้าต่าง
Copilot: api.github.com/copilot_...       usage_fetch_copilot        (poll 60/180s)
Cursor: api2.cursor.sh Dashboard RPC     usage_fetch_cursor         (cache + 429 backoff)
```

- ระบบที่ 1 เป็นส่วนหนึ่งของ [Rust backend](component-rust-backend) และแสดงผลผ่านขอบหน้าต่างของ [Compositor และระบบ input](component-compositor-and-input)
- ระบบที่ 2 เป็นส่วนหนึ่งของ [ACP harness](component-acp-harness)
- อย่าสับสนกับ per-lane CPU/RSS resource sampling บน dashboard (สเปก 169/91) ซึ่งเป็นคนละระบบ ไม่เกี่ยวกับโควตา LLM

## Sources

- `src-tauri/src/usage.rs` — poller, parser, cache, และ tests (เช่น `parses_weekly_scoped_limits`)
- `src/usage-store.ts`, `src/usage-view.ts`, `src/usage-store.test.ts`
- `src/acp/types.ts`, `src/acp/client.ts`, `src/acp/acp-view.ts` — ระบบที่ 2
- `docs/187-claude-fable-weekly-usage.md` — สเปก Fable weekly meter (หลัก)
- `docs/151-subscription-usage-view.md`, `docs/152-cursor-real-usage.md`, `docs/153-window-ai-credit-status.md`, `docs/45-agent-context-window.md`
