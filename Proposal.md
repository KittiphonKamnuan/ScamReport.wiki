<html><head></head><body><h1>ScamReport - AI-Powered Complaint Management System</h1>
<h2>Project Overview</h2>
<h2>สมาชิกในทีม</h2>

| ชื่อ-สกุล | รหัสนักศึกษา | GitHub Account | Role |
|---------------|----------------|------------------|---------|
| กิตติธัช เด่นสกุลประเสริฐ | 6609650079 | [@Kittithatdensakulprasert](https://github.com/Kittithatdensakulprasert) | Backend Developer |
| พิรญาณ์ เอนอ่อน | 6609650087 | [@Creampiraya](https://github.com/Creampiraya) | Security Lead |
| กิตติภณ คำนวล | 6609650186 | [@KittiphonKamnuan](https://github.com/KittiphonKamnuan) | Project Manager |
| ณัฏฐ์ ศรีสุวรรณกุล | 6609650327 | [@Nattsrisuwankul](https://github.com/Nattsrisuwankul) | DevOps Engineer |
| ธนกฤต พิบูลย์สวัสดิ์ | 6609650400 | [@Thanakritpiboonsawat](https://github.com/Thanakritpiboonsawat) | DevOps Engineer |
| พชร พรพงศ์ | 6609650509 | [@Phachara6609650509](https://github.com/Phachara6609650509) | Frontend Developer |
<hr>
<h3>Problem Statement</h3>
<p>ปัจจุบันรายการ <strong>สถานีประชาชน</strong> ของ ThaiPBS ได้รับเรื่องร้องเรียนเกี่ยวกับกลโกงจากประชาชนผ่านช่องทาง Line Official Account (Line OA) เป็นจำนวนมาก ซึ่งข้อความที่ส่งเข้ามามีทั้งความยาว เนื้อหา และรายละเอียดที่หลากหลาย ทำให้แอดมินผู้ดูแลต้องรับภาระในการคัดกรองข้อความจำนวนมาก นำมารวมเรียบเรียงเป็นพารากราฟสำหรับจัดเก็บลงฐานข้อมูลและไฟล์ Excel รวมถึงต้องจัดลำดับความสำคัญของเรื่องราวเพื่อส่งต่อให้นักข่าวนำไปสืบค้นและผลิตรายการ</p>
<p>กระบวนการดังกล่าวใช้เวลานาน มีความซ้ำซ้อน และเสี่ยงต่อการตกหล่นของข้อมูลสำคัญ ส่งผลให้การตอบสนองต่อปัญหาของประชาชนล่าช้าและไม่ทันต่อสถานการณ์</p>
<p><strong>ความต้องการหลักของโครงการ</strong> คือการพัฒนาระบบหรือแนวทางที่ช่วยสนับสนุนการคัดกรองและจัดการข้อมูลร้องเรียนให้มีความถูกต้อง รวดเร็ว และลดภาระงานของแอดมิน เพื่อให้นักข่าวและทีมงานสามารถนำข้อมูลไปใช้ได้อย่างมีประสิทธิภาพและทันเวลา</p>
<hr>
<h2>Objectives</h2>
<h3>สำหรับแอดมิน/ทีมงานคัดกรอง</h3>
<ul>
<li>ระบบ AI/Rule-based ในการจัดหมวดหมู่คดี (เช่น ฉ้อโกง, ปัญหากฎหมาย, แจ้งเบาะแส)</li>
<li>มีระบบตรวจจับ Pattern ที่ซ้ำบ่อย</li>
<li>ลดภาระงานแอดมิน โดยให้ระบบช่วยคัดกรองเบื้องต้น</li>
<li>ลดเวลาเฉลี่ยในการตรวจสอบเรื่องร้องเรียน จากหลายนาทีให้น้อยลงเป็นวินาที</li>
<li>มี Dashboard รวมสถิติ เช่น จำนวนเคส, หมวดหมู่, ความเร่งด่วน</li>
</ul>
<h3>สำหรับนักข่าว/สื่อมวลชน</h3>
<ul>
<li>ได้รับข้อมูลที่คัดกรองแล้ว มีความถูกต้อง/น่าเชื่อถือมากขึ้น</li>
<li>ข้อมูลที่พร้อมนำไปทำข่าวได้ทันที</li>
<li>ลดความล่าช้าในการนำเสนอข่าวจากการคัดกรอง</li>
</ul>
<h3>ด้านระบบ & คุณภาพ</h3>
<ul>
<li>เพิ่มความถูกต้อง (Accuracy) ของการคัดกรองข่าว/คดี</li>
<li>รองรับการใช้งานพร้อมกันของผู้ใช้จำนวนมาก (Scalability)</li>
<li>ลด Delay ในการส่งต่อข้อมูลจากประชาชน → แอดมิน → นักข่าว/หน่วยงาน</li>
</ul>
<hr>
<h2>Initial Architecture Diagram</h2>
<ul>
<img width="1261" height="600" alt="image" src="https://github.com/user-attachments/assets/f00da550-b43e-4728-9da5-ba8e0c37c71f" />
</ul>
<hr>
<h2>Stakeholders</h2>
<h3>ผู้ร้องเรียน</h3>
<ul>
<li>ต้องการช่องทางที่ใช้ง่ายในการแจ้งปัญหากลโกง</li>
<li>คาดหวังให้เรื่องราวของตนถูกคัดเลือกและนำเสนอ</li>
</ul>
<h3>แอดมิน Line OA / ผู้ประสานงาน</h3>
<ul>
<li>เป็นผู้รับผิดชอบตรวจสอบและคัดกรองข้อความ</li>
<li>ต้องการเครื่องมือช่วยลดภาระงานและเพิ่มประสิทธิภาพ</li>
</ul>
<h3>นักข่าว / ทีมรายการสถานีประชาชน</h3>
<ul>
<li>ต้องการข้อมูลที่ถูกคัดกรองแล้ว พร้อมสรุปเนื้อหาเพื่อใช้ทำข่าว</li>
<li>ต้องได้รับข้อมูลอย่างรวดเร็วและครบถ้วน</li>
</ul>
<h3>องค์กร ThaiPBS</h3>
<ul>
<li>ต้องการสร้างความเชื่อมั่นและตอบสนองต่อปัญหาสังคมได้ทันท่วงที</li>
<li>ต้องรักษาภาพลักษณ์และความน่าเชื่อถือของสื่อสาธารณะ</li>
</ul>
<h3>ผู้ชม/ประชาชนทั่วไป</h3>
<ul>
<li>ได้รับข้อมูลข่าวสารเกี่ยวกับกลโกงที่ถูกต้องและเป็นประโยชน์</li>
<li>เพิ่มการรับรู้เพื่อป้องกันตนเองไม่ให้ตกเป็นเหยื่อ</li>
</ul>
<hr>
<h2>Business Requirements</h2>
<h3>1. สำหรับแอดมิน/ทีมงานคัดกรอง</h3>
<ul>
<li>ระบบ AI/Rule-based ในการจัดหมวดหมู่คดี (เช่น ฉ้อโกง, ปัญหากฎหมาย, แจ้งเบาะแส)</li>
<li>มีระบบตรวจจับ Pattern ที่ซ้ำบ่อย</li>
<li>ลดภาระงานแอดมิน โดยให้ระบบช่วยคัดกรองเบื้องต้น</li>
<li>ลดเวลาเฉลี่ยในการตรวจสอบเรื่องร้องเรียน จากหลายนาทีให้น้อยลงเป็นวินาที</li>
<li>มี Dashboard รวมสถิติ เช่น จำนวนเคส, หมวดหมู่, ความเร่งด่วน</li>
</ul>
<h3>2. สำหรับนักข่าว/สื่อมวลชน</h3>
<ul>
<li>ได้รับข้อมูลที่คัดกรองแล้ว มีความถูกต้อง/น่าเชื่อถือมากขึ้น</li>
<li>ข้อมูลที่พร้อมนำไปทำข่าวได้ทันที</li>
<li>ลดความล่าช้าในการนำเสนอข่าวจากการคัดกรอง</li>
</ul>
<h3>3. ด้านระบบ &amp; คุณภาพ</h3>
<ul>
<li>เพิ่มความถูกต้อง (Accuracy) ของการคัดกรองข่าว/คดี</li>
<li>รองรับการใช้งานพร้อมกันของผู้ใช้จำนวนมาก (Scalability)</li>
<li>ลด Delay ในการส่งต่อข้อมูลจากประชาชน → แอดมิน → นักข่าว/หน่วยงาน</li>
</ul>
<hr>
<h2>Assumptions (สมมติฐาน)</h2>
<h3>1. ผู้ใช้งานสามารถการเข้าถึงอินเทอร์เน็ตและเข้าใช้งาน Line ได้</h3>
<ul>
<li>ต้องมีอินเตอร์เน็ตและมีแอพพลิเคชั่น Line เพื่อแจ้งเบาะแสหรือข้อมูลผ่าน Line OA ได้</li>
</ul>
<h3>2. ต้องมีงบประมาณและทรัพยากรระบบที่เพียงพอ</h3>
<ul>
<li>การดำเนินการงานต้องมีเครดิตสำหรับใช้ AWS service เพียงพอ</li>
</ul>
<h3>3. เก็บข้อมูลผู้ใช้เพื่อนำไปเผยแพร่ในแหล่งข่าว</h3>
<ul>
<li>ผู้ใช้ยินยอมให้เผยแพร่ข้อมูลให้สามารถนำไปทำข่าวได้ และเป็นไปตามกฎหมาย PDPA</li>
</ul>
<h3>4. สามารถนำ AI เข้ามาใช้ในระบบได้</h3>
<ul>
<li>นำ AI เข้ามาช่วยในการแบ่งแยก case (การฉ้อโกง, ปัญหาทางกฎหมาย) และหา pattern ที่ซ้ำเพื่อช่วยประหยัดเวลาในการดำเนินการ</li>
</ul>
<h3>5. สามารถนำข้อความของผู้ใช้งานมาเรียงเป็นเอกสารได้</h3>
<ul>
<li>สามารถนำข้อความของผู้ใช้งานมาสรุปและจัดรูปแบบเป็นรายงานสำหรับนักข่าวได้ เพื่อช่วยลดประหยัดแรงในการทำงานของแอดมิน</li>
</ul>
<hr>
<h2>Constraints (ข้อจำกัด)</h2>
<h3>1. ข้อจำกัดทางกฎหมาย (Legal Constraints)</h3>
<ul>
<li>ต้องสอดคล้องกับ PDPA/กฎหมายคุ้มครองข้อมูลส่วนบุคคล (ข้อมูลผู้ร้องเรียนต้องปลอดภัยและไม่รั่วไหล)</li>
</ul>
<h3>2. ข้อจำกัดด้านทรัพยากร (Resource Constraints)</h3>
<ul>
<li>ทีมพัฒนามีจำนวนจำกัดและงบประมาณสำหรับ AWS มีไม่มากและมีจำกัด</li>
</ul>
<h3>3. ข้อจำกัดด้านเวลา (Time Constraints)</h3>
<ul>
<li>ระบบต้องเสร็จภายในกรอบเวลาที่กำหนด (เสร็จภายใน 1 เทอม)</li>
</ul>
<h3>4. ข้อจำกัดด้านภาษาและการเข้าถึง (Accessibility Constraints)</h3>
<ul>
<li>เริ่มแรกอาจจะรองรับแค่ภาษาไทยเท่านั้น ภาษาถิ่นอาจจะต้องพัฒนาเพิ่ม</li>
</ul>
<h3>5. ข้อจำกัดด้านคุณภาพข้อมูล (Data Quality Constraints)</h3>
<ul>
<li>ข้อมูลที่ส่งมาอาจไม่ครบถ้วน, มีการสะกดผิด, หรือเป็นข้อมูลเท็จ</li>
<li>ระบบต้องสามารถ validate และ flag ข้อมูลที่น่าสงสัยได้</li>
</ul>
<hr>
<h2>AWS Well-Architected Framework</h2>
<h3>1. ความเป็นเลิศด้านการปฏิบัติงาน (Operational Excellence)</h3>
<p><strong>แนวทาง:</strong> พัฒนาระบบ <strong>Automation</strong> เพื่อลดงานซ้ำซ้อนของแอดมิน</p>
<p><strong>ตัวอย่าง:</strong></p>
<ul>
<li><strong>ระบบมอนิเตอร์ริ่ง (Monitoring):</strong> ติดตามสถานะการทำงานของระบบแบบเรียลไทม์ และแจ้งเตือนทันทีเมื่อเกิดข้อผิดพลาด</li>
<li><strong>แดชบอร์ด:</strong> แสดงผลการทำงาน เช่น จำนวนข้อความที่เข้ามาในแต่ละวัน, ประเภทกลโกงที่พบบ่อย</li>
</ul>
<h3>2. ความปลอดภัย (Security)</h3>
<p><strong>แนวทาง:</strong> ปกป้องข้อมูลส่วนบุคคลของประชาชน และป้องกันการเข้าถึงจากบุคคลทั่วไป</p>
<p><strong>ตัวอย่าง:</strong></p>
<ul>
<li><strong>การจัดการสิทธิ์ (IAM):</strong> ใช้บริการอย่าง <strong>IAM</strong> เพื่อกำหนดและจัดการสิทธิ์ให้แก่แอดมินและทีมงาน เช่น กำหนดให้แอดมินสามารถดูและแก้ไขข้อมูลได้ แต่ให้นักข่าวสามารถดูได้อย่างเดียว</li>
<li><strong>การยืนยันตัวตน (Authentication):</strong> ใช้บริการอย่าง <strong>Amazon Cognito</strong> หรือระบบที่คล้ายกัน เพื่อยืนยันตัวตนของผู้ใช้งาน (Admin) ที่ได้รับอนุญาตเท่านั้น</li>
<li><strong>การเข้ารหัส:</strong> ใช้การเข้ารหัสแบบ <strong>SSL/TLS</strong> เพื่อปกป้องข้อมูลระหว่างการส่ง (Data in Transit) และใช้ <strong>AES-256</strong> เพื่อเข้ารหัสข้อมูลที่จัดเก็บ (Data at Rest) ในฐานข้อมูล</li>
</ul>
<h3>3. ความน่าเชื่อถือ (Reliability)</h3>
<p><strong>แนวทาง:</strong> ทำให้ระบบทำงานได้ต่อเนื่องและข้อมูลไม่สูญหาย</p>
<p><strong>ตัวอย่าง:</strong></p>
<ul>
<li><strong>ความพร้อมใช้งานสูง (High Availability):</strong> ติดตั้งระบบบน <strong>Availability Zones (AZs)</strong> ที่แตกต่างกันใน Cloud เพื่อให้หาก AZ หนึ่งล่ม ระบบจะยังคงทำงานได้ตามปกติใน AZ อื่น</li>
<li><strong>การสำรองข้อมูล (Backup):</strong> สำรองข้อมูลอย่างสม่ำเสมอ และมี <strong>แผนกู้คืนระบบฉุกเฉิน (Disaster Recovery Plan)</strong> ที่ชัดเจน</li>
</ul>
<h3>4. ประสิทธิภาพ (Performance Efficiency)</h3>
<p><strong>แนวทาง:</strong> ประมวลผลข้อความจำนวนมากได้อย่างรวดเร็ว</p>
<p><strong>ตัวอย่าง:</strong></p>
<ul>
<li><strong>การปรับขนาดอัตโนมัติ (Autoscaling):</strong> ใช้เทคโนโลยี <strong>Serverless Architecture</strong> (เช่น AWS Lambda) ที่จะเพิ่มหรือลดกำลังประมวลผลให้โดยอัตโนมัติตามปริมาณข้อความ</li>
</ul>
<h3>5. ต้นทุน (Cost Optimization)</h3>
<p><strong>แนวทาง:</strong> ใช้ทรัพยากรอย่างคุ้มค่า</p>
<p><strong>ตัวอย่าง:</strong></p>
<ul>
<li><strong>จ่ายตามการใช้งานจริง (Pay-as-you-go):</strong> เลือกใช้บริการ Cloud ที่คิดค่าใช้จ่ายตามปริมาณที่ใช้จริง (เช่น Serverless) เพื่อลดต้นทุน</li>
<li><strong>การจัดการพื้นที่จัดเก็บข้อมูล:</strong> ย้ายข้อมูลเก่าที่ไม่ค่อยได้ใช้งานไปเก็บใน <strong>Storage Tier</strong> ที่มีราคาถูกกว่า</li>
</ul>
<hr>
<h2>Development Roadmap</h2>
<h3>Checkpoint #1: Performance &amp; AI Prototype</h3>
<p><strong>Focus:</strong> การทดสอบความสามารถของ AI และฐานข้อมูล (Database)</p>
<p><strong>Development:</strong></p>
<ul>
<li>สร้าง Prototype เชื่อมต่อ <strong>Database (RDS/DynamoDB)</strong> กับระบบรับข้อความจาก Line OA</li>
<li>พัฒนา <strong>AI Model (NLP / Rule-based)</strong> สำหรับคัดกรองข้อความร้องเรียน → แยกหมวดหมู่ (ฉ้อโกง, ปัญหากฎหมาย, ฯลฯ)</li>
<li>ทำ <strong>Performance Testing เบื้องต้น</strong> → วัด Response Time / Throughput</li>
</ul>
<p><strong>Improvement:</strong></p>
<ul>
<li>Optimize Query และ Index Database ให้รองรับข้อความมากขึ้น</li>
<li>ปรับ AI ให้รองรับข้อความที่เป็นภาษาไทยผสมภาษาอังกฤษ (Code-switching)</li>
<li>Benchmark → ตั้ง KPI: Response Time ≤ 15 วินาที, Accuracy ≥ 80%</li>
</ul>
<p><strong>Pillar ที่ตอบโจทย์:</strong> Performance Efficiency, Operational Excellence</p>
<h3>Checkpoint #2: Monitoring &amp; Cost Optimization</h3>
<p><strong>Focus:</strong> สร้างระบบติดตาม (Monitoring) และปรับปรุงคุณภาพระบบให้โปร่งใส</p>
<p><strong>Development:</strong></p>
<ul>
<li>ติดตั้ง <strong>CloudWatch Dashboard</strong> → แสดง Metric เช่น Latency, Error Rate, Throughput</li>
<li>ใช้ <strong>CloudWatch Logs + Alarms</strong> เพื่อตรวจสอบปัญหาแบบ Real-time</li>
<li>เพิ่ม <strong>Cost Explorer</strong> เพื่อติดตามค่าใช้จ่ายจาก AI และ Database</li>
</ul>
<p><strong>Improvement:</strong></p>
<ul>
<li>สร้างระบบ <strong>Well-Architected Checklist</strong> → ตรวจสอบ Pillars: Security, Reliability, Performance, Cost</li>
<li>ทำ <strong>Load Test</strong> → วัด Scalability รองรับข้อความ 1,000–1,500 เรื่อง/วัน</li>
<li>Optimize ค่าใช้จ่าย → ใช้ <strong>Serverless (Lambda + SQS)</strong> และจัดเก็บ Log ใน Storage Tier ที่ราคาถูก</li>
</ul>
<p><strong>Pillar ที่ตอบโจทย์:</strong> Reliability, Security, Cost Optimization</p>
<h3>Final: Deployment &amp; CI/CD</h3>
<p><strong>Focus:</strong> ทำให้ระบบเสถียร พร้อมใช้งานจริง และรองรับการปรับปรุงต่อเนื่อง</p>
<p><strong>Development:</strong></p>
<ul>
<li>จัดทำ <strong>CI/CD Pipeline (CodePipeline + CodeBuild + CodeDeploy)</strong> → Auto Deployment</li>
<li>กำหนด <strong>IAM Role &amp; Access Control</strong> (Admin แก้ไขได้, นักข่าวอ่านอย่างเดียว)</li>
<li>วาง <strong>Disaster Recovery Plan</strong> และ <strong>Backup Policy</strong> สำหรับ Database</li>
</ul>
<p><strong>Improvement:</strong></p>
<ul>
<li>ทำ <strong>Auto Scaling</strong> เพื่อรองรับ Peak Load แบบอัตโนมัติ</li>
<li>เพิ่ม <strong>Automated Testing (Unit + Integration Test)</strong> ใน Pipeline</li>
<li>ทำ <strong>UAT (User Acceptance Test)</strong> กับแอดมินและนักข่าวจริง → เก็บ Feedback</li>
</ul>
<p><strong>Pillar ที่ตอบโจทย์:</strong> Operational Excellence, Reliability, Security, Performance Efficiency</p>
<hr>
<h2>Success Criteria</h2>
<h3>ด้านธุรกิจ</h3>
<ul>
<li>
<p><strong>ประสิทธิภาพการคัดกรอง:</strong> ระบบสามารถจัดกลุ่ม/จัดลำดับความสำคัญของข้อความร้องเรียนได้อย่างถูกต้อง ≥ 90% เมื่อเทียบกับการคัดกรองของแอดมิน</p>
</li>
<li>
<p><strong>ลดเวลาในการทำงานแอดมิน:</strong> เวลาเฉลี่ยในการคัดกรองและสรุปเรื่องราวต่อเคส ลดลง ≥ 50% จากกระบวนการเดิม</p>
</li>
<li>
<p><strong>ความครบถ้วนของข้อมูล:</strong> อัตราการตกหล่นของข้อความร้องเรียน ≤ 5%</p>
</li>
<li>
<p><strong>ความพึงพอใจของผู้ใช้งาน (แอดมิน/นักข่าว):</strong> ได้คะแนน ≥ 80% จากแบบสอบถามหลังการใช้งานระบบ</p>
</li>
<li>
<p><strong>ความรวดเร็วในการส่งต่อข้อมูลให้นักข่าว:</strong> นักข่าวสามารถเข้าถึงข้อมูลสรุปที่พร้อมใช้งานภายใน ≤ 1 ชั่วโมงหลังจากมีการส่งเรื่องร้องเรียน</p>
</li>
<li>
<p><strong>การเข้าถึงง่ายของผู้ร้องเรียน:</strong> ผู้ร้องเรียนสามารถส่งข้อมูลผ่าน Line OA ได้โดยไม่ซับซ้อน (จำนวนข้อความที่ไม่สมบูรณ์ &lt; 10%)</p>
</li>
<li>
<p><strong>การสนับสนุนองค์กร:</strong> ThaiPBS สามารถใช้ข้อมูลจากระบบนี้เพื่อผลิตเนื้อหาได้จริง และเพิ่มความเร็วในการนำเสนอข่าว ≥ 30% เมื่อเทียบกับก่อนมีระบบ</p>
</li>
</ul>
<h3>ด้านเทคนิค</h3>
<ul>
<li>
<p><strong>Availability (Uptime):</strong> ระบบต้องทำงานได้ต่อเนื่อง ≥ 99.5% ต่อเดือน (Downtime ไม่เกิน ~3.6 ชั่วโมง/เดือน)</p>
</li>
<li>
<p><strong>Response Time:</strong> ระบบต้องประมวลผลข้อความร้องเรียนและส่งผลลัพธ์การคัดกรองเบื้องต้น ≤ 15 วินาที ต่อเคส</p>
</li>
<li>
<p><strong>Throughput:</strong> รองรับข้อความร้องเรียนอย่างน้อย 500 เรื่อง/วัน โดยไม่ทำให้ระบบล่าช้า</p>
</li>
<li>
<p><strong>Scalability:</strong> หากมีปริมาณข้อความเพิ่มขึ้น 2 เท่า (เช่น 1,000 เรื่อง/วัน) ระบบยังคงทำงานได้โดย response time ไม่เกิน 15 วินาที</p>
</li>
<li>
<p><strong>Data Consistency:</strong> ข้อมูลทุกเรื่องร้องเรียนต้องถูกจัดเก็บในฐานข้อมูลครบถ้วน โดยมี error rate ≤ 1%</p>
</li>
<li>
<p><strong>Recovery:</strong> หากระบบล่ม ต้องสามารถกู้คืนการทำงาน (Recovery Time Objective: RTO) ได้ภายใน ≤ 2 ชั่วโมง</p>
</li>
</ul>
<hr>