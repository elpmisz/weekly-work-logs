# Weekly Work-from-Home Report

**Employee:** น้ำ
**Team:** Software
**Team Manager:** น้ำ
**Work Week:** 21–25/12/2026
**Requested WFH Dates:** -
**Reference Plan:** [plan.md](./plan.md) *(จัดทำย้อนหลังอิงจาก logs.md)*
**Source Logs:** [logs.md](./logs.md)

---

## สรุปภาพรวมเทียบแผน (Plan vs. Actual Summary)

| ข้อใน Plan | หัวข้องาน / [Project] | สถานะ | หมายเหตุ / อ้างอิง |
|---|---|---|---|
| `[1]` | **[ MGRaaS ]** Security, Standards, CI, K2D, Defaults & Telemetry Preview | เสร็จครบ | ดำเนินการครบและผ่านการตรวจสอบตาม `CHANGELOG.md` / `git log` |
| `[2]` | **[ MGRaaS ]** Floorplan TV, QC-inspection, Pack layout, Status/OEE & Basic Energy | บางส่วน | Floorplan/QC/Pack เสร็จแล้ว; `US-029`/`US-030` และ Energy Drawer/CSV ผ่าน `ci:local` แต่รอเปิดตรวจหน้าจอจริงด้วยบัญชี Basic |
| `[3]` | **[ CPL ]** Commission & Promotion Suite (`2026–2027`, export, `FR-`) | เสร็จครบ | แก้ครบทั้งหน้าหลัก หน้าโปรโมชั่น รายงานแยกชีต และหน้าเปรียบเทียบ |
| `[4]` | **[ CSR ]** Release `v3.7.64`, CI/VPS Hardening, Manuals & PgBouncer Fix | เสร็จครบ | ผ่าน `Dockerfile.ci` 20/20 steps และแก้ปัญหา login บน PgBouncer แล้ว |
| `[5]` | **[ CPL ]** Data Dict, Backlog SO, `e-device/create` & Debtor Search | บางส่วน | Data Dict / Backlog SO / `e-device/create` เสร็จแล้ว; ค้นหาลูกหนี้ 3 หน้ายังรอทดสอบบนหน้าเว็บจริง |

- **งานตามแผนทั้งหมด:** 5 ข้อ (เสร็จครบ 3 / บางส่วน 2 / เลื่อนหรือติดปัญหา 0)
- **งานนอกแผนที่ทำเพิ่ม:** 1 รายการ

---

## 1. Weekly Objectives (Planned vs. Actual)

*Did you achieve what you aimed to achieve?*
เปรียบเทียบเป้าหมายจาก `plan.md` กับผลที่ทำได้จริงในสัปดาห์นี้

- `[1], [4]` ยกระดับความปลอดภัย มาตรฐานโค้ด/API/CI ของ [ MGRaaS ] และ [ CSR ] → **บรรลุแล้ว:** ปิดช่องโหว่สำคัญ, ผ่าน `Dockerfile.ci` ทั้ง 2 ระบบ, ปรับฟอนต์ `K2D` และสร้างสคริปต์ตรวจความปลอดภัยบน VPS พร้อมใช้
- `[2]` ปรับปรุงหน้าจอติดตามการผลิต/สถานะเครื่องจักรและมุมมองพลังงานของ [ MGRaaS ] → **บรรลุบางส่วน:** ผังโรงงานทีวี สถานี QC และยอดบรรจุกล่องเรียบร้อยแล้ว ส่วนการ์ด `US-029`/`US-030` และ Energy Drawer/CSV ของ Basic ผ่าน `ci:local` และรอเปิดตรวจด้วยบัญชีจริง
- `[3], [5]` ปรับปรุงระบบค่าคอมมิชชั่น/โปรโมชั่นและเครื่องมือข้อมูลใน [ CPL ] → **บรรลุบางส่วน:** ระบบคอมมิชชั่น/โปรโมชั่น Data Dictionary และ `power_bi_backlog_so.php` เสร็จครบ เหลือการทดสอบค้นหาชื่อลูกหนี้บนหน้าเว็บจริงทั้ง 3 หน้า

## 2. Planned Deliverables (Actual Status)

*What did you complete by the end of the week?*
สรุปสถานะของสิ่งส่งมอบแต่ละข้อจาก `plan.md` พร้อมหลักฐาน/ผลลัพธ์จาก `logs.md`

- `[1]` **[ MGRaaS ]** มาตรฐาน API/OpenAPI (`snake_case`), Dependabot 10 PRs, CI parity, keyring `enc:v2`, anti-bot/tarpit, sliding-window rate limit, Caddy `/metrics`, ฟอนต์ `K2D`, ค่าเริ่มต้น `light`/`en`, แก้ `.air.toml` บน Windows, `AssetIotRawTelemetryPreview` → `[เสร็จแล้ว]` *(git log `dcc3f3cd`..`c6b19048`)*
- `[2]` **[ MGRaaS ]** `/floorplan/tv` + `qc-inspection` + pack breakdown (`1ce14ce4`) เสร็จแล้ว; การ์ด `US-029`/`US-030` และ Basic Energy Drawer/CSV (`ee6305db`, `3a2e84b8`, `4fd9cd8a`, `c02d7931`) → `[กำลังทดสอบ]` *(ยังไม่ได้เปิดหน้าจอจริงด้วยบัญชี Basic)*
- `[3]` **[ CPL ]** ค้นหา Description, แก้ `item-select`, เงื่อนไขราคาขั้นต่ำ, แยก `request_promotion`, ตัด/แก้สูตรยอดติดลบ `FR-`, รายงานพนักงานขายแยกชีตทั้งปี, เปรียบเทียบสูตรปี `2026/1`, `2026/2`, `2027` และปรับคำว่า `คอมมิชชันต่อชิ้น` → `[เสร็จแล้ว]` *(conversations `13029ce9`, `2e52acfb`, `faf6c6bc`)*
- `[4]` **[ CSR ]** `v3.7.64` (deps/security, CI `standards:check`, VPS hardening), คู่มือการใช้งานพร้อมภาพหน้าจอ Playwright, แก้ Dashboard วัตถุดิบ, `Dockerfile.ci` 20/20 steps และแก้ PgBouncer `08P01` + Nginx/UFW MQTT + Redis password → `[เสร็จแล้ว]` *(git log `440c1ff`, `0eba69d`)*
- `[5]` **[ CPL ]** `query/data-dictionary` (ฐานข้อมูลหลักภายใน), `power_bi_backlog_so.php` (`faknr` + `DeliveryDate` จาก `orsrg.afldat`), `e-device/create` (เพิ่มช่องบริษัท) → `[เสร็จแล้ว]`; ค้นหาชื่อลูกหนี้แบบไม่เว้นวรรคครบทั้ง 3 หน้า → `[กำลังทดสอบ]` *(conversations `f6aa3f3e`, `69b582fc`, `cbcc818c`)*

## 3. Expected Outcomes (Realized Value)

*What value or progress did your work create?*
อธิบายผลลัพธ์และคุณค่าที่เกิดขึ้นจริงเทียบกับที่คาดไว้ในแผน

- `[1], [4]` [ MGRaaS ] และ [ CSR ] ลดความเสี่ยงด้านความปลอดภัย (0 actionable critical/high ใน [ CSR ], keyring/anti-bot/rate-limit ใน [ MGRaaS ]) และมี CI/สคริปต์ตรวจ VPS เป็นมาตรฐานเดียวกัน
- `[2]` จอทีวีผังโรงงานแสดงเครื่องจักรครบทุกเครื่อง รองรับข้อมูลสถานี QC บนผัง 3 มิติ และแสดงยอดบรรจุกล่องอ่านง่ายไม่ซ้ำซ้อน
- `[3], [5]` การคำนวณและเปรียบเทียบค่าคอมมิชชั่น/โปรโมชั่นแม่นยำขึ้น ลดปัญหาการคิดเรทผิดจากบิลของแถมติดลบ และมี Data Dictionary กับรายงาน backlog ที่ใช้อ้างอิงได้จริง

## 4. Dependencies & Support (Actual)

*What dependencies affected work or still need support?*
สรุปสิ่งที่ต้องรอ/ได้รับการสนับสนุนจริง (รวมสิ่งที่ยังติดรออยู่เพื่อติดตามต่อ)

- **การทดสอบยืนยันด้วยบัญชีจริง:** รอเปิดตรวจหน้าจอจริงด้วยบัญชี Basic สำหรับ [ MGRaaS ] (`US-029`, `US-030`, Energy Drawer/CSV) `[2]` และทดสอบค้นหาชื่อลูกหนี้บนหน้าเว็บจริงทั้ง 3 หน้าของ [ CPL ] `[5]`
- **การดำเนินการบนเซิร์ฟเวอร์จริง (Ops/VPS):** ชุดสคริปต์ตรวจสอบ/ตั้งค่าความปลอดภัย (`verify_vps_security.sh`, `vps-security-checklist.sh`) พร้อมแล้วสำหรับตรวจสอบบน VPS จริง `[1], [4]`

## 5. Risks, Issues & Contingencies

*What affected delivery, and how was it handled?*
สรุปความเสี่ยงจากแผนที่เกิดขึ้นจริง ปัญหาที่พบระหว่างสัปดาห์ และการรับมือ

**ปัญหาที่แก้ไขแล้ว**
- **[ MGRaaS ]:** `backend/.air.toml` ทำให้ backend ไม่รันบน Windows, CI `trufflehog`/`integration-ci`/`gosec G118` ล้มเหลว, `/floorplan/tv` ตกเครื่องที่ `branch_id` เป็น `NULL`, สถานี `qc-inspection` ไม่ขึ้นยอดบนผัง และค่า `theme`/`language` ถูก browser override หลัง login → แก้ไขต้นเหตุและตรวจสอบผ่าน CI/unit/integration test ครบแล้ว `[1], [2]`
- **[ CPL ]:** `item-select` ในหน้าโปรโมชั่นใช้ไม่ได้, บันทึกหลายรายการแล้วข้อมูลสลับแถว, ยอดติดลบของแถม (`FR-`) ทำให้คำนวณส่วนลด/เรทผิด และ `DeliveryDate` ใช้ฟิลด์ไม่ตรง → แก้ไขสูตรและลำดับบันทึกให้ถูกต้อง `[3], [5]`
- **[ CSR ]:** PgBouncer ส่ง error `unsupported startup parameter: statement_timeout` (`08P01`) บล็อกการ login และหน้า Dashboard วัตถุดิบผิดพลาด/ภาพคู่มือไม่โหลดครบ → ตัด `statement_timeout` เมื่อต่อ PgBouncer, แก้ service/UI และเปลี่ยนภาพคู่มือเป็น `loading="eager"` `[4]`

**ปัญหาที่ยังติดค้าง / ความเสี่ยงที่ต้องติดตามต่อ (Blockers)**
- **[ MGRaaS ]:** รายการ `US-029`, `US-030` และ Energy Drawer/CSV ของ Basic ผ่าน `ci:local` แล้ว แต่ยังไม่ได้เปิดหน้าจอจริงด้วยบัญชี Basic `[2]`
- **[ CPL ]:** งานค้นหาชื่อลูกหนี้แบบตัดช่องว่างและ `.` / `-` ครบทั้ง 3 หน้ายังรอทดสอบบนหน้าเว็บจริง `[5]`
- **[ MGRaaS ] & [ CSR ]:** ติดตามผลการตรวจสอบความปลอดภัยบน VPS จริงด้วยสคริปต์ที่เตรียมไว้ `[1], [4]`

## 6. Unplanned / Additional Work (งานนอกแผนที่ทำเพิ่ม)

*What work was done beyond the original weekly plan?*
แยกแสดงงานที่ไม่ได้อยู่ใน `plan.md` ให้ชัดเจน (เช่น งานแทรก, งานด่วน, แก้บั๊ก, MA, หรือคำขอเพิ่มเติม)

- **งานต้นแบบเสริม (Prototype)** *(วันที่ 23/12/2026)*: จัดทำหน้าจอต้นแบบ `desktop/keynote.html` แบบ kiosk สำหรับหน้าจอ 10 นิ้ว (ฟอนต์ `K2D`, บังคับปิดสถานะ `BREAKDOWN`/`PLANSTOP` ก่อนเปลี่ยนเหตุการณ์อื่น และ dialog บังคับเลือกสาเหตุ) `[เสร็จแล้ว]` *(ผลกระทบต่อแผนหลัก: ไม่กระทบ — และต่อยอดเป็นโจทย์ปรับคำศัพท์หน้า `Machine-Kiosk` กับ `Keynote` ในแผนสัปดาห์ถัดไป)*

## 7. Next Week Carry-Over & Recommendations

*What moves to next week, and what can be improved?*
รายการงานต่อเนื่อง/งานค้างที่ควรนำไปพิจารณาในแผนสัปดาห์ถัดไป พร้อมข้อเสนอแนะเชิงการทำงาน

- **งานต่อเนื่องสำหรับสัปดาห์ถัดไป:**
  - เปิดทดสอบหน้าจอจริงด้วยบัญชี Basic บน [ MGRaaS ] (`US-029`, `US-030`, Energy Drawer/CSV) `[2]`
  - ทดสอบและยืนยันการค้นหาชื่อลูกหนี้แบบไม่เว้นวรรคบนหน้าเว็บจริงทั้ง 3 หน้าของ [ CPL ] `[5]`
  - ตรวจสอบความปลอดภัยบนเซิร์ฟเวอร์จริงด้วยสคริปต์ของ [ MGRaaS ] และ [ CSR ] `[1], [4]`
- **ข้อเสนอแนะเพิ่มเติม:**
  - สำหรับ [ CPL ] ซึ่งยังไม่มี `.git` และ `CHANGELOG.md` ที่ root ควรพิจารณานำไฟล์บันทึกการแก้ไขมาตรฐานมาใช้ เพื่อให้ดึง log ได้ครบถ้วนโดยไม่ต้องพึ่งพาประวัติ conversation อย่างเดียว
  - รักษามาตรฐานการแยกงาน `[นอกแผน]` ตั้งแต่ตอนลง `logs.md` (เช่น งานต้นแบบ `keynote.html`) จะช่วยให้ติดตามโหลดงานแทรกจริงในแต่ละสัปดาห์ได้ชัดเจนขึ้น

---
