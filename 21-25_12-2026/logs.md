# บันทึกการทำงานประจำสัปดาห์ (21–25/12/2026)

## วันจันทร์ 21/12/2026

### [ MGRaaS ]
- ปรับมาตรฐาน API/OpenAPI (`snake_case` สำหรับ Auth & OEE wire contract, เพิ่ม `oee-api-adapter`, ลบ locale key `err_planning_*` ที่ไม่ใช้แล้ว) พร้อมเสริมความปลอดภัย Auth/Proxy/Redis, อัปเกรด Go `1.27.5` และเพิ่ม Dependabot [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(CHANGELOG, git log `dcc3f3cd`)*
- ตรวจสอบสถาปัตยกรรมและจุดอ่อนความปลอดภัยเชิงลึกของระบบ [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(conversation)*

## วันอังคาร 22/12/2026

### [ CPL ]
- ปรับปรุงหน้าโปรโมชั่นค่าคอมมิชชั่นให้ค้นหาสินค้าจาก Description ได้ แก้ตัวเลือก `item-select` ให้ใช้งานได้จริง เพิ่มเงื่อนไขราคาขายขั้นต่ำต่อชิ้น และแก้ปัญหาข้อมูลสลับแถวเมื่อบันทึกหลายรายการ [ตามแผนข้อ 3] `[เสร็จแล้ว]` *(conversation `13029ce9`)*
- ปรับปรุงความเร็วการดึงข้อมูลหน้าหลักระบบค่าคอมมิชชั่น แยกส่วน `request_promotion` ให้ไม่กรอง `ZONE%` และตัดรายการของแถมที่เปิดคู่กัน (`FR-`) ออกจากการคำนวณโปรโมชั่น [ตามแผนข้อ 3] `[เสร็จแล้ว]` *(conversation `2e52acfb`)*

### [ MGRaaS ]
- ปรับมาตรฐาน API/TS strict, เข้ารหัสข้อมูลสำคัญ, ลบโมดูล `planning` (migration `000116`), แก้ `trufflehog` / `integration-ci` / `gosec G118`, และทดสอบ Docker CI parity ครบทุกขั้นตอน [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(CHANGELOG, git log `2b92822d`, `626c4d36`)*
- รวมอัปเดต Dependabot ที่ปลอดภัย 10 PRs, ปรับกฎ Biome `2.6.11` และจัดระเบียบ `.github/dependabot.yml` เพื่อลด PR ซ้ำซ้อน [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(CHANGELOG, git log `b02b4e9c`)*
- เสริมความปลอดภัยรอบด้าน: keyring rotation (`enc:v2:<kid>:`), ป้องกันบอท/AI crawler/tarpit honeypot, sliding-window rate limit, แก้ประเด็น red-team (SSE caps, R2 `ContentLength`, atomic lockout, millisecond revocation, pinned-IP SMTP), บล็อก `/metrics` ใน Caddy และสร้างสคริปต์ `verify_vps_security.sh` [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(CHANGELOG, git log `69183e3b`, `c7552170`, `d0498eb6`)*
- ปรับมาตรฐานฟอนต์ `K2D` ทั้งระบบ (Frontend, inline/static SVGs, PDF reports และอีเมล) [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(CHANGELOG, git log `eae18044`, conversation `e788fd88`)*

## วันพุธ 23/12/2026

### [ CPL ]
- ปรับปรุงรายงานค่าคอมมิชชั่นพนักงานขาย (`report_summary.php`) ให้ส่งออกข้อมูลทั้งปีโดยแยกชีตตามรายบุคคล [ตามแผนข้อ 3] `[เสร็จแล้ว]` *(conversation `2e52acfb`)*
- ปรับเทียบสูตรคำนวณค่าคอมมิชชั่นปี 2026 และ 2027 ต่อเนื่องจากงานโปรโมชั่น/ค่าคอมมิชชั่น [ตามแผนข้อ 3] `[เสร็จแล้ว]` *(conversation `13029ce9`)*

### [ MGRaaS ]
- คืนค่าเริ่มต้นธีมเป็น `light` และภาษาเป็น `en` (migration `000117`), ซิงก์ค่าธีม/ภาษาจากฐานข้อมูลทุกครั้งที่ login และแก้ปัญหา backend dev startup บน Windows (`backend/.air.toml`) [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(CHANGELOG, git log `4ec4be37`, `c6b19048`)*
- เพิ่มหน้าแสดงข้อมูลค่าสัญญาณอุปกรณ์แบบเรียลไทม์ (`AssetIotRawTelemetryPreview`) ใน `AssetIotForm` และสคริปต์อัปเดตธีม/ภาษาเริ่มต้นสำหรับผู้ใช้เดิม [ตามแผนข้อ 1] `[เสร็จแล้ว]` *(CHANGELOG, git log `b53c2bbf`)*

### [ CSR ]
- อัปเกรดแพ็กเกจ/ไลบรารี (`v3.7.64`) ปิดช่องโหว่ความปลอดภัย (เหลือ 0 actionable critical/high), จัดมาตรฐานกฎ/CI (`standards:check`, `gitleaks`, LF line endings) และเสริมความปลอดภัย P0–P2 รวมถึง VPS hardening + สคริปต์ตรวจ read-only [ตามแผนข้อ 4] `[เสร็จแล้ว]` *(CHANGELOG, git log `440c1ff`)*
- ขยายคู่มือการใช้งานพร้อมจับภาพหน้าจอจริงด้วย Playwright (ก่อนลบ `/customers`), แก้หน้า Dashboard วัตถุดิบ, เปลี่ยนภาพคู่มือเป็น `loading="eager"` และทดสอบผ่าน `Dockerfile.ci` ครบ 20/20 ขั้นตอน [ตามแผนข้อ 4] `[เสร็จแล้ว]` *(CHANGELOG, git log `440c1ff`)*
- แก้ไขปัญหา PgBouncer `unsupported startup parameter: statement_timeout` (08P01) ที่บล็อกการเข้าสู่ระบบ, ปรับ Nginx/UFW รองรับ MQTT (`8883/tcp`), สุ่มรหัสผ่าน Redis และสร้าง `.env.example` [ตามแผนข้อ 4] `[เสร็จแล้ว]` *(CHANGELOG, git log `0eba69d`)*

### งานต้นแบบเสริม (Prototype / Standalone)
- จัดทำต้นแบบหน้าจอ `desktop/keynote.html` แบบ kiosk สำหรับหน้าจอ 10 นิ้ว (ฟอนต์ `K2D`, บังคับปิดสถานะ `BREAKDOWN`/`PLANSTOP` ก่อนข้ามเหตุการณ์อื่น และ dialog บังคับเลือกสาเหตุ) [นอกแผน] `[เสร็จแล้ว]` *(conversation `7da456f6`)*

## วันพฤหัสบดี 24/12/2026

### [ CPL ]
- จัดทำหน้าเปรียบเทียบสูตรค่าคอมมิชชั่น 3 ช่วงปี (`2026/1`, `2026/2`, `2027` โดยใช้ `2027` เป็น Base) ครบทั้ง NO Com, Promotion และ Service [ตามแผนข้อ 3] `[เสร็จแล้ว]` *(conversation `13029ce9`)*
- เพิ่มช่องเลือกบริษัทในหน้า `e-device/create` วางคู่กับประเภทให้สอดคล้องกับหน้า view [ตามแผนข้อ 5] `[เสร็จแล้ว]` *(conversation `f6aa3f3e`)*
- จัดทำ Data Dictionary ของฐานข้อมูลหลักภายใน พร้อม route `query/data-dictionary` และปรับปรุง `power_bi_backlog_so.php` เพิ่มเลขใบแจ้งหนี้ (`faknr`) [ตามแผนข้อ 5] `[เสร็จแล้ว]` *(conversation `69b582fc`)*

## วันศุกร์ 25/12/2026

### [ CPL ]
- ปรับสูตร `DeliveryDate` ใน `power_bi_backlog_so.php` ให้ใช้ `orsrg.afldat` และอัปเดตข้อมูลล่าสุด [ตามแผนข้อ 5] `[เสร็จแล้ว]` *(conversation `69b582fc`)*
- ปรับปรุงระบบค้นหาชื่อลูกหนี้ให้ตัดช่องว่างและเครื่องหมาย `.` / `-` โดยรวมเป็นฟังก์ชันกลางครบทั้ง 3 หน้า (`credit/problem.php` และหน้าที่เกี่ยวข้อง) [ตามแผนข้อ 5] `[กำลังทดสอบ]` *(conversation `cbcc818c`)*
- แก้สูตรคำนวณส่วนลด/เรทค่าคอมมิชชั่นสำหรับบิลยอดติดลบคู่กับของแถม (`FR-`) ทั้งหน้าหลักและหน้าโปรโมชั่น เพิ่มคอลัมน์ช่วยกรอง/ตรวจสอบเกณฑ์ และปรับคำสะกดเป็น `คอมมิชชันต่อชิ้น` [ตามแผนข้อ 3] `[เสร็จแล้ว]` *(conversation `faf6c6bc`)*

### [ MGRaaS ]
- แก้ไขผังโรงงานทีวี (`/floorplan/tv`) ให้แสดงเครื่องจักรที่ `branch_id` เป็น `NULL` ครบเท่า `/floorplan`, รองรับสถานีตรวจสอบคุณภาพ (`qc-inspection`) บนผัง/การ์ด/3D label และปรับแสดงยอดบรรจุกล่องเรียงแถวละ 1 ขนาดพร้อมซ่อนรายการศูนย์และกล่องซ้ำซ้อน [ตามแผนข้อ 2] `[เสร็จแล้ว]` *(CHANGELOG, git log `1ce14ce4`)*
- ปรับการ์ดเครื่องจักร/สรุปสถานะ (`US-029`, `US-030`): แสดง `"ไม่มีใบงาน"` และซ่อน `0%` OEE เมื่อไม่มีงาน, นับ Running/Standby และใบงานเปิดจริง, ซ่อนแถบพลังงาน/ต้นทุน/CO₂ บน Package Basic และแก้ On/Off-Peak วันเสาร์-อาทิตย์ทั้ง Drawer และ CSV Export [ตามแผนข้อ 2] `[กำลังทดสอบ]` *(CHANGELOG, git log `ee6305db`, `3a2e84b8`, `4fd9cd8a`, `c02d7931` — ผ่าน `ci:local` แล้ว รอเปิดตรวจหน้าจอจริงด้วยบัญชี Basic)*
