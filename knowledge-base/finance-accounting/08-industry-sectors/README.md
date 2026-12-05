# ฐานความรู้แยกตามภาคอุตสาหกรรมและกลุ่มอุตสาหกรรม (S&P 500 / GICS)

> ฐานความรู้ด้านการเงินและบัญชี **แยกตามภาคอุตสาหกรรม (Sector) และกลุ่มอุตสาหกรรม (Industry)**
> ตามการจำแนกของตลาด **S&P 500** — ซึ่งเป็นระบบจำแนก **GICS® (Global Industry Classification Standard)**
> พัฒนาร่วมกันโดย **MSCI** และ **S&P Dow Jones Indices** — เพื่อให้ AI เรียนรู้ประเด็นทางการบัญชี
> การเงิน และความเสี่ยงที่ **เฉพาะเจาะจงในแต่ละอุตสาหกรรม**
>
> อัปเดตล่าสุด: **ธันวาคม 2569 (2026)**

---

## 1. ภาพรวมของ GICS (การจำแนกของ S&P 500)

**GICS** แบ่งบริษัทจดทะเบียนออกเป็น **4 ระดับ (4 levels)**:

| ระดับ | ชื่อ | จำนวน | ตัวอย่าง |
| :--- | :--- | :--- | :--- |
| **1. Sector** | ภาค | **11** | Energy, Financials, Information Technology... |
| **2. Industry Group** | กลุ่มอุตสาหกรรม | **25** | Banks, Software & Services, Health Care Equipment & Services... |
| **3. Industry** | อุตสาหกรรม | **74** | Diversified Banks, Semiconductors, Pharmaceuticals... |
| **4. Sub-Industry** | อุตสาหกรรมย่อย | **163** | Regional Banks, Semiconductor Materials & Equipment... |

- แต่ละบริษัทถูกจัดให้อยู่ใน **Sub-Industry** เดียว ตาม **กิจกรรมธุรกิจหลัก** — โดยใช้ **รายได้ (revenue)** เป็นตัวชี้วัดหลัก (กิจการที่สร้างรายได้ > 60% ของรายได้รวม → จัดให้อยู่ใน Sub-Industry นั้น)
- บริษัทที่กระจายตัวใน 3 ภาคขึ้นไปโดยไม่มีภาคใดเกินครึ่ง — จัดให้อยู่ใน **Industrial Conglomerates** (ภาค Industrials) หรือ **Multi-Sector Holdings** (ภาค Financials)
- GICS ถูก **ทบทวนทุกปี** — มีการจัดย้ายบริษัทระหว่างภาคอยู่เป็นระยะ

### การปรับปรุงที่สำคัญ

- **2559 (2016)**: แยก **Real Estate** ออกจาก Financials → มี 11 ภาค
- **2561 (2018)**: เปลี่ยน **Telecommunication Services** → **Communication Services** — ย้ายสื่อจาก Consumer Discretionary มารวม
- **2566 (2023)**: ย้าย **ธุรกิจชำระเงิน (payment processors — Visa, Mastercard)** จาก IT → **Financials**; ยกเลิก **Internet & Direct Marketing Retail** — จัดร้านค้าปลีกตามสินค้าที่ขาย; เพิ่มกลุ่ม **Equity REITs** ใน Real Estate;  airlines เปลี่ยนชื่อเป็น **Passenger Airlines**

## 2. น้ำหนักภาคใน S&P 500 (ข้อมูลล่าสุด)

> น้ำหนักเปลี่ยนแปลงทุกวันตามราคาตลาด — ข้อมูลด้านล่างเป็น **ประมาณการ ณ สิ้น ก.ย. 2569 (2026)**

| ลำดับ | ภาค (Sector) | น้ำหนัก (โดยประมาณ) | บริษัทตัวอย่าง |
| :---: | :--- | :---: | :--- |
| 1 | **Information Technology** | ~39.7% | Apple, Microsoft, NVIDIA, Broadcom |
| 2 | **Financials** | ~11.4% | Berkshire Hathaway, JPMorgan, Visa |
| 3 | **Communication Services** | ~9.9% | Alphabet, Meta, Netflix |
| 4 | **Health Care** | ~9.3% | Eli Lilly, UnitedHealth, Johnson & Johnson |
| 5 | **Consumer Discretionary** | ~8.6% | Amazon, Tesla, Home Depot |
| 6 | **Industrials** | ~8.0% | GE Aerospace, Caterpillar, RTX |
| 7 | **Consumer Staples** | ~4.4% | Walmart, Costco, Procter & Gamble |
| 8 | **Energy** | ~3.4% | Exxon Mobil, Chevron, ConocoPhillips |
| 9 | **Utilities** | ~1.9% | NextEra Energy, Southern, Duke Energy |
| 10 | **Materials** | ~1.7% | Linde, Sherwin-Williams, Ecolab |
| 11 | **Real Estate** | ~1.7% | Prologis, American Tower, Equinix |

> **หมายเหตุ**: น้ำหนักอาจแตกต่างตามแหล่งข้อมูลและช่วงเวลา — ตรวจสอบจาก S&P Dow Jones Indices ก่อนใช้งาน

## 3. สารบัญภาคอุตสาหกรรม (11 ภาค)

| ลำดับ | ภาค | ไฟล์ | เนื้อหาหลัก |
| :---: | :--- | :--- | :--- |
| 1 | **พลังงาน (Energy)** | [`energy.md`](energy.md) | น้ำมัน ก๊าซ ถ่านหิน, การสำรวจและผลิต, อุปกรณ์และบริการน้ำมัน |
| 2 | **วัสดุ (Materials)** | [`materials.md`](materials.md) | เคมีภัณฑ์, วัสดุก่อสร้าง, บรรจุภัณฑ์, โลหะและแร่, กระดาษ |
| 3 | **อุตสาหกรรม (Industrials)** | [`industrials.md`](industrials.md) | อุปกรณ์และเครื่องจักรทุน, บริการเชิงพาณิชย์, การขนส่ง |
| 4 | **สินค้าฟุ่มเฟือย (Consumer Discretionary)** | [`consumer-discretionary.md`](consumer-discretionary.md) | รถยนต์, สินค้าคงทน, บริการการบริโภค, ค้าปลีก |
| 5 | **สินค้าอุปโภคบริโภคประจำ (Consumer Staples)** | [`consumer-staples.md`](consumer-staples.md) | อาหาร เครื่องดื่ม, สินค้าประจำครัวเรือน, ค้าปลีกอาหาร |
| 6 | **การดูแลสุขภาพ (Health Care)** | [`health-care.md`](health-care.md) | อุปกรณ์และบริการสุขภาพ, ยา, เทคโนโลยีชีวภาพ |
| 7 | **การเงิน (Financials)** | [`financials.md`](financials.md) | ธนาคาร, บริการทางการเงิน, ประกันภัย, ตลาดทุน |
| 8 | **เทคโนโลยีสารสนเทศ (Information Technology)** | [`information-technology.md`](information-technology.md) | ซอฟต์แวร์, ฮาร์ดแวร์, เซมิคอนดักเตอร์ |
| 9 | **บริการสื่อสาร (Communication Services)** | [`communication-services.md`](communication-services.md) | โทรคมนาคม, สื่อและบันเทิง |
| 10 | **สาธารณูปโภค (Utilities)** | [`utilities.md`](utilities.md) | ไฟฟ้า, ก๊าซ, น้ำ, สาธารณูปโภครวม |
| 11 | **อสังหาริมทรัพย์ (Real Estate)** | [`real-estate.md`](real-estate.md) | REITs, การจัดการและพัฒนาอสังหาริมทรัพย์ |
| — | **ชุด Q&A ฝึกฝน AI** | ชุดคำถาม-คำตอบแยกตามภาค (44 ข้อ) | [`qa-dataset.md`](qa-dataset.md) |

## 4. โครงสร้างของแต่ละไฟล์ภาค

แต่ละไฟล์ภาคอุตสาหกรรมประกอบด้วย **8 ส่วน** เพื่อให้ AI เรียนรู้ครบถ้วน:

1. **ภาพรวมภาค** — นิยาม, ขอบเขต, กลุ่มอุตสาหกรรม (Industry Groups), อุตสาหกรรมย่อย, บริษัทตัวอย่างใน S&P 500
2. **ลักษณะธุรกิจและรูปแบบรายได้** — รูปแบบธุรกิจ, แหล่งรายได้, วงจรธุรกิจ
3. **ประเด็นทางการบัญชีเฉพาะอุตสาหกรรม** — มาตรฐานที่เกี่ยวข้อง, นโยบายการบัญชีสำคัญ, ประเด็นที่ต้องระวัง
4. **ตัวชี้วัดทางการเงินที่สำคัญ (Key KPIs)** — อัตราส่วนและตัวชี้วัดที่ใช้ประเมินภาคนี้
5. **ความเสี่ยงเฉพาะอุตสาหกรรม** — ความเสี่ยงหลักของภาค
6. **บริบทไทย** — บริษัทไทย, หน่วยงานกำกับไทย, บริบทเฉพาะ, ประเด็นการบัญชีที่พบบ่อย
7. **ตัวอย่างกรณีศึกษาเจาะลึก (Case Study)** — กรณีศึกษาพร้อมการดำเนินการทางบัญชีและบทเรียน
8. **คำถามตัวอย่างสำหรับ AI** — คำถามที่ใช้ทดสอบการเรียนรู้ (ชุดคำตอบเต็มอยู่ใน [`qa-dataset.md`](qa-dataset.md))

## 5. วิธีใช้งาน

- **AI ควรระบุภาคอุตสาหกรรม** ก่อนตอบคำถามเชิงปฏิบัติ — ประเด็นการบัญชีจะแตกต่างกันมากในแต่ละภาค
- **อ้างอิงมาตรฐานที่เกี่ยวข้อง** — แต่ละภาคมีมาตรฐานที่โดดเด่น (เช่น ภาคการเงิน → IFRS 9/17; ภาคการดูแลสุขภาพ → IAS 38 R&D)
- **เปรียบเทียบภายในภาค** — ตัวชี้วัดควรเปรียบเทียบกับบริษัทในภาคเดียวกัน
- **ตรวจสอบข้อมูลล่าสุด** — น้ำหนักภาคและนโยบายการบัญชีเปลี่ยนแปลงได้

## 6. แหล่งข้อมูล

ดูแหล่งอ้างอิงเพิ่มเติมใน [`../../sources.md`](../sources.md) — GICS Methodology ของ MSCI และ S&P Dow Jones Indices, ข้อมูลน้ำหนักภาค S&P 500
