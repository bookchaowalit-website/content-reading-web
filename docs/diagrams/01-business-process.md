# 01 — Business process (As-Is / To-Be)

content-reading-web (Reading List, reading.bookchaowalit.com) คือเดโมชั้นหนังสือที่อ่านอย่างเดียว บนรายการตัวอย่าง 4 รายการ (หนังสือ 2 เรียงความ 2) ที่ฝังในโค้ด: ผู้เยี่ยมชมค้นหา กรอง Book/Essay และเปิดอ่านทีละรายการ ไม่มีการเก็บข้อมูลหรือบัญชี; มี MCP endpoint อ่านอย่างเดียวบนรายการเดียวกัน

Last reviewed: 2026-11-28 · commit `57aabed`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  AUTHOR["owner/AI แก้ ITEMS ใน lib/reading.ts"] --> CI["CI: lint, typecheck, tests, build, security scan"]
  CI --> DEPLOY["Vercel production (CLI; push main ไม่ deploy [ต้องยืนยัน])"]
  VISITOR["ผู้เยี่ยมชม"] --> SHELF["หน้า / (Reader shell)"]
  DEPLOY --> SHELF
  SHELF --> FILTER["ค้นหา title/summary/category + กรอง All/Book/Essay (ในเบราว์เซอร์)"]
  FILTER --> SEL{"รายการที่เลือกยังมองเห็น?"}
  SEL -->|no| FIRST["เปิดรายการแรกที่มองเห็น (หรือรายการแรกทั้งหมด)"]
  SEL -->|yes| ITEM["แสดงสรุป สถานะ และ margin note"]
  FIRST --> ITEM
  SHELF --> READ["/read/id: หน้ารายการ (id ไม่รู้จัก = 404)"]
  SHELF -->|error| SENTRY["Sentry (ถ้ามี DSN, ตัดข้อมูลส่วนตัว)"]
  CLIENT["MCP client"] --> MCP["POST /api/mcp: get_all, get_by_id, search"]
  MCP -->|"id/tool/method ไม่รู้จัก"| ERR["JSON-RPC error"]
```

Sources: `lib/reading.ts`, `lib/mcp-tools.ts`, `app/page.tsx`, `app/read/[id]/page.tsx`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

หมายเหตุ: ข้อความสถานะ เช่น "In progress / 24%" เป็นข้อความตัวอย่างคงที่ ไม่ใช่ความคืบหน้าจริง. `PRODUCT.md` ระบุว่า Vercel Git link ชี้รีโปเก่า ไม่ deploy จาก push main (live ล่าสุด 2026-10-08): สถานะปัจจุบัน [ต้องยืนยัน].

## To-Be

ไม่มี To-Be ที่เขียนไว้ (`PRODUCT.md` ระบุเฉพาะสิ่งที่ไม่ทำ ไม่มีเป้าหมายใหม่)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | ไม่มี To-Be ของกระบวนการ → owner กำหนดว่าจะเพิ่มการบันทึกการอ่าน/ความคืบหน้าจริง หรือคงเป็นเดโมข้อมูลตัวอย่าง | decide | owner | ไม่มีใน `PRODUCT.md` / `specs/` |
| G2 | push main ไม่ deploy (Vercel Git link ชี้รีโปเก่า) → ผูก Vercel Git | decide | owner | `PRODUCT.md` §Live URL and deploy state (D9) |

## Open questions

- Production รัน commit ล่าสุดของ main หรือไม่
