# 01 — Business process (As-Is / To-Be)

content-reading-web (Reading List, reading.bookchaowalit.com) คือเดโมชั้นหนังสือที่อ่านอย่างเดียว บนรายการตัวอย่าง 4 รายการ (หนังสือ 2 เรียงความ 2) ที่ฝังในโค้ด: ผู้เยี่ยมชมค้นหา กรอง Book/Essay และเปิดอ่านทีละรายการ ไม่มีการเก็บข้อมูลหรือบัญชี; มี MCP endpoint อ่านอย่างเดียวบนรายการเดียวกัน

Last reviewed: 2026-11-28 · commit `57aabed`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  AUTHOR["owner/AI แก้ ITEMS ใน lib/reading.ts"] --> PR["push / PR"]
  PR --> CI["CI: lint, typecheck, tests, build, security scan (ไม่ deploy)"]
  PUSHMAIN["push main"] -.->|"แยกจาก CI (Vercel Git ไม่ผ่าน ci.yml)"| DEPLOY["Vercel Git link deploy push ไป main (ตรวจ 2026-11-28)"]
  VISITOR["ผู้เยี่ยมชม"] --> SHELF["หน้า / (Reader shell)"]
  DEPLOY --> SHELF
  SHELF --> FILTER["ค้นหา q / เปลี่ยนหมวด type (All/Book/Essay): อ่านจาก URL แล้วกรองบนเซิร์ฟเวอร์"]
  FILTER --> HIT{"มีรายการตรง?"}
  HIT -->|yes| LIST["แสดงรายการ (ไม่เปิดรายการแรกให้อัตโนมัติ)"]
  HIT -->|no| EMPTYMSG["Nothing on the shelf matches"]
  LIST -->|"คลิกรายการ"| READ["/read/id: หน้ารายการ แสดงสรุป สถานะ margin note (id ไม่รู้จัก = 404)"]
  SHELF -->|error| SENTRY["Sentry (ถ้ามี DSN; beforeSend ลบ request/user/breadcrumbs/extra, เก็บเฉพาะ contexts ของแพลตฟอร์ม, ตัด ?query/#hash ในข้อความ/ชื่อไฟล์/transaction)"]
  CLIENT["JSON-RPC client แบบกำหนดเอง (curl/สคริปต์)"] --> MCP["POST /api/mcp (MCP บางส่วน: result.items/item ไม่ใช่ content array): get_all, get_by_id, search"]
  MCP -->|"id/tool/method ไม่รู้จัก"| ERR["JSON-RPC error"]
```

Sources: `lib/reading.ts`, `components/reading-views.tsx`, `components/mcp-docs.tsx`, `lib/mcp-tools.ts`, `app/page.tsx`, `app/read/[id]/page.tsx`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

หมายเหตุ: ข้อความสถานะ เช่น "In progress / 24%" เป็นข้อความตัวอย่างคงที่ ไม่ใช่ความคืบหน้าจริง. Vercel Git link ของโปรเจกต์ `bookchaowalit-reading-frontend` deploy push ไป `main` (ตรวจผ่าน Vercel API 2026-11-28; production รันตรงกับ `main` HEAD 8bb82f3 (deploy ผ่าน Vercel Git, ตรวจ 2026-11-28)).

## To-Be

กระบวนการอ่านยังไม่มีเป้าหมายใหม่ ส่วนงาน deploy D9 (ผูก Vercel Git กับรีโปนี้) เสร็จแล้ว ตรวจ 2026-11-28 (`PRODUCT.md` ระบุเฉพาะสิ่งที่ไม่ทำ ไม่มีเป้าหมายใหม่)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | ไม่มี To-Be ของกระบวนการ → owner กำหนดว่าจะเพิ่มการบันทึกการอ่าน/ความคืบหน้าจริง หรือคงเป็นเดโมข้อมูลตัวอย่าง | decide | owner | ไม่มีใน `PRODUCT.md` / `specs/` |
| G2 | push main ไม่ deploy ตามสถานะที่บันทึกใน PRODUCT.md (Vercel Git link ชี้รีโปเก่า) → ตรวจ Git link และเวอร์ชันที่ production รัน แล้วผูก Vercel Git | done | owner | `PRODUCT.md` §Live URL and deploy state (D9); Vercel API 2026-11-28: project `bookchaowalit-reading-frontend` Git link → `bookchaowalit-website/content-reading-web`, production branch `main` |

## Open questions

