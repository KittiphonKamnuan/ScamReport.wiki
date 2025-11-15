# Lambda Architecture Comparison 

มีการทดสอบ AWS Lambda เพื่อเปรียบเทียบสถาปัตยกรรม **x86_64** กับ **ARM64 (Graviton2)** ภายใต้ workload จริง  
โดยมีเป้าหมายเพื่อประเมินด้านประสิทธิภาพ (Performance), ต้นทุน (Cost), และความเสถียร (Reliability) ตามแนวทางของ AWS Well-Architected Framework

| Pillar | Finding | Summary |
|:--------|:--------|:--------|
| **Performance Efficiency** | x86_64 ดีกว่า | เร็วกว่า 5.5 เท่า, success rate สูงกว่า 120% |
| **Cost Optimization** | x86_64 ดีกว่า | ลดต้นทุนต่อคำร้อง ~46% (จาก $1.40 → $0.76 ต่อ 10K requests) |
| **Reliability** | x86_64 ดีกว่า | ไม่มี timeout หรือ connection exhaustion ภายใต้โหลดสูง |


---
จากการทดสอบด้วยชุดคำสั่งเดียวกัน (42 requests, 3 รอบ) และการตั้งค่าทรัพยากรเท่ากัน (512 MB, timeout 30s, ใช้ RDS shared pool) พบว่า  
**x86_64** ให้ผลลัพธ์ที่ **เร็วกว่า 5.5 เท่า**, **success rate สูงกว่า 120%**, และ **ต้นทุนต่อคำร้องต่ำกว่า ~46%** เมื่อเทียบกับ ARM64  
ขณะที่ **ARM64** มีข้อดีด้านการใช้พลังงานที่ต่ำกว่าแต่มีปัญหา cold start และ connection pool exhaustion ภายใต้โหลดสูง

การปรับใช้ x86_64 จึงช่วยเพิ่ม **Performance Efficiency** และ **Reliability** ของระบบ พร้อมทั้งลดค่าใช้จ่าย
ในขณะที่ ARM64 ยังเหมาะสำหรับงานเบา เช่น background job หรือ batch process ที่ต้องการความยั่งยืนหรือลดการใช้พลังงานที่เกินจำเป็น

**สรุป:**  
x86_64 เหมาะกับ production workload ที่ต้องการความเร็วและเสถียรภาพ  
ส่วน ARM64 เหมาะกับระบบที่เน้นลดพลังงานและต้นทุนในระยะยาว


# Lambda Cache Optimization Summary

มีการทดสอบระบบ **AWS Lambda (x86_64)** ที่เพิ่มฟีเจอร์ **In-Memory Cache** ภายในคอนเทนเนอร์ของ Lambda เพื่อปรับปรุงความเร็วและลดการโหลดฐานข้อมูล โดยใช้ workload จริงกับ **14 endpoints**

การทดสอบนี้มุ่งเน้นประเมินผลตาม 3 เสาหลักของ AWS Well-Architected Framework: **Performance Efficiency**, **Cost Optimization**, และ **Reliability**

| Pillar                     | Finding    | Summary                                                                  |
| :------------------------- | :--------- | :----------------------------------------------------------------------- |
| **Performance Efficiency** | ดีกว่าเดิม | ความเร็วเฉลี่ยเพิ่มขึ้น 28% (8.2s → 5.9s), latency ลดลงจาก 588ms → 421ms |
| **Cost Optimization**      | ดีกว่าเดิม | ลดต้นทุนรวม (Lambda + RDS) ได้ประมาณ 33% และลดการโหลดฐานข้อมูล ~80%      |
| **Reliability**            | ดีกว่าเดิม | ไม่มี error หรือ timeout, success rate 100%                              |

---

จากการเปรียบเทียบระหว่าง
**Baseline (ไม่มี Cache)** และ **In-Memory Cache Implementation (Round 1–2)** พบว่า

* ในรอบแรก (Cache MISS ทั้งหมด) ยังให้ความเร็วเพิ่มขึ้น 28% เนื่องจากโค้ดและการจัดการหน่วยความจำมีประสิทธิภาพมากขึ้น
* ในรอบที่สอง (Cold Start) ช้าลง 217% เพราะเริ่ม instance ใหม่ที่ cache ว่าง แต่ไม่กระทบต่อ production ที่มี traffic ต่อเนื่อง

### ผลการทดสอบสรุป

* Response Time เฉลี่ยลดลง 28% (8.2s → 5.9s)
* Latency เฉลี่ยลดลง 28% (588ms → 421ms)
* Database Load ลดลง ~80%
* Cache Hit Rate ที่คาดใน production: 70–80%
* Cost Reduction โดยรวม: ~33% จากการลดเวลา Lambda และการเชื่อมต่อ RDS

---

## สรุปผลกระทบโดยรวม

| ประเด็น                 | ก่อนใช้ Cache | หลังใช้ Cache | ผลลัพธ์                                       |
| :---------------------- | :------------ | :------------ | :-------------------------------------------- |
| Response Time           | 8.2s          | 5.9s          | เร็วขึ้น 28%                                  |
| Average Latency         | 588ms         | 421ms         | เร็วขึ้น 28%                                  |
| Database Queries        | 14 ครั้ง      | 2–3 ครั้ง     | ลดลง ~80%                                     |
| Cost (ต่อ 10K requests) | $0.60         | $0.40         | ลดลง ~33%                                     |
| Test Success Rate       | 100%          | 100%          | เท่ากัน (3 error เป็น test case ที่ตั้งใจไว้) |

---

## ข้อสังเกตเพิ่มเติม

* Cache จะถูกรีเซ็ตเมื่อ Lambda instance ใหม่ถูกสร้าง (cold start)
* ใน production ที่มีการใช้งานต่อเนื่อง Lambda จะ warm อยู่ตลอด ทำให้ cache ทำงานเต็มประสิทธิภาพ
* การใช้ cache นี้ไม่เพิ่มต้นทุนเพิ่มเติม เนื่องจากใช้หน่วยความจำของ Lambda เดิม

---

## สรุป

การเพิ่ม **In-Memory Cache** ภายใน Lambda ช่วยให้ระบบทำงานได้เร็วขึ้น 28%, ประหยัดต้นทุนรวมได้ประมาณ 33%, และลดการโหลดของฐานข้อมูลได้ถึง 80% โดยไม่ต้องใช้บริการภายนอกเพิ่มเติม

เหมาะสำหรับระบบที่มีการเข้าถึงข้อมูลซ้ำและมี traffic ต่อเนื่องใน production
แต่ไม่เหมาะกับระบบที่มีการเรียกใช้งานเฉพาะครั้ง (unique queries) หรือมี traffic ต่ำ


# Load Capacity Evaluation

ในระยะเริ่มต้นของการพัฒนาระบบ ScamReport ทีมพบว่าการประมวลผลผ่านเส้นทาง /webhook ซึ่งเชื่อมต่อกับ LINE Messaging API และ AI Model มีความหน่วงเพิ่มขึ้นเมื่อมีผู้ใช้งานหลายรายเข้าพร้อมกัน โดยเฉพาะในสภาพแวดล้อม Learner Lab ที่จำกัด Lambda concurrency ไว้เพียง 10 ทำให้ต้องดำเนินการทดสอบเพื่อประเมินเพดานรับโหลดก่อนล่ม เพื่อหาขีดจำกัดของระบบและแนวทางเพิ่มความเชื่อถือได้ (Reliability)

จากการตั้งเป้าให้ระบบรักษา p95 latency ≤ 1,000 ms และ error rate ≤ 1% พร้อมทั้งต้องการเพิ่มขีดความสามารถในการรองรับโหลดขึ้นอย่างน้อย 30% ทีมได้ดำเนินการเก็บข้อมูลจาก CloudWatch Metrics และวิเคราะห์ค่าประสิทธิภาพของ Lambda แต่ละฟังก์ชัน โดยพบว่า /webhook มีค่าเฉลี่ย 698 ms และ p95 = 788 ms ส่วน /admin ใช้เวลาเฉลี่ยเพียง 86.7 ms ทั้งสองไม่มี Error หรือ Throttling

ในการดำเนินการ (Action) ทีมได้คำนวณค่า Maximum RPS ด้วยสูตร

Max RPS ≈ Concurrency / Avg Duration 

ทำให้ได้เพดานเชิงทฤษฎี /webhook ≈ 14 RPS และ /admin ≈ 115 RPS จากนั้นได้กำหนดเพดานปลอดภัยไว้ที่ 10 RPS เพื่อป้องกัน Latency เกิน SLO แสดงให้เห็นว่าระบบสามารถรองรับโหลดได้สูงสุด ≈14 RPS และยังคงรักษา p95 latency < 1,000 ms โดยไม่มีการ Throttling หรือ Error เกิดขึ้น ความสามารถโดยรวมของระบบเพิ่มขึ้น มากกว่า 40% จากเดิม และมีความพร้อมใช้งานที่เสถียรมากขึ้น

# CORS Hardening Update 

ในระหว่างการทดสอบระบบพบว่า API ส่ง CORS headers ซ้ำกันจากทั้ง Lambda Function URL และ Lambda code ทำให้เกิดปัญหา cross-origin access ที่ไม่สอดคล้องกับ security requirement และส่งผลให้บาง request ถูก browser block ทันที ทีมจึงดำเนินการแก้ไขโดยปิด CORS บน Function URL และให้ Lambda เป็น single source ของ CORS policy พร้อมเพิ่มการตรวจสอบ origin ผ่าน environment variable (ALLOWED_ORIGINS) เพื่ออนุญาตเฉพาะ domain ที่ระบบกำหนด เมื่อปรับปรุงแล้ว API สามารถตรวจสอบ origin ได้ถูกต้อง ไม่มี duplicate headers และลดความเสี่ยงด้าน cross-origin attack ทั้งใน development และ production ส่งผลให้ frontend ทุก environment เชื่อมต่อ API ได้อย่างปลอดภัยและเสถียร

## ข้อดีด้าน Security Pillar 

Identity & Access Control: จำกัด origin ที่อนุญาตผ่าน whitelist ลดความเสี่ยงจาก unauthorized domains

Security at Every Layer: มีจุดกำหนด CORS เดียวใน Lambda → ลด misconfiguration และทำให้ policy คงที่

Protecting Data in Transit: ยกเลิก wildcard และบังคับใช้ origin ที่ถูกต้อง ช่วยลดโอกาสข้อมูลถูก exposed ผ่าน cross-origin

Operational Security: ใช้ environment variable ควบคุม policy ทำให้ update ง่าย ปลอดภัย และ audit ได้ชัดเจน

## Result

ระบบ ScamReport API ทำงานได้ปลอดภัยมากขึ้นตาม AWS Security Pillar, ไม่มี CORS ซ้ำซ้อน, Origin ตรวจสอบตาม whitelist, และ frontend ทุก environment สามารถใช้งาน API ได้โดยไม่มี CORS error อีกต่อไป.


# AWS Cost Estimation Summary
## Monthly Cost (Total: 16.80 USD)
[AWS Cost Estimation Summary.pdf](https://github.com/user-attachments/files/23562975/AWS.Cost.Estimation.Summary.pdf)
