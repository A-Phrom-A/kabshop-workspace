# KabShop Product Image Generation Tracker

ใช้ไฟล์นี้ติดตามการสร้างรูปภาพสินค้าด้วย `image-generator` (nanobanana) เมื่อ Quota รีเซ็ต

## กติกาการสร้างรูป (เพื่อไม่ให้ซ้ำและตรงหมวด)
- **Batch Size**: สร้างครั้งละ **3–4 รูป** เพื่อป้องกัน `429 RESOURCE_EXHAUSTED`
- **ความยูนีค**: สินค้าทุกชิ้นในหมวดเดียวกันต้องใช้ **สี วัสดุ และการจัดวางต่างกัน** ตามคอลัมน์ Unique Design Spec ด้านล่าง
- **โฟลเดอร์ปลายทาง**: `kabshop-frontend/public/products/generated/<category-slug>/<product-id-prefix>.jpg`
- **ความคืบหน้าล่าสุด**:
  - `pens`: **10/10 ชิ้น (ครบแล้ว ✅)** — `pen-1..5.jpg` + Batch 1, 2, 3 (`7b2f6ede`, `2f4da364`, `42c6dfa2`, `73f78c5d`, `1518042d`, `8ffd6272`, `aec4e3fe`, `ddb91d57`, `78cc67bb`)
  - `notebooks`: **2/10 ชิ้น** — `notebook.jpg` (`08fb03b9`) + `14113479.jpg` (เหลือ Batch 3 อีก 2 ชิ้นคือ `4106f876`, `9a52f813`)
  - `pencils`: `pencil.jpg` (1/10)
  - `pocket-notebooks`: `pocket.jpg` (1/10)
  - `erasers`: `eraser.jpg` (1/10)
  - `various-tools`: `tools.jpg` (1/10)
  - `science-books`: `book.jpg` (1/10)

---

## Pens (`pens`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [x] | Done | `52c9a4d5-b09f-461d-ba75-7e61008d4288` | ปากกาหมึกซึม Emerald Gold 18K | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/pens/52c9a4d5.jpg` |
| [x] | Done | `7b2f6ede-9d07-463e-9b17-0c37d815b1c4` | ปากกาเจลพรีเมียม KabShop 0.5mm | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/pens/7b2f6ede.jpg` |
| [x] | Done | `2f4da364-bd74-47d0-baa6-bcb0540e8cca` | ปากกาลูกลื่น Brass Executive | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/pens/2f4da364.jpg` |
| [x] | Done | `42c6dfa2-77b2-41ba-be92-a51bfaaccc82` | ปากกาหมึกซึม Minimalist Matte Black | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/pens/42c6dfa2.jpg` |
| [x] | Done | `73f78c5d-c1c5-4d4a-add9-290b200f3314` | ปากกาไฮไลท์ Pastel Set (6 สี) | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/pens/73f78c5d.jpg` |
| [x] | Done | `1518042d-341f-4f95-8ce3-f47ec81cf9c0` | ปากกาตัดเส้น Fineliner 0.3mm | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/pens/1518042d.jpg` |
| [x] | Done | `8ffd6272-ee36-4346-9bfc-936b0f6d8222` | ปากกาพู่กัน Calligraphy Brush | Teal Jade & White Marble (soft daylight studio) | `/products/generated/pens/8ffd6272.jpg` |
| [x] | Done | `aec4e3fe-d737-4203-a604-fa072b43908e` | ปากกาลบได้ Erasable Gel 0.5mm | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/pens/aec4e3fe.jpg` |
| [x] | Done | `ddb91d57-830a-4302-855c-b517c8675708` | ปากกาลูกลื่น Multi-Pen 4-in-1 | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/pens/ddb91d57.jpg` |
| [x] | Done | `78cc67bb-ace9-4de1-96bc-42d2d6e59778` | ปากกาเซ็นชื่อ Rollerball Gold Trim | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/pens/78cc67bb.jpg` |

## Notebooks (`notebooks`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [x] | Done | `08fb03b9-119f-4b02-9f03-469cc7fc7a6c` | สมุดโน้ตปกแข็ง A5 Emerald Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/notebooks/08fb03b9.jpg` |
| [x] | Done | `14113479-5ebc-40f1-a05e-059ce9173f1d` | สมุดโน้ต Pocket B6 พกพา | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/notebooks/14113479.jpg` |
| [ ] | Batch 3 | `4106f876-608b-4f15-8590-19f80c7a4af1` | สมุดกริด Dot Grid A4 สำหรับออกแบบ | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/notebooks/4106f876.jpg` |
| [ ] | Batch 3 | `9a52f813-5523-469a-bbd4-8c9e24abdd0c` | สมุดแพลนเนอร์รายสัปดาห์ Undated | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/notebooks/9a52f813.jpg` |
| [ ] | Batch 4 | `5f7951e1-6f39-4715-b2ad-3375a5f6776e` | สมุดสเก็ตช์ภาพ 160 แกรม | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/notebooks/5f7951e1.jpg` |
| [ ] | Batch 4 | `755bd3b8-7f0e-47b9-a953-1e8c4816188c` | สมุดจดเลคเชอร์ Cornell Note A4 | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/notebooks/755bd3b8.jpg` |
| [ ] | Batch 4 | `d8980fac-d1f0-49ba-8c5f-1f9456f05b0d` | สมุดริมลวดสันห่วงปกใส | Teal Jade & White Marble (soft daylight studio) | `/products/generated/notebooks/d8980fac.jpg` |
| [ ] | Batch 4 | `52af86f8-3566-4068-9b2b-d00f313db91d` | สมุดบันทึกปกหนัง PU สีดำทอง | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/notebooks/52af86f8.jpg` |
| [ ] | Batch 5 | `6b73bd7f-75c2-4aee-bd71-2a177c66c480` | สมุดโน้ตกระดาษรีไซเคิล Eco Kraft | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/notebooks/6b73bd7f.jpg` |
| [ ] | Batch 5 | `aa4c1b8f-068c-4f5d-848b-f057149b6e6b` | สมุดคำศัพท์ Vocabulary Book | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/notebooks/aa4c1b8f.jpg` |

## Pencils (`pencils`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [x] | Done | `601a6cf6-0d81-4956-a99c-ad20a8bde76b` | ดินสอ — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/pencils/601a6cf6.jpg` |
| [ ] | Batch 5 | `22c423aa-1df4-4a39-83f2-8c5e11ac1a16` | ดินสอ — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/pencils/22c423aa.jpg` |
| [ ] | Batch 5 | `ad4b8bbb-8e57-44c2-8585-c38049ff66ed` | ดินสอ — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/pencils/ad4b8bbb.jpg` |
| [ ] | Batch 6 | `7a405d9b-68f8-46c1-828e-e40c2c29d4e7` | ดินสอ — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/pencils/7a405d9b.jpg` |
| [ ] | Batch 6 | `578e7887-c028-4a8e-bdd0-b277710c63a1` | ดินสอ — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/pencils/578e7887.jpg` |
| [ ] | Batch 6 | `5308e718-8a39-4db7-9ce4-b92879d54639` | ดินสอ — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/pencils/5308e718.jpg` |
| [ ] | Batch 6 | `6dcedbae-e9e3-457a-a050-929bc728a0ce` | ดินสอ — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/pencils/6dcedbae.jpg` |
| [ ] | Batch 7 | `5cea9ab7-1ab9-484d-9218-0f60a4dfeaed` | ดินสอ — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/pencils/5cea9ab7.jpg` |
| [ ] | Batch 7 | `2e6320c3-01aa-48bc-babb-8b7dc003c53d` | ดินสอ — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/pencils/2e6320c3.jpg` |
| [ ] | Batch 7 | `4c07f04d-3a9b-40b0-ba8d-ff2dbd0d6408` | ดินสอ — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/pencils/4c07f04d.jpg` |

## Erasers (`erasers`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [x] | Done | `01b96301-67b9-4c7e-a252-8117c5277ece` | ยางลบ — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/erasers/01b96301.jpg` |
| [ ] | Batch 7 | `7f958321-4cb7-4407-ae4d-0c70b4aa684f` | ยางลบ — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/erasers/7f958321.jpg` |
| [ ] | Batch 8 | `125896b3-7bdc-4b63-9b80-40a422535a90` | ยางลบ — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/erasers/125896b3.jpg` |
| [ ] | Batch 8 | `a1852650-7b98-4132-aeee-a9cd21b40865` | ยางลบ — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/erasers/a1852650.jpg` |
| [ ] | Batch 8 | `037ccaa9-7ef7-4a0b-a1c1-1668e62e4a2e` | ยางลบ — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/erasers/037ccaa9.jpg` |
| [ ] | Batch 8 | `8aa4e4ac-63ea-454e-92a2-9c51e6cfe0e2` | ยางลบ — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/erasers/8aa4e4ac.jpg` |
| [ ] | Batch 9 | `3a215114-399b-4d5a-b737-c70e01f313d0` | ยางลบ — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/erasers/3a215114.jpg` |
| [ ] | Batch 9 | `eb963b60-0060-468a-9832-3aae82305b31` | ยางลบ — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/erasers/eb963b60.jpg` |
| [ ] | Batch 9 | `5a851c24-f40d-4502-b87b-47138a90b389` | ยางลบ — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/erasers/5a851c24.jpg` |
| [ ] | Batch 9 | `1f059d8d-94d6-4143-a9af-a0a6e794e01e` | ยางลบ — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/erasers/1f059d8d.jpg` |

## Various Tools (`various-tools`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [x] | Done | `86b2bef9-a357-4124-a40f-7ba1841431df` | อุปกรณ์เครื่องเขียน — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/various-tools/86b2bef9.jpg` |
| [ ] | Batch 10 | `23142708-75af-42da-b690-bce9c080e9ac` | อุปกรณ์เครื่องเขียน — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/various-tools/23142708.jpg` |
| [ ] | Batch 10 | `b35550e3-0d17-4a2a-a274-85e131107f56` | อุปกรณ์เครื่องเขียน — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/various-tools/b35550e3.jpg` |
| [ ] | Batch 10 | `f7671291-6347-4d7a-927b-1a9f48dc613f` | อุปกรณ์เครื่องเขียน — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/various-tools/f7671291.jpg` |
| [ ] | Batch 10 | `c00b8ea3-04dd-4ec7-8b15-0d64fd139ca6` | อุปกรณ์เครื่องเขียน — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/various-tools/c00b8ea3.jpg` |
| [ ] | Batch 11 | `53317471-5d4e-4afa-a164-4f3c738cc7df` | อุปกรณ์เครื่องเขียน — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/various-tools/53317471.jpg` |
| [ ] | Batch 11 | `e76ae634-4cae-480c-839d-7697d1169d60` | อุปกรณ์เครื่องเขียน — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/various-tools/e76ae634.jpg` |
| [ ] | Batch 11 | `5c66c317-5d17-455f-90ba-33c1a88fb36e` | อุปกรณ์เครื่องเขียน — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/various-tools/5c66c317.jpg` |
| [ ] | Batch 11 | `8c579239-858e-48bc-874d-71224f50c33d` | อุปกรณ์เครื่องเขียน — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/various-tools/8c579239.jpg` |
| [ ] | Batch 12 | `8755c7f4-3d7b-4476-a096-957d530111e7` | อุปกรณ์เครื่องเขียน — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/various-tools/8755c7f4.jpg` |

## Correction (`correction`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [ ] | Batch 12 | `fa1c355c-e402-487e-9627-03474bff5623` | อุปกรณ์ลบคำผิด — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/correction/fa1c355c.jpg` |
| [ ] | Batch 12 | `0106ce9f-a4ef-4748-b223-e9b3e25af9ad` | อุปกรณ์ลบคำผิด — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/correction/0106ce9f.jpg` |
| [ ] | Batch 12 | `b68a430c-172e-4019-8239-10f8ae3c4045` | อุปกรณ์ลบคำผิด — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/correction/b68a430c.jpg` |
| [ ] | Batch 13 | `1649df0c-888a-4d66-b801-d702d3154cf6` | อุปกรณ์ลบคำผิด — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/correction/1649df0c.jpg` |
| [ ] | Batch 13 | `2d25432a-7014-40a8-844e-9b413f615d3f` | อุปกรณ์ลบคำผิด — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/correction/2d25432a.jpg` |
| [ ] | Batch 13 | `b81b0a0f-ef79-4462-a683-56ce50ffdd8a` | อุปกรณ์ลบคำผิด — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/correction/b81b0a0f.jpg` |
| [ ] | Batch 13 | `fe557f5e-7325-461c-b342-4185ab6b2a0d` | อุปกรณ์ลบคำผิด — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/correction/fe557f5e.jpg` |
| [ ] | Batch 14 | `def6860b-f331-4805-8d0f-59d94eba1a21` | อุปกรณ์ลบคำผิด — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/correction/def6860b.jpg` |
| [ ] | Batch 14 | `26aedf0b-66ba-4310-9604-d21f4e978ee3` | อุปกรณ์ลบคำผิด — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/correction/26aedf0b.jpg` |
| [ ] | Batch 14 | `85599e30-a298-44cd-b315-f6182663c0cf` | อุปกรณ์ลบคำผิด — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/correction/85599e30.jpg` |

## Pocket Notebooks (`pocket-notebooks`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [x] | Done | `ae4a81cc-ad7b-4597-81c2-c81113a64e59` | สมุดพกพา — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/pocket-notebooks/ae4a81cc.jpg` |
| [ ] | Batch 14 | `db1839f2-ea8a-4d53-a7a2-a4534fad2486` | สมุดพกพา — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/pocket-notebooks/db1839f2.jpg` |
| [ ] | Batch 15 | `47ad80c4-fe24-4552-a109-a83912a42b23` | สมุดพกพา — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/pocket-notebooks/47ad80c4.jpg` |
| [ ] | Batch 15 | `789373ae-29b7-421b-99f8-1b4c6a4959a8` | สมุดพกพา — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/pocket-notebooks/789373ae.jpg` |
| [ ] | Batch 15 | `e5131da3-fbc0-4988-b4f2-60155433ffa0` | สมุดพกพา — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/pocket-notebooks/e5131da3.jpg` |
| [ ] | Batch 15 | `0b9ac26f-dae0-4fc2-9fbb-db84b21886fe` | สมุดพกพา — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/pocket-notebooks/0b9ac26f.jpg` |
| [ ] | Batch 16 | `e9e765be-07c9-4285-80d5-dfb241e59998` | สมุดพกพา — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/pocket-notebooks/e9e765be.jpg` |
| [ ] | Batch 16 | `3126bce4-983a-4891-9276-bd1b3616b935` | สมุดพกพา — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/pocket-notebooks/3126bce4.jpg` |
| [ ] | Batch 16 | `3cb6431c-b4ec-4cca-8aea-86b45476925e` | สมุดพกพา — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/pocket-notebooks/3cb6431c.jpg` |
| [ ] | Batch 16 | `4fa39715-f558-456f-af2e-ae8cd58a2e95` | สมุดพกพา — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/pocket-notebooks/4fa39715.jpg` |

## Math Books (`math-books`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [ ] | Batch 17 | `6c89f0db-8835-4c7e-922e-43f856b218a2` | หนังสือคณิตศาสตร์ — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/math-books/6c89f0db.jpg` |
| [ ] | Batch 17 | `fbb5bb87-fc86-4e03-a4eb-9f2f4bafd799` | หนังสือคณิตศาสตร์ — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/math-books/fbb5bb87.jpg` |
| [ ] | Batch 17 | `a11a7692-b8ba-40f9-aa37-051200cdda98` | หนังสือคณิตศาสตร์ — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/math-books/a11a7692.jpg` |
| [ ] | Batch 17 | `1d69ea23-c71e-414c-8da9-1498f3b42e00` | หนังสือคณิตศาสตร์ — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/math-books/1d69ea23.jpg` |
| [ ] | Batch 18 | `8d6d9be4-89b5-4f9e-8015-d7dd2532979f` | หนังสือคณิตศาสตร์ — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/math-books/8d6d9be4.jpg` |
| [ ] | Batch 18 | `672d41e3-a513-43c5-8b45-4028e05ca25b` | หนังสือคณิตศาสตร์ — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/math-books/672d41e3.jpg` |
| [ ] | Batch 18 | `c7b769e7-7f6b-4b20-9d8a-a72ed97aac50` | หนังสือคณิตศาสตร์ — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/math-books/c7b769e7.jpg` |
| [ ] | Batch 18 | `0d1413cb-c549-4b32-a082-e8e91e75d295` | หนังสือคณิตศาสตร์ — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/math-books/0d1413cb.jpg` |
| [ ] | Batch 19 | `2da06e2b-da47-407d-bd39-57f4d368f5f9` | หนังสือคณิตศาสตร์ — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/math-books/2da06e2b.jpg` |
| [ ] | Batch 19 | `47411046-75dd-455d-be0b-19d654979a74` | หนังสือคณิตศาสตร์ — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/math-books/47411046.jpg` |

## Science Books (`science-books`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [x] | Done | `a82549f3-ab0d-46ab-a407-4f4bb202fbdc` | หนังสือวิทยาศาสตร์ — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/science-books/a82549f3.jpg` |
| [ ] | Batch 19 | `4b97e868-5571-44be-8ee5-25c676c8f160` | หนังสือวิทยาศาสตร์ — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/science-books/4b97e868.jpg` |
| [ ] | Batch 19 | `6c2cc0df-8715-4ada-a790-f783a2a7d83b` | หนังสือวิทยาศาสตร์ — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/science-books/6c2cc0df.jpg` |
| [ ] | Batch 20 | `e8d3d706-7cff-477b-bf8c-f527195779a4` | หนังสือวิทยาศาสตร์ — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/science-books/e8d3d706.jpg` |
| [ ] | Batch 20 | `e8093310-7ff0-4c66-afab-72ad88fe2ba7` | หนังสือวิทยาศาสตร์ — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/science-books/e8093310.jpg` |
| [ ] | Batch 20 | `5a2cc371-2f84-4253-ae81-0588a5b87473` | หนังสือวิทยาศาสตร์ — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/science-books/5a2cc371.jpg` |
| [ ] | Batch 20 | `bf2280e1-4bf5-434c-9a20-33c31ca2b18f` | หนังสือวิทยาศาสตร์ — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/science-books/bf2280e1.jpg` |
| [ ] | Batch 21 | `a1751cfe-9e4a-4a0e-bf5f-32ed7f8e580c` | หนังสือวิทยาศาสตร์ — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/science-books/a1751cfe.jpg` |
| [ ] | Batch 21 | `5f73787b-61bc-4999-97a0-6ce72a99683a` | หนังสือวิทยาศาสตร์ — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/science-books/5f73787b.jpg` |
| [ ] | Batch 21 | `b1b221ef-5f8a-4115-bda7-05bc7c52d479` | หนังสือวิทยาศาสตร์ — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/science-books/b1b221ef.jpg` |

## Social Books (`social-books`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [ ] | Batch 21 | `2531a9ae-acf4-4eba-8cca-09b47b5eeaa9` | หนังสือสังคมศึกษา — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/social-books/2531a9ae.jpg` |
| [ ] | Batch 22 | `84225a39-f25b-42e0-8497-363198e1c2de` | หนังสือสังคมศึกษา — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/social-books/84225a39.jpg` |
| [ ] | Batch 22 | `50cf5cc6-ad16-4cf6-abc5-2a10cff1a242` | หนังสือสังคมศึกษา — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/social-books/50cf5cc6.jpg` |
| [ ] | Batch 22 | `28cf493b-75f1-4bce-b34f-4ad981e98b66` | หนังสือสังคมศึกษา — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/social-books/28cf493b.jpg` |
| [ ] | Batch 22 | `b5186644-bf0c-4fe9-9b93-6f6104e99c08` | หนังสือสังคมศึกษา — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/social-books/b5186644.jpg` |
| [ ] | Batch 23 | `8566c607-1cee-4960-8809-aa38bcb9b64f` | หนังสือสังคมศึกษา — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/social-books/8566c607.jpg` |
| [ ] | Batch 23 | `e098872f-9d8a-4f6f-9c38-4cfb3096e32b` | หนังสือสังคมศึกษา — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/social-books/e098872f.jpg` |
| [ ] | Batch 23 | `cfe64656-7faa-4b80-81f8-e06ec8986298` | หนังสือสังคมศึกษา — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/social-books/cfe64656.jpg` |
| [ ] | Batch 23 | `9b5df6bf-f52c-4f91-a151-44ce061c83e7` | หนังสือสังคมศึกษา — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/social-books/9b5df6bf.jpg` |
| [ ] | Batch 24 | `a4aff0fb-6d8a-494a-93a9-3c158b938491` | หนังสือสังคมศึกษา — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/social-books/a4aff0fb.jpg` |

## History Books (`history-books`) — 10 ชิ้น

| สถานะ | Batch | Product ID | ชื่อสินค้า | Unique Design Spec (สี / วัสดุ / มุมกล้อง) | ไฟล์ปลายทาง |
| :---: | :---: | :--- | :--- | :--- | :--- |
| [ ] | Batch 24 | `1186ad9a-948c-431a-8ab6-6e67caf64e4b` | หนังสือประวัติศาสตร์ — Classic Edition | Dark Emerald & 18K Gold Trim (studio upright) | `/products/generated/history-books/1186ad9a.jpg` |
| [ ] | Batch 24 | `49feede5-434d-41f4-9ccf-7056a82f5f02` | หนังสือประวัติศาสตร์ — Pro Series | Midnight Blue & Brushed Silver (angled 3/4 view) | `/products/generated/history-books/49feede5.jpg` |
| [ ] | Batch 24 | `fe28a615-a9e8-45d7-b70e-6d5a30db4ce9` | หนังสือประวัติศาสตร์ — Minimalist Matte | Matte Charcoal Black & Copper Accent (flat-lay) | `/products/generated/history-books/fe28a615.jpg` |
| [ ] | Batch 25 | `9e26102a-647d-4bb3-a3d9-f63006602535` | หนังสือประวัติศาสตร์ — Royal Gold Trim | Warm Ivory Cream & Forest Green (minimalist pedestal) | `/products/generated/history-books/9e26102a.jpg` |
| [ ] | Batch 25 | `75662034-fee3-4f1e-a49c-eda204f56915` | หนังสือประวัติศาสตร์ — Student Value | Deep Burgundy Wine & Antique Brass (open/gift presentation) | `/products/generated/history-books/75662034.jpg` |
| [ ] | Batch 25 | `44827d90-8023-4a6d-8542-8f7b11385f9a` | หนังสือประวัติศาสตร์ — Studio Craft | Slate Grey & Champagne Gold (macro detail shot) | `/products/generated/history-books/44827d90.jpg` |
| [ ] | Batch 25 | `c76662b5-3344-4098-bacd-61f325f32b0b` | หนังสือประวัติศาสตร์ — Compact Travel | Teal Jade & White Marble (soft daylight studio) | `/products/generated/history-books/c76662b5.jpg` |
| [ ] | Batch 26 | `682d8ce8-e841-4455-ada5-c2d266719b00` | หนังสือประวัติศาสตร์ — Eco Natural | Espresso Brown Leather & Gold Foil (overhead desk setup) | `/products/generated/history-books/682d8ce8.jpg` |
| [ ] | Batch 26 | `d556ca52-7b9b-4ffe-988a-faff8ff7fcc7` | หนังสือประวัติศาสตร์ — Heavy Duty | Sage Green & Natural Wood (eco-minimalist backdrop) | `/products/generated/history-books/d556ca52.jpg` |
| [ ] | Batch 26 | `7fddeccb-a4b5-486a-84bf-ee7306d10e83` | หนังสือประวัติศาสตร์ — Collector Box | Obsidian & Rose Gold Limited Edition (luxury velvet tray) | `/products/generated/history-books/7fddeccb.jpg` |
