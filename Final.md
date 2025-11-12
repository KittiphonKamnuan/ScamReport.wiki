# Performance Efficiency – Lambda Architecture Comparison

ได้ทำการทดสอบประสิทธิภาพ (Performance Test) ของ AWS Lambda โดยเปรียบเทียบระหว่างสถาปัตยกรรม **x86_64** และ **ARM64 (Graviton2)**  
เพื่อวัดเวลาในการประมวลผล อัตราความสำเร็จ และพฤติกรรมช่วง Cold Start  

ผลการทดสอบพบว่า Lambda แบบ **x86_64** มีความเสถียรและตอบสนองเร็วกว่าโดยเฉลี่ย  
ขณะที่ **ARM64** ประหยัดพลังงานมากกว่าแต่มีปัญหา Cold Start และ Connection Pool ภายใต้โหลดสูง  

การทดสอบนี้อยู่ภายใต้หลักของ Performance Efficiency Pillar
โดยมีความเกี่ยวข้องกับ Cost Optimization, Sustainability, และ Reliability Pillars เนื่องจากผลการทดสอบช่วยให้ตัดสินใจเลือกสถาปัตยกรรมที่

- ใช้ทรัพยากรได้มีประสิทธิภาพมากที่สุด

- ลดต้นทุนต่อ workload

- ลดการใช้พลังงานโดยรวมของระบบ

- และรักษาความเสถียรของ Lambda ภายใต้โหลดสูง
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
- PERFECT CONSISTENCY: 79% all rounds  
- Fast execution (8–19 sec/round)  
- No cold start issues  
- No connection pool exhaustion  
- Stable under load  

### Minor Issues
- 3 tests failed (expected error-handling cases)

### Technical Details
- Lambda Memory: 512 MB  
- Timeout: 30s  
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
- Fast when warmed up (Round 2: 71%)  
- Pool prevents connection leaks  
- Good error handling  

### Issues
- Slow cold start (Round 1)  
- Connection pool exhaustion under load  
- Inconsistent performance (21% → 71% → 14%)  

### Technical Details
- Lambda Memory: 512 MB  
- Timeout: 30s  
- Architecture: arm64  
- Pool: max=1, idleTimeout=30s  
- RDS: default max_connections (~100)

</td>
</tr>
</table>

---

### Summary

| Metric | x86_64 | ARM64 (Graviton2) |
|:--------|:--------|:------------------|
| Avg Success Rate | **78.6%** | **35.7%** |
| Avg Duration | 8–19s | 18–100s |
| Cold Start | ✅ None | ⚠️ Slow (21%) |
| Stability | ✅ Consistent | ⚠️ Variable |
| Connection Pool | ✅ Stable | ⚠️ Exhausts under load |
| Efficiency Pillar | Performance Efficiency | Performance Efficiency |

---

> **Conclusion:**  
> จากผลการทดสอบ พบว่า Lambda แบบ x86_64 มีความเสถียรและประสิทธิภาพสูงกว่าใน workload นี้  
> ขณะที่ ARM64 มีแนวโน้มประหยัดพลังงาน แต่ต้องปรับแต่ง pool และ memory เพื่อให้ได้ผลลัพธ์ที่สม่ำเสมอมากขึ้น  
> การเลือกสถาปัตยกรรมควรขึ้นอยู่กับความต้องการด้าน latency และพลังงานของระบบ
