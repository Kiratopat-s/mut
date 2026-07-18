# Alster Adventures — Order-to-Cash (Atomic Steps)

วันที่ดำเนินการ: 18 กรกฎาคม 2026  
บริษัท: `DE00` — Global Bike Germany GmbH  
Business Partner ที่สร้าง: `1003121` — Alster Adventures

เอกสารที่ได้จากการดำเนินงาน

| ขั้นตอน                        | เลขที่เอกสาร | สถานะ/ผลลัพธ์             |
| ------------------------------ | -----------: | ------------------------- |
| Inquiry                        |   `10000004` | Saved                     |
| Quotation                      |   `20000004` | Complete                  |
| Sales Order                    |          `7` | Complete                  |
| Outbound Delivery              |   `80000006` | Picking และ PGI แล้ว      |
| Billing Document               |   `90000005` | Completed                 |
| Billing accounting document    |   `90000000` | RV — Billing Doc.Transfer |
| Incoming-payment journal entry | `1400000000` | DZ — Customer Payment     |

## 0. ข้อมูลที่ใช้

1. ใช้ลูกค้า `Alster Cycling` (Customer `138000`) เป็น template ของ Business Partner ใหม่
2. ใช้ Sales Organization `DN00` (Germany North)
3. ใช้ Distribution Channel `WH` (Wholesale)
4. ใช้ Division `BI` (Bicycles) เป็น Sales Area หลัก
5. ใช้ Plant/Shipping Point `HH00` (Hamburg)
6. ใช้ Company Code `DE00`
7. ใช้สกุลเงิน `EUR`
8. ใช้สินค้า `ORMN1291` (จักรยานเสือภูเขาชาย)
9. ใช้สินค้า `ORWN1291` (จักรยานเสือภูเขาหญิง)
10. ใช้สินค้า `OHMT1291` (หมวกกันน็อก Off-road)

## 1. สร้างข้อมูลหลักลูกค้า (Business Partner)

1. เปิดแอป **Manage Business Partner Master Data**
2. เลือกสร้าง Business Partner ใหม่แบบ **Organization**
3. เลือกคำสั่ง **Create with Reference**
4. ระบุ Business Partner/Customer ต้นแบบเป็น `Alster Cycling (138000)`
5. คัดลอกข้อมูลจาก template แล้วตรวจสอบว่าประเภทเป็น Organization
6. กรอกชื่อองค์กรเป็น `Alster Adventures`
7. เปิดส่วน **Roles**
8. เพิ่ม Role `FLCU00` — FI Customer
9. เข้า Company Code data ของ Role `FLCU00`
10. ระบุ Company Code เป็น `DE00`
11. ตรวจสอบ/คงค่า Reconciliation Account ที่ระบบหรือ template กำหนด
12. ตรวจสอบ/คง Payment Terms ที่ใช้กับลูกค้า EUR
13. ตรวจสอบว่าสกุลเงินใน Company Code data เป็น `EUR`
14. เพิ่ม Role `FLCU01` — Customer
15. เข้า Sales Area data ของ Role `FLCU01`
16. ระบุ Sales Organization `DN00`
17. ระบุ Distribution Channel `WH`
18. ระบุ Division `BI`
19. เปิดแท็บ Shipping ของ Sales Area
20. ระบุ Delivering Plant เป็น `HH00`
21. เปิดแท็บ Taxes
22. ตั้ง Tax Classification ที่เกี่ยวข้องเป็น `1` — Liable for Taxes
23. สร้าง/ขยาย Sales Area เพิ่มเป็น `DN00 / WH / AS` สำหรับ Accessories
24. สร้าง/ขยาย Sales Area เพิ่มเป็น `DN00 / WH / 00` สำหรับ Cross-division
25. ตรวจสอบข้อมูลบังคับทุก role และทุก Sales Area
26. บันทึกและ Activate Business Partner
27. จดเลข Business Partner ที่ได้: `1003121`

## 2. Pre-Sales: สร้าง Inquiry

1. เปิดแอป **Manage Sales Inquiries**
2. เลือก **Create**
3. เลือกลูกค้า Sold-to Party เป็น `1003121` — Alster Adventures
4. ตรวจสอบ Sales Area เป็น `DN00 / WH / BI`
5. เพิ่ม Item 10: Material `ORMN1291`
6. ระบุ Order Quantity ของ Item 10 เป็น `5 EA`
7. เพิ่ม Item 20: Material `ORWN1291`
8. ระบุ Order Quantity ของ Item 20 เป็น `5 EA`
9. เพิ่ม Item 30: Material `OHMT1291`
10. ระบุ Order Quantity ของ Item 30 เป็น `10 EA`
11. ตรวจสอบจำนวนและหน่วยนับของทั้ง 3 รายการ
12. กด Save
13. จดเลข Inquiry ที่ระบบสร้าง: `10000004`

## 3. Pre-Sales: สร้างและทำ Quotation

1. เปิดแอป **Manage Sales Quotations**
2. เลือก **Create with Reference**
3. เลือก reference document เป็น Inquiry `10000004`
4. ตรวจสอบว่าระบบคัดลอกสินค้าและจำนวนจาก Inquiry ครบ
5. เปิดรายละเอียดของ Item 30 — `OHMT1291`
6. เปลี่ยน Item Category ของหมวกเป็น `AGNN` — Free of charge item
7. เปิด Item Conditions ของ Item 10 — `ORMN1291`
8. เพิ่ม Condition Type `PR00` และระบุราคา `2,000.00 EUR / 1 EA`
9. เพิ่ม Condition Type `K004` และระบุส่วนลด `50.00 EUR` ต่อคัน
10. เปิด Item Conditions ของ Item 20 — `ORWN1291`
11. เพิ่ม Condition Type `PR00` และระบุราคา `2,000.00 EUR / 1 EA`
12. เพิ่ม Condition Type `K004` และระบุส่วนลด `50.00 EUR` ต่อคัน
13. ตรวจสอบ Item 30 ว่าเป็นของแถมและไม่มีมูลค่าที่ต้องคิดเงิน
14. เปิด Header Conditions
15. เพิ่ม Condition Type `RA00`
16. ระบุส่วนลดรวม `3%`
17. เปิด Incompletion Log หากระบบแจ้งข้อมูลขาด
18. ระบุ Valid To เป็น `12/31/2026`
19. ระบุ Incoterms เป็น `EXW`
20. ระบุ Incoterms Location เป็น `Hamburg`
21. ระบุ Pricing Date ของรายการจักรยานเป็น `07/18/2026`
22. ยืนยัน dialog ที่ระบบแจ้งการคำนวณ freight ใหม่ (ถ้ามี)
23. ตรวจสอบ Incompletion Log จนสถานะเป็น **Document is complete**
24. กด Save
25. จดเลข Quotation ที่ระบบสร้าง: `20000004`

### ตรวจสอบราคา Quotation

| รายการ             |                                  การคำนวณ |
| ------------------ | ----------------------------------------: |
| ORMN1291           | 5 × 2,000.00 - (5 × 50.00) = 9,750.00 EUR |
| ORWN1291           | 5 × 2,000.00 - (5 × 50.00) = 9,750.00 EUR |
| OHMT1291           |                    10 EA, AGNN = 0.00 EUR |
| ยอดก่อนส่วนลด RA00 |                             19,500.00 EUR |
| RA00 3%            |                               -585.00 EUR |
| **ยอดสุทธิ**       |                         **18,915.00 EUR** |

## 4. Sales Order และการจัดส่ง

### 4.1 สร้าง Sales Order

1. เปิดแอป **Manage Sales Orders**
2. เลือกสร้าง Standard Order โดยอ้างอิง Quotation `20000004`
3. ในระบบนี้ Standard Order ที่ใช้งานได้คือ Sales Document Type `OR`
4. ตรวจสอบรายการสินค้า ราคา ส่วนลด และรายการของแถมที่คัดลอกมา
5. กรอก Customer Reference เป็น `AA-20000004`
6. ระบุ/ยืนยัน Incoterms `EXW`
7. ระบุ/ยืนยัน Incoterms Location `Hamburg`
8. ตรวจสอบ Incompletion Log จนไม่มีข้อมูลบังคับขาด
9. กด Save
10. จดเลข Sales Order ที่ระบบสร้าง: `7`
11. ตรวจสอบ Overall Status ของ Sales Order เป็น **Complete**

### 4.2 ตรวจสอบสต็อก

1. เปิดแอป **Stock - Multiple Materials** หรือ Display Stock Overview
2. ตรวจสอบ `ORMN1291` ที่ Plant `HH00`
3. ตรวจสอบ `ORWN1291` ที่ Plant `HH00`
4. ตรวจสอบ `OHMT1291` ที่ Plant `HH00`
5. ยืนยันว่าจักรยานมีสต็อกสำหรับส่งมอบ
6. ตรวจสอบ storage location ของหมวก
7. ผลการตรวจสอบ: `OHMT1291` มี Unrestricted Stock `100 EA` ที่ Storage Location `TG00` (Trading Goods)
8. จึงไม่ใช้ `FG00` สำหรับหมวก แม้จักรยานใช้ `FG00`

### 4.3 สร้างและทำ Picking ของ Outbound Delivery

1. เปิดแอป **Create Outbound Deliveries**
2. ระบุ Shipping Point เป็น `HH00`
3. ระบุ Sales Order เป็น `7`
4. ดำเนินการสร้าง Delivery
5. เปิด Delivery ที่สร้างใน **Manage Outbound Deliveries**
6. เปิดส่วน Picking
7. สำหรับ Item จักรยานชาย ให้ระบุ Picked Quantity `5 EA`
8. สำหรับ Item จักรยานชาย ให้ระบุ Storage Location `FG00`
9. สำหรับ Item จักรยานหญิง ให้ระบุ Picked Quantity `5 EA`
10. สำหรับ Item จักรยานหญิง ให้ระบุ Storage Location `FG00`
11. สำหรับ Item หมวก ให้ระบุ Picked Quantity `10 EA`
12. สำหรับ Item หมวก ให้ระบุ Storage Location `TG00`
13. ตรวจสอบว่าไม่มี error เรื่อง Material/Storage Location
14. บันทึก Delivery
15. จดเลข Outbound Delivery: `80000006`
16. ตรวจสอบ Picking Status เป็น **Completely Processed**

### 4.4 Post Goods Issue (PGI)

1. เลือก Delivery `80000006` ใน **Manage Outbound Deliveries**
2. กด **Post Goods Issue**
3. ตรวจสอบ Posting Date เป็น `07/18/2026`
4. ยืนยันการ Post Goods Issue
5. ตรวจสอบว่า Delivery หายจากรายการ **Ready to Post GI**
6. ยืนยันว่า PGI สำเร็จ ซึ่งตัดสต็อกและบันทึก COGS แล้ว

## 5. Billing และรับชำระเงิน

### 5.1 สร้าง Billing Document

1. เปิดแอป **Create Billing Documents**
2. ระบุ/เลือก Outbound Delivery `80000006`
3. กด Execute เพื่อสร้าง Billing Document
4. ตรวจสอบ Billing Type เป็น `F2` — Invoice
5. ตรวจสอบจำนวนจักรยานชาย `5 EA`
6. ตรวจสอบจำนวนจักรยานหญิง `5 EA`
7. ตรวจสอบหมวก `10 EA` เป็นรายการของแถม
8. ตรวจสอบ Net Value รวมเป็น `18,915.00 EUR`
9. ตรวจสอบ VAT 19% เป็น `3,593.85 EUR`
10. ตรวจสอบยอดที่ต้องชำระรวม VAT เป็น `22,508.85 EUR`
11. กด Save
12. จดเลข Billing Document: `90000005`

### 5.2 ตรวจสอบการลงบัญชี Invoice

1. เปิดแอป **Manage Billing Documents**
2. ค้นหา Billing Document `90000005`
3. ตรวจสอบสถานะเป็น **Completed**
4. ตรวจสอบว่าไม่มีปุ่ม Post ที่ต้องดำเนินการเพิ่มเติม (เอกสารได้รับการ post แล้ว)
5. จด Billing accounting document ที่เชื่อมโยง: `90000000`
6. ตรวจสอบ Journal Entry Type เป็น `RV` — Billing Doc.Transfer

### 5.3 Post Incoming Payment และเคลียร์หนี้

1. เปิดแอป **Post Customer Payment** / **Post Incoming Payments**
2. ระบุ Company Code `DE00`
3. ระบุ Posting Date `07/18/2026`
4. ระบุ Journal Entry Date `07/18/2026`
5. ยืนยัน Journal Entry Type `DZ` — Customer Payment
6. ระบุ G/L Account `1810000` — Bank 1
7. ระบุ Currency เป็น `EUR`
8. ระบุ Customer/Business Partner `1003121`
9. กด **Propose Items**
10. ตรวจสอบ Open Item ของใบแจ้งหนี้: Journal Entry `90000000`, Assignment `0090000005`
11. ตรวจสอบยอด Open Item เป็น `22,508.85 EUR`
12. กด **Clear** สำหรับรายการใบแจ้งหนี้ดังกล่าว
13. ตรวจสอบ Balance เป็น `0.00 EUR`
14. ระบุยอดรับชำระเป็น `22,508.85 EUR`
15. หมายเหตุ: ต้องใช้ยอดรวม VAT เพื่อให้เคลียร์ลูกหนี้ได้เต็มจำนวน; ยอดสุทธิของใบแจ้งหนี้คือ `18,915.00 EUR`
16. กด **Post**
17. บันทึกข้อความสำเร็จ: `Journal entry 1400000000 (2026, DE00) posted.`
18. จดเลข Journal Entry รับชำระเงิน: `1400000000`

## 6. Final Review — การตรวจสอบสถานะขั้นสุดท้าย

### 6.1 ตรวจสอบสถานะเอกสารขาย

1. เปิด **Track Sales Orders** หรือ **Manage Sales Orders**
2. ค้นหา Sales Order `7`
3. เปิด Document Flow หรือ Display Document Flow
4. ตรวจสอบ Quotation `20000004` ว่าเป็น **Complete**
5. ตรวจสอบ Sales Order `7` ว่าเป็น **Complete**
6. ตรวจสอบ Outbound Delivery `80000006` ว่า Picking complete และ PGI posted
7. ตรวจสอบ Billing Document `90000005` ว่าเป็น **Completed**

### 6.2 ตรวจสอบ Fully Cleared ของลูกหนี้

1. เปิด **Manage Customer Line Items** หรือ **Manage Journal Entries**
2. หากใช้ Manage Customer Line Items ให้กรอง Customer `1003121`
3. เลือก/ตรวจสอบ **Cleared Items**
4. ตรวจสอบว่า Billing accounting document `90000000` ถูกเคลียร์ด้วย payment journal entry `1400000000`
5. หากใช้ Manage Journal Entries ให้เปิด Journal Entry `1400000000`
6. ตรวจสอบ Header: Company Code `DE00`, Type `DZ`, Currency `EUR`
7. ตรวจสอบ Line Item 1: Debit G/L `1810000 (Bank 1)` = `22,508.85 EUR`
8. ตรวจสอบ Line Item 2: Credit G/L `1200000 (Trade receivables)` = `22,508.85 EUR`
9. เปิดแท็บ **Related Documents**
10. กด **Display Document Flow**
11. ตรวจสอบ flow ว่า `1400000000` (DZ) เชื่อมกับ `90000000` (RV — Billing Doc.Transfer)
12. สรุปผล: ยอดรับชำระและยอดลูกหนี้ตรงกัน จึงเคลียร์ครบ (**Fully Cleared**)

## ผลลัพธ์สุดท้าย

กระบวนการ Order-to-Cash ของ Alster Adventures เสร็จครบตั้งแต่การสร้างลูกค้า การสอบถาม การเสนอราคา การสั่งขาย การส่งสินค้า การวางบิล จนถึงรับชำระเงินและเคลียร์ลูกหนี้ โดยยอดคงเหลือการชำระเป็น `0.00 EUR`.
