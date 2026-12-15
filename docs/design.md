# Design: N-channel JFET Self-Bias DC Q-point (Python CLI PoC)

## สถานะ
- สถานะ: **อนุมัติแล้วโดยเจ้าของโปรเจกต์ (A+curve, P2)** (ยังไม่เขียนโค้ด)
- ผู้ทบทวน: AI (reviewer) — ผู้อนุมัติการตัดสินใจ: เจ้าของโปรเจกต์
- อ้างอิงสโคปตั้งต้น: `docs/ideas.md`
- ข้อจำกัดโปรเจกต์: งานรายบุคคล, Lab 5 ทำได้ภายใน 3 ชั่วโมง, ไม่คัดลอก/แก้ repo BJT เก่า, ไม่ใช้ web framework/ngspice; ใช้ `matplotlib` เฉพาะกรณีที่จำเป็นสำหรับพล็อตกราฟ (dependency ภายนอกเดียวที่อนุญาต)

## 1) เป้าหมาย
สร้างสคริปต์ Python ไฟล์เดียว (`.py`) สำหรับวิเคราะห์จุดทำงาน DC (Q-point) ของวงจร N-channel JFET แบบ Self-Bias โดยคำนวณจากสมการ Shockley ร่วมกับ self-bias line และรายงานผลแบบตรวจสอบย้อนกลับได้ (PASS/FAIL รายเงื่อนไข) พร้อมแสดงกราฟ transfer curve 1 รูปและจุด Q-point 1 จุด

## 2) Requirements (ผู้ใช้กำหนด)

### Problem Statement
- ต้องการหาความสัมพันธ์ ID–VGS และ Q-point อย่างตรวจสอบได้

### Functional Requirements
- **FR-01:** รับ `IDSS` และ `VP` เพื่อนำไปสร้างชุดข้อมูล Transfer Curve
- **FR-02:** รับ `IDSS` และ `VP` เพื่อนำคำนวณหา `VGS`
- **FR-03:** `IG = 0` เสมอ

### Non-functional Requirements
- มีหน่วยชัดเจน และไม่แสดงผลสำเร็จหากป้อนค่าผิด
- ตรวจสอบความถูกต้องก่อนการแสดงค่า

### Acceptance Criteria
- กรณี `VGS = 0` ต้องได้ `ID = IDSS`
- กรณี `VGS = VP` ต้องได้ `ID = 0`
- กรณี `VGS = 0.5VP` ต้องได้ `ID = IDSS/4`
- กรณี `VGS = 0.3VP` ต้องได้ `ID = IDSS/2`

### Out-of-Scope
- AC analysis, MOSFET, Web UI และ SPICE

> **Reviewer note (AI):** FR-02 ระบุรับแค่ `IDSS, VP` เพื่อหา `VGS` แต่การหา Q-point แบบ self-bias จริงต้องใช้ `VDD, RD, RS` และแก้ร่วมกับ `VGS = -ID*RS` ด้วย (สอดคล้องข้อ 4-6). Acceptance Criteria เป็นจุดตรวจสูตร Shockley; `VGS = 0.5VP -> ID = IDSS/4` ถูกต้องตาม `ID=IDSS*(1-VGS/VP)^2` แต่ `VGS = 0.3VP -> ID = IDSS/2` ให้ค่า `0.49*IDSS` ตามสูตรเดียวกัน (ไม่ใช่ `0.5*IDSS` พอดี) จึงควรยืนยันตัวเลขก่อนใช้เป็นเกณฑ์ทดสอบอัตโนมัติ.

## 3) ขอบเขต (ล็อกแล้ว)
- **A+curve (อนุมัติแทน A เดิม):** สคริปต์ Python ไฟล์เดียว (`.py`) เป็น CLI PoC, กำหนดอินพุตเป็นค่าคงที่ด้านบนไฟล์, พิมพ์รายงาน F1 ทาง CLI, และแสดงกราฟ 1 รูป
- **A1:** “สร้างวงจร” หมายถึงการวิเคราะห์/จำลองด้วย Python เท่านั้น (ไม่ต่อฮาร์ดแวร์)
- **กราฟที่อนุมัติ (P2):** แสดงหน้าต่างกราฟอย่างเดียว (ไม่บันทึก PNG) โดยมี 1 transfer curve (Shockley) + 1 self-bias load line + 1 จุด Q-point ที่ผ่าน E1
- **ไม่อยู่ในขอบเขตเวอร์ชันนี้:** web UI, ngspice, interactive prompt ซับซ้อน, ไฟล์ notebook แยก, dependency นอกเหนือจาก `matplotlib` (สำหรับพล็อต)

## 4) อินพุต/เอาต์พุต

### อินพุต (กำหนดค่าด้านบนสคริปต์, หน่วยตายตัว)
| ตัวแปร | ความหมาย | หน่วย | ข้อกำหนด |
|---|---|---:|---|
| `IDSS_mA` | กระแส drain อิ่มตัวสูงสุดที่ `VGS=0` | mA | `> 0` |
| `VP_V` | Pinch-off voltage (N-channel) | V | `< 0` |
| `VDD_V` | แรงดันเลี้ยง DC | V | `> 0` |
| `RD_ohm` | ตัวต้านทาน drain | Ω | `>= 0` |
| `RS_ohm` | ตัวต้านทาน source (self-bias) | Ω | `> 0` |

ตัวแปรที่ไม่ใช้ใน DC Q-point calculation เวอร์ชันนี้: `RG, RL, C1, C2, CS` (สมมติ gate current DC ≈ 0 และ C เป็น coupling/bypass)

### เอาต์พุต CLI report (F1)
1. อินพุตที่ใช้ (`IDSS_mA, VP_V, VDD_V, RD_ohm, RS_ohm`)
2. ผลคำนวณ Q-point (เมื่อมีรากที่ผ่าน): `IDQ_mA, VGSQ_V, VDSQ_V, VD_V, VS_V`
3. ผลตรวจรายเงื่อนไข (PASS/FAIL พร้อมค่าที่ใช้ตรวจ): `input_validation`, `physical_range`, `saturation (D1)`
4. สรุป `OVERALL: PASS` หรือ `OVERALL: FAIL`
5. หากไม่พบจุดทำงานที่ถูกต้อง หรือมีมากกว่า 1 รากผ่าน: แสดงรากผู้สมัครและเหตุผลที่คัดออก/เตือน

### เอาต์พุตกราฟ (P2)
- แสดงหน้าต่างกราฟ 1 รูป (matplotlib)
- เนื้อหากราฟขั้นต่ำ: **1 transfer curve** (`ID` vs `VGS` จาก Shockley) + **self-bias load line** (`VGS = -ID*RS`) + **1 จุด Q-point** เฉพาะกรณีที่ E1 เลือกได้ 1 จุดที่ผ่าน
- ถ้าไม่พบ Q-point ที่ผ่าน: ไม่ mark Q-point และรายงานสาเหตุใน CLI (ไม่แสดงผลสำเร็จ)

## 5) แบบจำลองและสมการ (C1, D1)

### Convention หน่วย (C1)
- แปลงกระแสเป็นแอมแปร์ตอนคำนวณ: `ID_A = ID_mA / 1000`, `IDSS_A = IDSS_mA / 1000`
- ใช้ `RD_ohm`, `RS_ohm`, `V` ตรง ๆ ในการคำนวณ
- แปลงกลับเป็น mA ตอนแสดงผล: `IDQ_mA = IDQ_A * 1000`

### สมการหลัก
- Shockley (ช่วงใช้งาน `VP_V <= VGS_V <= 0`): `ID = IDSS * (1 - VGS/VP)^2`
- Self-bias DC (N-channel, `VG ≈ 0`, `IG = 0`): `VGS = -ID * RS`
- แทนค่า `VGS` ใน Shockley (หน่วย A, V, Ω): `ID = IDSS * (1 + (RS/VP) * ID)^2`
- สมการกำลังสอง: `Aq*ID^2 + Bq*ID + Cq = 0` โดย `Aq = IDSS*(RS/VP)^2`, `Bq = 2*IDSS*(RS/VP) - 1`, `Cq = IDSS`
- ค่าจุดทำงาน: `VGSQ_V = -IDQ_A*RS_ohm`, `VS_V = IDQ_A*RS_ohm`, `VD_V = VDD_V - IDQ_A*RD_ohm`, `VDSQ_V = VDD_V - IDQ_A*(RD_ohm + RS_ohm)`

### เกณฑ์ Saturation (D1)
- `VDSQ_V >= VGSQ_V - VP_V` (เทียบเท่า `VGD_V <= VP_V`, สำหรับ N-channel `VP_V < 0`)

## 6) กติกาตรวจสอบและคัดเลือกคำตอบ (E1)
1. ตรวจอินพุตเบื้องต้น: `IDSS_mA>0`, `VP_V<0`, `VDD_V>0`, `RD_ohm>=0`, `RS_ohm>0` (ไม่ผ่าน = FAIL และไม่สรุปผลสำเร็จ)
2. แก้สมการกำลังสองเพื่อหาราก `ID_A` (0/1/2 ราก)
3. สำหรับแต่ละราก คำนวณค่าจุดทำงานและตรวจ:
   - `physical_range`: `0 < IDQ_mA < IDSS_mA` และ `VP_V < VGSQ_V < 0`
   - `saturation (D1)`: `VDSQ_V >= VGSQ_V - VP_V`
4. การเลือกผล:
   - ผ่าน 1 ราก: เลือกเป็น Q-point และ `OVERALL: PASS`
   - ไม่ผ่านเลย: `OVERALL: FAIL` พร้อมเหตุผลคัดออก
   - ผ่านมากกว่า 1 ราก (เคสพิเศษ): รายงานเตือนและแสดงรากที่ผ่านทั้งหมด (ไม่เดาค่าเดียว, ไม่ mark Q-point อัตโนมัติ)

## 7) Data Flow Diagram (ง่าย ตามสเปกที่อนุมัติ)

```mermaid
flowchart LR
    IN[Input\nIDSS_mA, VP_V, VDD_V, RD_ohm, RS_ohm] --> VAL[Validation\nตรวจอินพุต + หน่วย]
    VAL -->|invalid| WARN[Warning / Report\nแสดงเหตุผล FAIL\nไม่แสดงผลสำเร็จ]
    VAL -->|valid| TM[Transfer Model\nShockley: สร้างข้อมูล ID-VGS]
    VAL -->|valid| SB[Self-Bias Solver\nแก้ Q-point + ตรวจช่วง/ saturation]
    TM --> PLOT[Plot\n1 transfer curve + load line + 1 Q-point]
    SB -->|valid Q-point| PLOT
    SB -->|no valid Q-point| WARN
    SB --> RPT[Report F1\nค่า Q-point + PASS/FAIL]
    VAL --> RPT
    RPT --> OUT[CLI Output]
    PLOT --> OUT2[Plot Window P2]
```

### ตรวจ Diagram (Reviewer)
- มีโมดูลครบตามที่กำหนด: **Input, Validation, Transfer Model, Self-Bias Solver, Plot, Warning** (ไม่มีฟีเจอร์เพิ่ม)
- โฟลว์สอดคล้อง design: รับอินพุต → ตรวจความถูกต้องก่อนคำนวณ/แสดงผล → สร้าง transfer curve จาก Shockley → แก้ self-bias Q-point พร้อมตรวจ physical range/saturation (D1/E1) → แสดงกราฟ P2 และรายงาน F1
- กรณีอินพุตผิดหรือไม่มี Q-point ที่ถูกต้อง: ไปทาง Warning/Report และไม่แสดงผลสำเร็จ

## 8) คำอธิบายหน้าที่แต่ละโมดูล

| โมดูล | หน้าที่ | อินพุต (หน่วย) | เอาต์พุต |
|---|---|---|---|
| Input | กำหนดค่าคงที่ของวงจร/อุปกรณ์สำหรับการคำนวณ (หน่วยชัดเจน) | `IDSS_mA, VP_V, VDD_V, RD_ohm, RS_ohm` | ชุดค่าอินพุต |
| Validation | ตรวจความถูกต้องก่อนคำนวณ/แสดงผล (`IDSS>0, VP<0, VDD>0, RD>=0, RS>0`) | ค่าอินพุตจาก Input | PASS หรือรายการเหตุผล FAIL |
| Transfer Model | สร้างข้อมูลเส้นโค้ง ID–VGS ตาม Shockley `ID = IDSS*(1-VGS/VP)^2` ช่วง `VP..0` | `IDSS_mA, VP_V` | จุดกราฟ transfer curve (`VGS_V`, `ID_mA`) |
| Self-Bias Solver | แปลงหน่วย C1, แก้สมการ self-bias (`VGS=-ID*RS`) ร่วมกับ Shockley, คำนวณ Q-point และตรวจ physical range + saturation D1 ตาม E1 | อินพุตที่ผ่าน validation | ผู้สมัคร/Q-point + สถานะ PASS/FAIL + เหตุผล |
| Plot | แสดงหน้าต่างกราฟ 1 รูป (P2): transfer curve + self-bias line + จุด Q-point (เฉพาะกรณีผ่าน) | จุดกราฟ + ผล Q-point | หน้าต่างกราฟ |
| Warning | แจ้งเตือน/รายงานเมื่ออินพุตผิดหรือไม่มีจุดทำงานที่ถูกต้อง พร้อมเหตุผล | เหตุผลจาก Validation/Solver | ข้อความ FAIL/Warning ในรายงาน (ไม่สรุปสำเร็จ) |

## 9) สมมติฐาน/ความเสี่ยง
- ใช้โมเดล JFET ideal (Shockley) ไม่รวมอุณหภูมิ/พารามิเตอร์อันดับสอง/AC
- สมมติ DC self-bias: `VG ≈ 0`, `IG = 0`, ไม่เกิด forward bias ที่ gate-source
- ความเสี่ยงหลักคือความสับสนหน่วย/เครื่องหมายของ `VP` จึงล็อก C1/D1 และใส่หน่วยในชื่อค่า/รายงาน
- `matplotlib` ใช้เฉพาะฟังก์ชันพล็อต (P2) เพื่อให้ส่วนคำนวณยังทดสอบแยกได้
- ไม่คัดลอกหรือแก้โค้ดจาก repository BJT เก่า

Design reviewed and approved by me
