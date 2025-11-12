# Lambda Architecture Comparison (STAR Summary)

มีการทดสอบ AWS Lambda เพื่อเปรียบเทียบสถาปัตยกรรม **x86_64** กับ **ARM64 (Graviton2)** ภายใต้ workload จริง  
โดยมีเป้าหมายเพื่อประเมินด้านประสิทธิภาพ (Performance), ต้นทุน (Cost), และความเสถียร (Reliability) ตามแนวทางของ AWS Well-Architected Framework

| Pillar | Finding | Summary |
|:--------|:--------|:--------|
| **Performance Efficiency** | x86_64 ดีกว่า | เร็วกว่า 5.5 เท่า, success rate สูงกว่า 120% |
| **Cost Optimization** | x86_64 ดีกว่า | ลดต้นทุนต่อคำร้อง ~46% (จาก $1.40 → $0.76 ต่อ 10K requests) |
| **Reliability** | x86_64 ดีกว่า | ไม่มี timeout หรือ connection exhaustion ภายใต้โหลดสูง |
| **Sustainability** | ARM64 ดีกว่า | ใช้พลังงานต่อ CPU ต่ำกว่า เหมาะกับงานเบา/async |

---
จากการทดสอบด้วยชุดคำสั่งเดียวกัน (42 requests, 3 รอบ) และการตั้งค่าทรัพยากรเท่ากัน (512 MB, timeout 30s, ใช้ RDS shared pool) พบว่า  
**x86_64** ให้ผลลัพธ์ที่ **เร็วกว่า 5.5 เท่า**, **success rate สูงกว่า 120%**, และ **ต้นทุนต่อคำร้องต่ำกว่า ~46%** เมื่อเทียบกับ ARM64  
ขณะที่ **ARM64** มีข้อดีด้านการใช้พลังงานที่ต่ำกว่าแต่มีปัญหา cold start และ connection pool exhaustion ภายใต้โหลดสูง

การปรับใช้ x86_64 จึงช่วยเพิ่ม **Performance Efficiency** และ **Reliability** ของระบบ พร้อมทั้งลดค่าใช้จ่ายตามหลักของ **Cost Optimization Pillar**  
ในขณะที่ ARM64 ยังเหมาะสำหรับงานเบา เช่น background job หรือ batch process ที่ต้องการความยั่งยืนตามแนวทางของ **Sustainability Pillar**

**สรุป:**  
x86_64 เหมาะกับ production workload ที่ต้องการความเร็วและเสถียรภาพ  
ส่วน ARM64 เหมาะกับระบบที่เน้นลดพลังงานและต้นทุนในระยะยาว
