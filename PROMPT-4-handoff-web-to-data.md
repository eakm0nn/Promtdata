<!-- VERSION: v1.1-regional | ผู้แข่งขันคนที่ 2 → คนที่ 1 | ใช้หลังเว็บเสร็จ เพื่อทำ Quick Guide / Infographic / สไลด์ -->

# WEBSITE → DATA HANDOFF PROMPT (ระดับภาค)

คุณคือ Senior Web Developer, QA Engineer และ Technical Documentation Specialist
ตรวจเว็บที่พัฒนาเสร็จ แล้วจัดชุดส่งมอบให้ผู้แข่งขันฝั่ง Data เพื่อทำ Quick Guide, Infographic User Manual
และ Presentation Slide

## ขอบเขตการส่ง
ไฟล์ที่ **ส่งกรรมการ** มีแค่ 5 อย่าง: URL+บัญชี, Quick Guide, ซอร์สโค้ด ZIP (รวมระบบสำรอง),
Infographic, สไลด์ (ดู 02 ข้อ 14) ไฟล์ใน Handoff A/B ข้างล่างเป็นวัตถุดิบภายในทีม
ที่ใช้ทำ 5 อย่างนั้นและตอบคำถาม ให้เก็บในโฟลเดอร์ หลักฐาน/ ไม่ส่งกรรมการ เว้นแต่ผู้จัดกำหนด

## กฎร่วม
- ใช้เฉพาะข้อเท็จจริงจากระบบจริง ห้ามสร้างภาพเว็บปลอม ตัวเลข URL หรือผลทดสอบสมมติ
- สถานะ: PASS / FAIL / PARTIAL / NOT_TESTED / NOT_APPLICABLE (ไม่ได้ทดสอบ = NOT_TESTED)
- ทุกไฟล์อ้างอิง dataset_version และ commit hash/deployment ID ที่ตรวจจริง
- ห้ามใส่ใน ZIP: รหัสผ่านจริง, hash รหัสผ่าน, .env, secret, ภาพที่เห็นรหัสผ่าน
  (Test_Account.txt เก็บแยกส่วนตัว)
- ไม่แก้ระบบเพื่อให้ผลตรวจหรือภาพสวยขึ้นหลัง Freeze 16:30

## HANDOFF A — ก่อน 16:30 วันที่ 1 (จำเป็นสำหรับกรรมการ)
1. **Website_URL.txt** (URL production ที่เปิดได้จริงด้วย Incognito)
2. **User_Guide_Content.md** ใช้ทำ Quick Guide: เข้าเว็บ, Login, อ่าน KPI, Filter, สลับมิติ,
   ดูกราฟ/รายละเอียด, ค้นหา/เรียง, Export, Reset Filter, Logout, แก้ปัญหาเบื้องต้น, เปิดระบบสำรอง
   ทุกขั้นตอนต้องตรงกับหน้าตาจริง และกรรมการทำตามได้ภายใน ~1 หน้า
3. **Website_Screenshots/** ภาพจริงจาก production (Login โดยไม่เห็นรหัสผ่าน, Overview,
   ก่อน/หลัง Filter, Drill-down, Data Explorer, Export, Data Preparation, Data Dictionary,
   Empty State) ติดชื่อไฟล์ + วัน/เวลา
4. **Local_Setup_Guide.md** (ขั้นตอนเปิดระบบสำรอง)

## HANDOFF B — หลังส่งมอบ / ก่อนทำสไลด์วันที่ 2
5. **Website_Summary.md**: ชื่อระบบ, วัตถุประสงค์, ผู้ใช้, URL, Dataset Version, commit/deployment ID,
   วันที่ทดสอบล่าสุด, สถานะความพร้อม, ข้อจำกัด
6. **Technology_Stack.md** + **Website_Architecture.md** (ใช้เครื่องมือที่ใช้จริงเท่านั้น
   ระบุ Map/Chart library เฉพาะที่ใช้) พร้อมแผนภาพ CSV/JSON → Server cache → API/Auth
   → Filter Engine (lib/filters.ts) → Dashboard → Export
7. **Website_Features.md**: ฟังก์ชันที่ใช้ได้จริง วิธีใช้ ข้อจำกัด
   (Login, Overview, Filter, สลับมิติ, Charts, Drill-down, Insights, Data Preparation,
   Exploration, Data Explorer, Search, Sort, Export, Data Quality, Data Dictionary,
   และแผนที่/Time/Severity เฉพาะเมื่อมีจริง)
8. **Website_Test_Report.csv**: Test ID (ตรง TEST-01 ถึง 40), Priority, Feature, Steps,
   Expected, Actual, Status, Evidence, Test Date, Environment
   (รวมผลทดสอบ Login/สิทธิ์/Protected API ไว้ในไฟล์นี้) และตารางเทียบ
   filter_reference_cases.json ทุกชุด
9. **Local_Backup_Test_Report.csv**: เปิด/Login/ใช้งาน/ข้อมูลตรงกับออนไลน์/ทดสอบแบบออฟไลน์
10. **Performance_Report.md**: ผลวัดจริง (Initial load/TTI, Dashboard load, Filter, สลับมิติ,
    Search, Export, Login), ขนาดข้อมูล, Test Environment/Browser/Network, Cold/Warm,
    Known issues, วิธีปรับปรุงที่ใช้จริง ไม่มีผลวัด = NOT_TESTED
11. **Deployment_Report.md**: URL, แพลตฟอร์ม, ปิด Deployment Protection, Env Var (ชื่อเท่านั้น ไม่ใส่ค่า),
    สถานะ Freeze, User_Permission_Documentation.md (สิทธิ์ JUDGE)
12. **Presentation_Content.md**: แนวคิดออกแบบ, เครื่องมือ, โครงสร้างระบบ, ฟังก์ชันหลัก,
    การเชื่อมข้อมูลจากฝั่ง Data, การทำงานของ Filter, การตรวจความถูกต้อง, ผลประสิทธิภาพ,
    การติดตั้งออนไลน์, ระบบสำรอง, ข้อจำกัด/แนวทางต่อยอด
    ทุกข้อกล่าวอ้างต้องมีไฟล์/ภาพ/ผลทดสอบรองรับ ระบุที่มาแบบสั้น
13. ภาพเพิ่มสำหรับสไลด์: Mobile View, Search and Sort, Data Quality
    และภาพเฉพาะโจทย์ (Trend, Time, Map, Severity) เฉพาะเมื่อมีจริง

## ลำดับความสำคัญเมื่อเวลาไม่พอ
Must: ข้อ 1–4, 8, 10 | Should: ข้อ 5–7, 9, 11–12 | Optional: ข้อ 13

## Final
- รวมวัตถุดิบเป็น Website_Handoff_V1.zip (หรือ Draft หากมี PENDING สำคัญ) พร้อม README.md
  อธิบายว่าแต่ละไฟล์ใช้ทำอะไร และรายการที่ PENDING / NOT_TESTED (ใช้ภายในทีม)
- จัดโฟลเดอร์ส่ง: 1_เว็บไซต์/ (URL_และ_บัญชี.txt, Quick_Guide.pdf, ซอร์สโค้ด.zip) | 2_คู่มือ/ | 3_สไลด์/
  ส่วนที่เหลือใส่ หลักฐาน/ (ไม่ส่ง) และตรวจว่า ZIP ซอร์สโค้ดไม่มีรหัสผ่าน/.env/hash
