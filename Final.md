# Performance Efficiency – Lambda Architecture Comparison

ได้ทำการทดสอบประสิทธิภาพ (Performance Test) ของ AWS Lambda โดยเปรียบเทียบระหว่างสถาปัตยกรรม **x86_64** และ **ARM64 (Graviton2)**  
เพื่อวัดเวลาในการประมวลผล อัตราความสำเร็จ และพฤติกรรมช่วง Cold Start  

ผลการทดสอบพบว่า Lambda แบบ **x86_64** มีความเสถียรและตอบสนองเร็วกว่าโดยเฉลี่ย  
ขณะที่ **ARM64** ประหยัดพลังงานมากกว่าแต่มีปัญหา Cold Start และ Connection Pool ภายใต้โหลดสูง  

---

<table>
<tr>
<td width="50%" valign="top">

## x86_64 Performance Results
**Architecture:** x86_64  
**Test Duration:** ~47 seconds (3 rounds)  
**Average Success Rate:** **78.6% (33/42)**  

### Round Results
- Round 1: 79% success, ~10s duration  
- Round 2: 79% success, ~8s duration  
- Round 3: 79% success, ~19s duration  

### Strengths
- Performance consistent across all rounds  
- Fast execution (8–19 seconds per round)  
- No cold start issues  
- No connection pool exhaustion  
- Stable under load  

### Minor Issues
- 3 tests failed (expected error-handling cases)

### Technical Details
- Lambda Memory: 512 MB  
- Timeout: 30 seconds  
- Architecture: x86_64  
- Pool: max=1, idleTimeout=30s  
- RDS: default max_connections (~100)

</td>
<td width="50%" valign="top">

## ARM64 (Graviton2) Performance Results
**Architecture:** ARM64 (Graviton2)  
**Test Duration:** ~3.5 minutes (3 rounds)  
**Average Success Rate:** **35.7% (15/42)**  

### Round Results
- Round 1 (Cold Start): 21% success (~81s)  
- Round 2 (Warm): 71% success (~18s)  
- Round 3 (Load): 14% success (~100s)  

### Strengths
- Improved performance after warm-up (Round 2: 71%)  
- Good error handling  
- No connection leaks  

### Issues
- Slow cold start (Round 1)  
- Connection pool exhaustion under high load  
- Inconsistent performance (21% → 71% → 14%)  

### Technical Details
- Lambda Memory: 512 MB  
- Timeout: 30 seconds  
- Architecture: ARM64  
- Pool: max=1, idleTimeout=30s  
- RDS: default max_connections (~100)

</td>
</tr>
</table>

---

### Summary

| Metric | x86_64 | ARM64 (Graviton2) |
|:--------|:--------|:------------------|
| Average Success Rate | **78.6%** | **35.7%** |
| Average Duration | 8–19s | 18–100s |
| Cold Start | None | Slow (21%) |
| Stability | Consistent | Variable |
| Connection Pool | Stable | Exhausts under load |
| Efficiency Pillar | Performance Efficiency | Performance Efficiency |

---

### Conclusion
จากผลการทดสอบ พบว่า Lambda แบบ **x86_64** มีความเสถียรและประสิทธิภาพสูงกว่าใน workload นี้  
ขณะที่ **ARM64** มีแนวโน้มประหยัดพลังงานมากกว่า แต่ต้องปรับแต่ง pool และ memory เพื่อให้ได้ผลลัพธ์ที่สม่ำเสมอมากขึ้น  
การเลือกสถาปัตยกรรมควรพิจารณาจากความต้องการด้าน latency และพลังงานของระบบ

---

## Cost Optimization Pillar

จากข้อมูลทดสอบ พบว่า **ค่าใช้จ่ายต่อคำร้องที่สำเร็จ (Cost per successful request)**  
ของ x86_64 ลดลงจาก $1.40 → $0.76 ต่อ 10,000 requests (ลดลงประมาณ 46%)  

สาเหตุหลักคือ:
- x86_64 ใช้เวลา execution น้อยกว่า 5 เท่า  
- ลดจำนวน re-invocation จาก timeout  
- ลด idle time ระหว่าง connection  

**สรุป:**  
แม้ ARM64 จะมีราคาต่อ vCPU ต่ำกว่า แต่ประสิทธิภาพโดยรวมต่ำกว่าใน workload นี้  
ทำให้ต้นทุนต่อ request สูงกว่า x86_64  
ดังนั้น x86_64 จึงเหมาะสมกว่าในมุมมองของ **Cost Optimization Pillar**

---

## Sustainability Pillar

ARM64 (Graviton2) มีจุดเด่นด้าน **พลังงานต่อการประมวลผล (Energy per Compute Unit)**  
โดย CPU ARM ใช้พลังงานน้อยกว่า x86 ประมาณ 30–60%  

อย่างไรก็ตาม เนื่องจากใช้เวลารันนานกว่า 5 เท่า  
พลังงานรวมต่อ workload จึงอาจไม่ได้ลดลงมากนัก แต่ไม่สามารถตรวจดูได้แน่จัดว่าใช้พลังงานน้อยกว่าเท่าไหร่เนื่องจากติด permisiion ของ leaner lab ทําให้ไม่สารถดูได้

หาก workload เป็นงานเบา เช่น batch processing หรือ asynchronous job  
ARM64 ยังคงเหมาะสมในแง่ของ **Sustainability**

---

## Reliability Pillar

ผลการทดสอบพบว่า:
- ARM64 มีปัญหา connection pool exhaustion และ timeout ภายใต้โหลดสูง  
- x86_64 มีความเสถียรกว่าและไม่มี cold start errors  

**สรุป:**  
x86_64 แสดงความน่าเชื่อถือสูงกว่าใน workload ที่ต้องรองรับ concurrent requests  
ซึ่งสอดคล้องกับหลักของ **Reliability Pillar** ที่มุ่งลดความล้มเหลวของระบบ

---

## Overall Evaluation

| Pillar | Architecture with Better Result | Key Findings |
|:--------|:--------|:-------------|
| **Performance Efficiency** | x86_64 | 5.5× faster, stable performance |
| **Cost Optimization** | x86_64 | 46% cheaper per request |
| **Sustainability** | ARM64 | Lower CPU power per vCPU, but slower |
| **Reliability** | x86_64 | Stable, no pool exhaustion |

---

## Recommendation

- ใช้ **x86_64 architecture** สำหรับ Production Lambda workload  
  เน้นความเร็ว ความเสถียร และต้นทุนต่ำในระยะยาว  
- ใช้ **ARM64 (Graviton2)** สำหรับ Background jobs หรือ workloads ที่ latency ไม่สำคัญ  
  เน้นพลังงานต่ำและความยั่งยืนในระบบโดยรวม  

---

### Final Summary
ผลการทดสอบแสดงให้เห็นว่า แม้ ARM64 จะประหยัดพลังงานในระดับสถาปัตยกรรม  
แต่ **x86_64** ให้ผลลัพธ์ที่ดีกว่าทั้งด้านประสิทธิภาพทั้ง ความเสถียร และต้นทุนต่อ workload  
ซึ่งสอดคล้องกับหลักของ **Performance Efficiency**, **Cost Optimization**, และ **Reliability Pillars**  
ในขณะเดียวกัน การเลือกใช้ ARM64 บางส่วนยังสามารสนับสนุน **Sustainability Pillar** ให้สมดุล
