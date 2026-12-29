---
name: weekly-work-report
description: >-
  Generates an end-of-week report (<week-folder>/report.md) following
  templates/weekly-wfh-report.md, structured around the Weekly Work-from-Home Plan
  (WWP) sections. Compares <week-folder>/logs.md against <week-folder>/plan.md to
  track completed vs. pending/blocked items, clearly separates unplanned/extra work,
  and provides next-week carry-over items and workflow recommendations. Use this
  skill when the user says "ทำ report", "สรุปรายงานประจำสัปดาห์", "สร้าง report.md",
  "สรุปงานเทียบ plan", or asks for a weekly WFH report. Do NOT use for creating
  weekly plans (plan.md) or pulling raw daily logs (logs.md).
---

# Weekly Work Report

สรุปผลการดำเนินงานประจำสัปดาห์เป็น `<week-folder>/report.md` ตามโครงสร้าง [weekly-wfh-report.md](../../../templates/weekly-wfh-report.md) ซึ่งออกแบบให้ **สอดคล้องกับหัวข้อทั้ง 5 ข้อของ WWP (`templates/weekly-wfh-plan.md`)** เพื่อเทียบผลลัพธ์จริง (`logs.md`) กับแผนที่วางไว้ (`plan.md`) ได้อย่างโปร่งใส พร้อมแยกงานนอกแผนและข้อเสนอแนะชัดเจน

## บริบทผู้ใช้และรหัสโปรเจกต์

- **บทบาท:** `น้ำ` (Team Manager ทีม `Software`, งานทั้ง **Dev + Manage**)
- **รอบการทำงาน (Cadence):** ปกติทำ `report.md` **วันศุกร์ช่วงบ่าย (ก่อนประชุมสรุปงานประจำสัปดาห์)** จึงควรสรุปให้กระชับ ชัดเจน และพร้อมใช้เปิดประกอบการประชุมทันที
- **รหัสโปรเจกต์ (`[Project]`):** ใช้แท็กมาตรฐานเดียวกันเสมอ
  - `eservice` → `[ CPL ]`
  - `mgraas` / `mgrass` → `[ MGRaaS ]`
  - `smart-project` → `[ CSR ]`
  *(หากเจอโปรเจกต์ใหม่ที่ไม่อยู่ในรายการ ให้ถามผู้ใช้ก่อน ห้ามเดาแท็กเอง)*

## ขั้นตอนการทำงาน (Steps)

### 1. อ่าน Template และเอกสารต้นทางของสัปดาห์นั้น
1. อ่าน `templates/weekly-wfh-report.md` เสมอ เพื่อคงโครงสร้างรายงานล่าสุด
2. อ่าน `<week-folder>/plan.md` (ถ้ามี) เพื่อดึงรายการข้อ `[1]`, `[2]`, ..., Objectives, Deliverables, Expected Outcomes, Dependencies และ Risks มาเป็นตัวตั้งต้นสำหรับเปรียบเทียบ
3. อ่าน `<week-folder>/logs.md` เพื่อใช้เป็น **หลักฐานการทำงานจริงทั้งหมด** ของสัปดาห์นั้น
   - หากยังไม่มี `logs.md` ให้แจ้งผู้ใช้และแนะนำให้รัน `weekly-work-logs` ก่อน (หรือให้ผู้ใช้ส่งสรุปงานจริงเข้ามาแทน ห้ามแต่งเอง)
   - หากสัปดาห์นั้นไม่มี `plan.md` ให้แจ้งในหัวรายงาน (`Reference Plan: ไม่มีแผนตั้งต้น`) และถามผู้ใช้ยืนยันว่าจะจัดทุกรายการไว้ในภาพรวมหรือแจ้งรายการตามแผนแยกมา

### 2. วิเคราะห์เทียบแผน vs. ทำจริง (Plan vs. Actual Reconciliation)
ตรวจสอบทุกข้อใน `plan.md` ทีละข้อ:
- **เสร็จครบ:** มีหลักฐานใน `logs.md` ว่าดำเนินการครบและสถานะ `[เสร็จแล้ว]`
- **บางส่วน:** ดำเนินการไปแล้วบางส่วน แต่ยังไม่ครบตาม Deliverable ในแผน (เช่น ยังอยู่ขั้น `[กำลังทดสอบ]` หรือ `[กำลังดำเนินการ]`)
- **ติดปัญหา / เลื่อน:** ยังไม่เริ่มหรือติด Blocker/Dependency (ระบุสาเหตุจริงจาก `logs.md` หรือถามผู้ใช้หากไม่ปรากฏ)
- **งานนอกแผน (Unplanned / Additional Work):** แยกรายการที่มีแท็ก `[นอกแผน]` หรือไม่ได้ผูกกับข้อใดใน `plan.md` ออกมารวบรวมไว้ใน **หัวข้อ 6** โดยเฉพาะ — ห้ามนำมารวมปนกับงานตามแผน

> **กฎห้ามเดา:** หากสถานะจริงไม่ชัดเจน (เช่น ขึ้นระบบจริงแล้วหรือยัง, ปัญหาแก้จบแล้วหรือยัง, หรือผลกระทบต่อแผนหลัก) ให้หยุดถามผู้ใช้ก่อนสร้างไฟล์ `report.md` ฉบับสมบูรณ์

### 3. เขียนไฟล์ `<week-folder>/report.md`
จัดโครงสร้างตาม `templates/weekly-wfh-report.md` ให้ครบทุกส่วน:
1. **Header** (`Employee`, `Team`, `Team Manager`, `Work Week`, `Requested WFH Dates`, `Reference Plan`, `Source Logs`)
2. **ตาราง Plan vs. Actual Summary** + ตัวเลขสรุปจำนวนข้อตามแผน (`เสร็จครบ / บางส่วน / เลื่อนหรือติดปัญหา`) และจำนวนงานนอกแผน
3. **1. Weekly Objectives (Planned vs. Actual)** — อ้างอิงเลขข้อ `[1]`, `[2]`, ... และระบุชัดเจนว่าบรรลุหรือไม่
4. **2. Planned Deliverables (Actual Status)** — อ้างอิงเลขข้อและหลักฐานจาก `logs.md`
5. **3. Expected Outcomes (Realized Value)** — คุณค่า/ความคืบหน้าที่เกิดขึ้นจริง
6. **4. Dependencies & Support (Actual)** — สิ่งที่รอจริง/ได้รับการสนับสนุนจริง (หรือ `None` เมื่อยืนยันแล้ว)
7. **5. Risks, Issues & Contingencies** — แยก `ปัญหาที่แก้ไขแล้ว` กับ `ปัญหาที่ยังติดค้าง / Blockers` (ถ้ามีความเสี่ยงจากแผนที่เกิดขึ้นจริงให้ระบุเชื่อมโยงด้วย)
8. **6. Unplanned / Additional Work (งานนอกแผนที่ทำเพิ่ม)** — ระบุ `[Project]`, วันที่, รายละเอียด, เหตุผลที่ต้องทำเพิ่ม, สถานะ และผลกระทบต่อแผนหลัก (ถ้าไม่มีใส่ `None`)
9. **7. Next Week Carry-Over & Recommendations** — สรุปงานค้างที่ควรยกไปแผนสัปดาห์หน้า + ข้อเสนอแนะเชิงกระบวนการ/มาตรฐานที่อ้างอิงจากข้อมูลจริงในสัปดาห์นั้น

### 4. ตรวจสอบผลลัพธ์ก่อนส่ง
- ตัวเลขสรุปในตาราง `Plan vs. Actual Summary` ตรงกับจำนวนข้อจริงใน `plan.md` และ `logs.md`
- ทุกรายการอ้างอิงแท็ก `[Project]` และเลขข้อ `[1]`, `[2]`, ... สอดคล้องกันทั้งฉบับ
- งานนอกแผนถูกแยกชัดเจนในหัวข้อ 6 ไม่ปนกับหัวข้อ 2
- ไม่มีข้อมูลใดที่เดาหรือเติมขึ้นเองโดยไม่มีหลักฐานใน `plan.md` / `logs.md` หรือคำยืนยันจากผู้ใช้

## When to Use

- ผู้ใช้ขอ `ทำ report`, `สรุป report.md`, `สรุปงานประจำสัปดาห์เทียบ plan`, หรือ `ทำ weekly WFH report`

## Limitations

- ต้องอาศัยข้อมูลจริงจาก `logs.md` (หรือสรุปงานจริงที่ผู้ใช้ส่งมา) เพื่อยืนยันผลเทียบกับ `plan.md`
- ไม่ใช้แทน `weekly-work-plan` (`plan.md`) หรือ `weekly-work-logs` (`logs.md`)
