# 04 · Planning, tests และ diagnostics

## ก่อน launch — checklist
- ธุรกิจสินค้า: order economics, inventory และ feed/price/availability; บริการ: qualified definition, handoff, CRM, capacity และ revenue/cost ต่อบริการ
- เก็บ campaign objective, source, target geography/language, landing, privacy notice, required claims และผู้อนุมัติ
- ตรวจ primary/secondary + account/default/campaign/custom goals; ทดสอบ conversion events และ duplicate ใน production อย่างปลอดภัย
- ระบุ baseline, primary KPI, 2 guardrails, budget/day + total cap, owner, review date และ stop rules

## Test plan
เปรียบเทียบ ad/landing/strategy แบบ random ที่เครื่องมือรองรับ โดยคงสิ่งที่ไม่ใช่ตัวแปรเป้าหมายและลงทะเบียน MDE/power/sample, conversion lag, budget และ interval ก่อนเริ่ม; test PMax เป็น multi-surface intervention ไม่อนุมานผล Search ล้วน. Google Conversion Lift ไม่พร้อมทุกบัญชี [S8]; หากไม่ feasible ให้รายงาน exploratory และปัจจัยกวน

## Diagnostic table
| อาการ | ตรวจเป็นลำดับ | ห้ามสรุปเร็ว |
|---|---|---|
| clicks เยอะ แต่ product paid ต่ำ | query intent → landing → checkout → payment → inventory | โทษ keyword อย่างเดียว |
| lead เยอะ แต่ won น้อย | duplicate → qualification → sales follow-up → cohort maturity → service fit | CPL ต่ำ = คุ้ม |
| conversions หาย | tag/consent → data lag → goal configuration → imports → CRM | demand หายแน่ |
| ROAS ดีแต่ cash ตึง | refunds/fee, contribution, settlement lag, capacity | ROAS = กำไร |

## Review
รายวันตรวจ incident/cap; รายสัปดาห์ดู search terms, conversion health, feed/CRM and capacity; รายเดือน reconcile และวาง test. หาก action ต้องอาศัยข้อมูลที่ยังไม่มี ให้ระบุ owner และวิธีเก็บ ไม่ใช้ benchmark ทดแทน

## Search insights report (ตรวจ 28 ธ.ค. 2026)

- **Verified · หน้า Help ไม่ระบุวันที่ เปิดอ่าน 28 ธ.ค. 2026 (Reported พบ 14–16 ธ.ค. 2026 โดย [SEJ](https://searchenginejournal.com/google-ads-rolls-out-new-search-insights-report/601886/)):** Campaigns > Insights and reports > Search insights รวม search term, ad copy/assets และ landing page ไว้ในมุมมองเดียว; ใช้ได้กับ Search, AI Max for Search และ Performance Max; แยก "All" กับ "Google AI" และแตก Google AI เป็น 7 กลุ่มตามการผสม search term matching, text customization และ final URL expansion [S13]
- **Verified (นิยาม):** impression ที่ Google AI สร้างหรือแก้ "any element" จะถูกนับเป็น Google AI ทั้ง impression [S13]
- **Inference · 28 ธ.ค. 2026:** ตัวเลข Google AI เป็นการแบ่งตามที่มาขององค์ประกอบโฆษณา ไม่ใช่ incremental lift; หน้าไม่ระบุวิธี reconcile กับ search terms report เดิม จึงต้องเทียบยอดเองก่อนใช้ตัดสิน budget ของ AI Max/PMax และใช้ experiment แยกเมื่อต้องการผลเพิ่ม

## Demand Gen: คำแนะนำเรื่องการแก้ bid/budget (ตรวจ 28 ธ.ค. 2026)

- **Verified (platform guidance, ไม่ใช่ benchmark) · หน้าไม่ระบุวันที่ เปิดอ่าน 28 ธ.ค. 2026 (Reported ปรับ ~17 ธ.ค. 2026):** Google แนะนำ "Keep budget and target edits within ±20% every 5–7 days", ให้ campaign ถึง 50 conversions โดยไม่แก้ตามใจ, งบอย่างน้อย 10x Target CPA สำหรับ Target strategies หรือ $100+/วันสำหรับ Maximize, และรอ asset อย่างน้อย 14 วันก่อน pause [S14]
- **Inference · 28 ธ.ค. 2026:** ตัวเลขเหล่านี้เป็นคำแนะนำของผู้ขาย media สำหรับตลาด global เป็น USD; ใช้เป็นจุดเริ่มกำหนด change cadence ได้ แต่ budget cap และ kill criteria ยังต้องมาจาก CM2 และ cash ของกิจการ
