# Google Ads & Search Demand · คู่มือปฏิบัติ

## 1. กำหนด business goal ก่อน campaign
Search เหมาะเมื่อมีคำค้นและ landing ตอบ intent; จัดกลุ่ม brand, non-brand และ product intent ตามความเหมาะสม ไม่สมมติว่า brand search ทั้งหมดเกิดจากโฆษณา; ตรวจ keyword/query, language, geography, negative keywords และ policy ปัจจุบันจาก account จริง

## 2. Measurement และ feed
ติดตั้ง conversion tracking พร้อมตรวจ order ID, transaction value, duplicate, refund, currency และ consent; แยก primary/secondary actions ก่อนให้ bidding optimize; ตรวจ Merchant Center product IDs, price, availability, shipping และ landing ให้ตรง feed; Performance Max ใช้ inputs เช่น feed และ budget เพื่อแสดงข้ามหลาย Google surfaces ไม่ใช่ Search-only [S1]

## 3. วางโครงและงบ
เริ่มด้วยโครงที่ทีมวัดและดูแลได้: Search intent สำคัญกับ landing ที่ตรง; Shopping/Performance Max เมื่อ feed และเงื่อนไขพร้อม; สร้าง budget cap และเกณฑ์ margin จาก CM2 จริง ห้ามตีความ ROAS ที่ platform รายงานเป็นกำไรหรือผลเพิ่มทั้งหมด; conversion value rules เปลี่ยนค่าที่ระบบใช้ optimize จึงต้องบันทึก [S2]

## 4. ทดสอบและ diagnosis
ก่อนทดลองแยก hypothesis, primary KPI, guardrails, period, MDE/power, cost cap, data lag และ owner; เปรียบเทียบ randomized เมื่อเครื่องมือรองรับ; ดู query relevance, conversion health และ feed errors ก่อนเปลี่ยน bid; หยุดหาก conversion ซ้ำผิด, feed ราคาไม่ตรง หรือ spending เกิน cap หากข้อมูลไม่พอให้รายงาน inconclusive

## 5. Integrate
ส่งคำค้นที่เกิดจริงกลับ customer research/creative, ส่งต้นทุนและ revenue ที่ reconcile แล้วให้ measurement และ Unit Economics; ตรวจ platform changes ก่อน launch

## 6. อัปเดต platform ธ.ค. 2026 (ตรวจ 28 ธ.ค. 2026)

หน้า Help ของ Google ด้านล่างไม่แสดงวันเผยแพร่หรือวันแก้ไข; วันที่ "~15–19 ธ.ค. 2026" คือช่วงที่ [JXT Group](https://www.jxtgroup.com/this-week-google-meta-ads-dec-21-2026/) รายงานว่าพบการเปลี่ยนแปลง (Reported) ไม่ใช่วันประกาศทางการ

- **Verified · เนื้อหาหน้า Help เปิดอ่าน 28 ธ.ค. 2026 (Reported พบ ~15 ธ.ค. 2026):** ใน RSA "Up to one callout, site name, or domain URL can serve as a headline" และ Google อาจย้ายไปต้น description; ทางควบคุมที่หน้าระบุคือ pin headline ตำแหน่ง 1–3 ซึ่งหน้าเตือนว่าอาจกระทบ performance [S9]
- **Inference · 28 ธ.ค. 2026:** callout และ site name ต้องผ่าน claim QA เทียบเท่า headline เพราะอาจแสดงเป็นหัวข้อหลัก; ถ้าทดสอบ RSA ให้บันทึกว่า asset ใดแสดงตำแหน่งไหนจากรายงาน ไม่สมมติว่าข้อความ headline ที่เขียนคือสิ่งที่ผู้ใช้เห็น
- **Verified · เนื้อหาหน้า Help เปิดอ่าน 28 ธ.ค. 2026 (Reported พบ ~18–22 ธ.ค. 2026):** ลบ Google AI-generated assets และ dynamic assets หลายชิ้นพร้อมกันได้จาก Associations report ระดับ campaign สำหรับ Search และ Performance Max; การลบช่วยกันไม่ให้ asset ถูกใช้เป็น final URL expansion; หน้าไม่ระบุว่าย้อนกลับได้หรือไม่ [S10]
- **Verified · เนื้อหาหน้า Help เปิดอ่าน 28 ธ.ค. 2026 (Reported พบ ~19 ธ.ค. 2026):** lead form แบบ creative format (form เป็นตัวโฆษณา) ต้อง spend เกิน $1,000 ระดับบัญชี หรือเกิน $15,000 รวมทุกบัญชี, ผ่าน Advertiser verification, ใช้ RSA, conversion-focused bidding และ optimize ไปที่ "Submit lead form (Google hosted)"; ใช้ได้กับ Search และ Performance Max; หมวด sensitive ไม่มีสิทธิ์ [S11]
- **Verified · เนื้อหาหน้า Help เปิดอ่าน 28 ธ.ค. 2026:** การ label asset ว่าสร้าง/แก้ด้วย AI แสดงใน "How this ad was made"; overlay บนตัวโฆษณาแสดงเมื่อ target EU, India, South Korea, Türkiye, Vietnam และ US (California, New York, Pennsylvania); การใช้ setting ไม่รับประกันการปฏิบัติตามกฎหมาย; ไทยไม่อยู่ในรายการ ณ วันที่ตรวจ [S12] — *Reported · JXT ~18 ธ.ค. 2026:* Türkiye และ Pennsylvania เพิ่งถูกเพิ่ม
