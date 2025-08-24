# ScamReport - ระบบรายงานและป้องกันการฉ้อโกงออนไลน์

<div align="center">

**ระบบที่พัฒนาขึ้นเพื่อช่วยเหลือผู้ประกอบการออนไลน์และผู้บริโภคในการป้องกันและรายงานการฉ้อโกง**

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Architecture-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)

</div>

---

## สมาชิกในทีม

| ชื่อ-สกุล | รหัสนักศึกษา | GitHub Account | Role |
|---------------|----------------|------------------|---------|
| **กิตติธัช เด่นสกุลประเสริฐ** | `6609650079` | [@Kittithatdensakulprasert](https://github.com/Kittithatdensakulprasert) | Backend Developer |
| **พิรญาณ์ เอนอ่อน** | `6609650087` | [@Creampiraya](https://github.com/Creampiraya) | Security Lead |
| **กิตติภณ คำนวล** | `6609650186` | [@KittiphonKamnuan](https://github.com/KittiphonKamnuan) | Project Manager |
| **ณัฏฐ์ ศรีสุวรรณกุล** | `6609650327` | [@Nattsrisuwankul](https://github.com/Nattsrisuwankul) | Architecture Engineering |
| **ธนกฤต พิบูลย์สวัสดิ์** | `6609650400` | [@Thanakritpiboonsawat](https://github.com/Thanakritpiboonsawat) | Architecture Engineering |
| **พชร พรพงศ์** | `6609650509` | [@Phachara6609650509](https://github.com/Phachara6609650509) | Frontend Developer |

## Project Overview

> **ScamReport** คือระบบที่ออกแบบมาเพื่อต่อสู้กับปัญหาการฉ้อโกงออนไลน์ที่เพิ่มมากขึ้นในประเทศไทย โดยใช้เทคนโลยีคลาวด์และการแชร์ข้อมูลในชุมชนเพื่อสร้างเครือข่ายป้องกันที่มีประสิทธิภาพ

# Problem Statement - ScamReport Project

## สถานการณ์ปัญหาการฉ้อโกงออนไลน์ในประเทศไทย

### **ขนาดของปัญหาที่ร้ายแรง**

ปัญหาการฉ้อโกงออนไลน์ในประเทศไทยมีแนวโน้มเพิ่มขึ้นอย่างต่อเนื่องและกลายเป็นภัยคุกคามร้าย serious ต่อเศรษฐกิจและสังคม โดยยอดสะสมของผู้แจ้งความออนไลน์ที่ได้รับ ตั้งแต่วันที่ 1 มี.ค. 65 – 31 พ.ค.66 มีจำนวนทั้งหมด 296,243 เรื่อง รวมมูลค่าความเสียหายทั้งหมด 38,156,125,167 บาท

ผู้แจ้งความออนไลน์สะสมตั้งแต่ 1 มี.ค. 65 – 31 พ.ค.66 พบว่ามีมูลค่าความเสียหายมากถึง 3 หมื่นล้านบาท ซึ่งสะท้อนให้เห็นถึงขนาดของปัญหาที่ส่งผลกระทบต่อประชาชนอย่างกว้างขวาง

### **รูปแบบการฉ้อโกงที่พบบ่อยที่สุด**

จากข้อมูลสถิติการแจ้งความ พบว่ารูปแบบการฉ้อโกงออนไลน์ที่พบมากที่สุดใน 5 อันดับแรก ได้แก่:

1. **หลอกลวงซื้อขายสินค้า จำนวน 75,307 ครั้ง คิดเป็น 33.62% ความเสียหาย 1,003 ล้านบาท**
2. **หลอกให้โอนเงินเพื่อหารายได้จากการทำกิจกรรม จำนวน 30,753 ครั้ง คิดเป็น 13.73% ความเสียหาย 3,415 ล้านบาท**
3. **หลอกให้กู้เงินแต่ไม่ได้เงิน จำนวน 17,559 ครั้ง คิดเป็น 12.02% ความเสียหาย 742,731,024 บาท**
4. **หลอกให้ลงทุน (ที่ไม่เข้าลักษณะฉ้อโกง) จำนวน 13,572 ครั้ง คิดเป็น 9.29% ความเสียหาย 66,100,207,026 บาท**
5. **หลอกลวงทางโทรศัพท์เป็นขบวนการ (call center) จำนวน 11,178 ครั้ง คิดเป็น 7.65% ความเสียหาย 2,338,579,710 บาท**

---

## **ผลกระทบต่อกลุ่มเป้าหมายหลัก**

### **ผู้ประกอบการ SME - กลุ่มเสี่ยงสูง**

ผู้ประกอบการขนาดเล็กและขนาดกลาง (SME) ซึ่งเป็นกลุ่มที่มีความสำคัญอย่างยิ่งต่อเศรษฐกิจไทย โดยผู้ประกอบการกว่า 99.53% หรือ 3.19 ล้านราย เป็นธุรกิจ SMEs รวมถึงเป็นแหล่งการจ้างงานมากกว่า 70% จากจำนวนการจ้างงานภาคธุรกิจทั้งหมด 18.07 ล้านคน

กลุ่ม SME เผชิญกับความเสี่ยงสูงจากการฉ้อโกงไซเบอร์ เนื่องจากธุรกิจ SMEs เข้าสู่ความเปลี่ยนแปลงมีการใช้เทคโนโลยีออนไลน์เพื่อเข้าถึงลูกค้ากลุ่มใหม่ๆ เพื่อสร้างยอดขายเพิ่มขึ้น ทุกสิ่งดำเนินไปเพื่อความเติบโตอย่างยั่งยืน แต่ขาดระบบป้องกันที่เหมาะสม

**ปัญหาที่ SME เผชิญ:**
- **ขาดทักษะด้านความปลอดภัยไซเบอร์** - ไม่มีความรู้เพียงพอในการป้องกันตนเอง
- **ทรัพยากรจำกัด** - อัตราการอยู่รอดจากการประกอบธุรกิจในช่วง 3 ปีแรกเฉลี่ยอยู่เพียง 20%
- **เป็นเป้าหมายที่ง่าย** - ธุรกิจรายเล็ก หรือ SMEs ซึ่งมักตกเป็นเป้าหมายของอาชญากรอยู่เสมอ

### **ผู้บริโภค - ขาดเครื่องมือป้องกัน**

ผู้บริโภคทั่วไปประสบปัญหาจากการขาดข้อมูลและเครื่องมือในการตรวจสอบความน่าเชื่อถือของผู้ขาย โดยเฉพาะอย่างยิ่งในยุคที่การซื้อขายออนไลน์เติบโตอย่างรวดเร็ว

**ช่องโหว่ที่พบ:**
- ไม่มีระบบตรวจสอบผู้ขายที่เชื่อถือได้
- ข้อมูล blacklist กระจัดกระจายและไม่เป็นปัจจุบัน  
- การรายงานการฉ้อโกงซับซอนและใช้เวลานาน

---

## **ช่องโหว่ของระบบป้องกันปัจจุบัน**

### **ขาดการแชร์ข้อมูลแบบ Real-time**

แม้ว่าจะมีเว็บไซต์ต่างๆ เช่น เว็บไซต์ที่คุณเชื่อถือได้ สำหรับเช็กคนโกง บัญชีคนโกง และตรวจสอบบัญชีมิชฉาชีพ ก่อนโอนเงิน แต่ข้อมูลเหล่านี้มักไม่ได้รับการอัปเดตอย่างทันท่วงที และกระจัดกระจายอยู่ในหลายแหล่ง

### **การประสานงานระหว่างหน่วยงานล่าช้า**

กระทรวงดิจิทัลเพื่อเศรษฐกิจและสังคม (ดีอีเอส) อยู่ระหว่างจัดทำร่าง พ.ร.ก. (พระราชกำหนด) มาตรการป้องกันและปราบปรามการหลอกลวงทางออนไลน์ แสดงให้เห็นว่าระบบกฎหมายและการบังคับใช้ยังไม่ทันกับความเร็วของอาชญากรรมไซเบอร์

### **ขาดระบบป้องกันเชิงรุก**

ปัจจุบันการป้องกันส่วนใหญ่เป็นแบบ reactive หลังจากเกิดเหตุการณ์แล้ว แทนที่จะเป็น proactive ในการป้องกันก่อนเกิดความเสียหาย

---

## **แนวโน้มและความท้าทายในอนาคต**

### **เทคโนโลยีใหม่ที่เสี่ยงต่อการถูกใช้ในทางที่ผิด**

ภัยคุกคามทางไซเบอร์และการหลอกลวงรูปแบบใหม่ที่กำลังเป็นปัญหาระดับโลก โดยเฉพาะประเด็นเรื่อง Deepfake ซึ่งเป็นเทคโนโลยีที่ถูกนำมาใช้เพื่อสร้างความแยบยลในการหลอกลวง

### **วิวัฒนาการของกลโกงที่รวดเร็ว**

มุกเก่าไป มุกใหม่มา เรียกได้ว่าเหล่ามิจฉาชีพมีกลโกงมากมายที่พร้อมจะทำให้คุณสูญเสียเงินไปโดยใช่เหตุ โดยเฉพาะอย่างยิ่งในโลกยุคออนไลน์ที่ทำให้การทำงานของมิจฉาชีพง่ายยิ่งขึ้นไปอีก

---

## **ผู้ใช้และผู้มีส่วนเกี่ยวข้อง (Stakeholders)**

### **ผู้ขายออนไลน์**
- **จำนวน:** ประมาณ 2,000,000 ราย ผู้ประกอบการ SME
- **ปัญหาหลัก:** ถูกหลอกให้กดลิงก์แปลก, ขาดเครื่องมือตรวจสอบผู้ซื้อ
- **ความต้องการ:** ระบบเตือนภัย, เครื่องมือตรวจสอบ, การศึกษาด้านความปลอดภัย

### **ผู้ซื้อ/ผู้บริโภค**  
- **จำนวน:** ประชากรไทยที่ใช้อินเทอร์เน็ตกว่า 50 ล้านคน
- **ปัญหาหลัก:** โอนเงินแล้วไม่ได้รับของ, ไม่รู้วิธีตรวจสอบร้านค้า
- **ความต้องการ:** ข้อมูลความน่าเชื่อถือ, ช่องทางแจ้งปัญหา, คำแนะนำการป้องกัน

### **หน่วยงานบังคับใช้กฎหมาย**
- **องค์กร:** ตำรวจไซเบอร์, อัยการ, กรมสอบสวน
- **ปัญหาหลัก:** ข้อมูลกระจัดกระจาย, ขาดเครื่องมือวิเคราะห์
- **ความต้องการ:** ระบบรวบรวมหลักฐาน, เครื่องมือ investigation, การประสานงาน

### **ผู้ดูแลแพลตฟอร์ม**
- **องค์กร:** Facebook, Shopee, Lazada, Line Shopping
- **ปัญหาหลัก:** ตรวจจับบัญชีปลอมช้า, ขาดข้อมูล cross-platform
- **ความต้องการ:** API integration, ระบบ early warning, การแชร์ข้อมูล

## **แหล่งอ้างอิง**

1. [[มติชน: เปิดสถิติโกงออนไลน์ 1 ปี ร้องเรียนพุ่ง! 2.5 แสนเรื่อง สูญเงินกว่า 3.2 หมื่นล้านบาท (2023)](https://www.matichon.co.th/economy/news_3906313)](https://www.matichon.co.th/economy/news_3906313)
2. [[DroidSans: 14 อันดับภัยออนไลน์ที่คนไทยโดนหลอกสูงสุด เสียหายรวมกว่า 3 หมื่นล้านบาท (2023)](https://droidsans.com/top-14-cyber-online-of-thailand/)](https://droidsans.com/top-14-cyber-online-of-thailand/)  
3. [[ไทยโพสต์: เปิดสถิติภัยออนไลน์ 10 อันดับ ผงะ!หลอกให้รักเสียหายเกินพันล้าน (2022)](https://www.thaipost.net/x-cite-news/283584/)](https://www.thaipost.net/x-cite-news/283584/)
4. [[TTB Analytics: ชี้ 3 ประเด็นสะท้อนความเปราะบางของ SMEs ไทย](https://www.ttbbank.com/th/newsroom/detail/ttba-thai-sme-2024)](https://www.ttbbank.com/th/newsroom/detail/ttba-thai-sme-2024)
5. [[TCG: สถิติจำนวน SMEs ในประเทศไทย](https://www.tcg.or.th/news_inside.php?news_id=37)](https://www.tcg.or.th/news_inside.php?news_id=37)
6. [[NForce: ธุรกิจ SMEs เหตุใดจึงตกเป็นเป้าหมายของอาชญากรไซเบอร์](https://nforcesecure.com/th/blog/9613/)](https://nforcesecure.com/th/blog/9613/)
7. [[ธนาคารแห่งประเทศไทย: กลโกงออนไลน์อื่น ๆ](https://www.bot.or.th/th/research-and-publications/articles-and-publications/bot-magazine/Phrasiam-68-1/TheKnowledge_cofact.html)](https://www.bot.or.th/th/research-and-publications/articles-and-publications/bot-magazine/Phrasiam-68-1/TheKnowledge_cofact.html)
8. [[สำนักงานประชาสัมพันธ์จังหวัดสกลนคร: แก้ปัญหาการฉ้อโกงออนไลน์ด้วยการรู้เท่าทันและกฎหมาย](https://sakonnakhon.prd.go.th/th/content/category/detail/id/9/iid/143054)](https://sakonnakhon.prd.go.th/th/content/category/detail/id/9/iid/143054)
9. [[AIS Sustainability: รวม 22 กลโกงมิจฉาชีพ ที่ใช้หลอกลวงเหยื่อบนโลกออนไลน์](https://sustainability.ais.co.th/)](https://sustainability.ais.co.th/)
10. [[เช็กก่อน.com: เว็บไซต์ตรวจสอบและเช็กคนโกง](https://checkgon.go.th/)](https://checkgon.go.th/)

# Objectives
**ทุกคนใช้ร่วมกัน**
* ให้มีการยืนยันตัวตนก่อนการซื้อขาย
* มีกระเป๋าเงินกลาง ถือเงินระหว่างสั่งซื้อ ค่อยโอนให้เมื่อยืนยัน
* มีนายหน้าคนกลางในการโอนเงิน
* มีการให้กรอกร้องเรียน ติดตามสถานะ แนบหลักฐาน (สลิป/รูป/วิดีโอ/แชต)
* ระบบประเมินความเสี่ยงที่จะโดนโกงแจ้งเตือนระดับความเสี่ยง Low / Medium / High
* แจ้งเตือนมื่อเจอโดเมนเสี่ยง/บัญชีม้า/พฤติกรรมผิดปกติ
* เก็บหลักฐานแบบออนไลน์
* เก็บแชท/ธุรกรรม/พิกัด/ไทม์ไลน์ พร้อมแฮชยืนยันเวลา

**ผู้ซื้อ**
* กรอกชื่อ เลขธนาคาร / วอเลต / พร้อมเพย์ เพื่อเช็คประวัติการโกง
* ให้ผู้ประสบปัญหาสามารถมากรอกรายงานการโกงได้
* ค้นหา/โปรไฟล์ผู้ขายแบบปลอดภัย มีการยืนยันตัวตน, เรตติ้ง, ประวัติร้องเรียน
* มีการตั้งกฏให้ตรวจสอบชื่อว่าติดblack list ไหมก่อนโอน
* ชำระผ่านแอป ปล่อยเงินหลัง กดยืนยันได้รับของ
* ตัวช่วยตรวจลิงก์/สลิป สแกน URL/QR/สลิปปลอม
* บล็อก/รายงานผู้ขาย รายงานด้วยเหตุผลมาตรฐาน + แนบหลักฐาน

**ผู้ขาย**
* โปรไฟล์ร้านค้าแบบตรวจสอบแล้ว ผูกบัญชีที่ตรวจแล้ว + ป้าย Verified ติดให้
* รับเงินผ่านแอป เมื่อระบบยืนยัน จัดส่งสำเร็จ/ลูกค้ากดยืนยัน
* ตัวกรองลูกค้าเสี่ยงในแชทคะแนนความเสี่ยง + เตือนถ้อยคำ/ลิงก์ล่อข้อมูล
* ข้อพิพาทฝั่งผู้ขาย เทมเพลตตอบกลับ/แนบหลักฐาน (รูปแพ็ก/คลิปส่งของ)
* สถิติ & สถานะความน่าเชื่อถือ อัตราข้อพิพาท/การยืนยันตัวตน/คะแนนบริการ

**ผู้ดูแล**
* ตรวจโพสต์ก่อนเผยแพร่ สแกนภาพ/ข้อความ/ลิงก์ + นโยบายอัตโนมัติ
* อนุมัติผู้ขายเข้ากลุ่ม ตรวจ blacklist + ประวัติร้องเรียนก่อนอนุญาต
* ระบบ Strikes/แบน เตือน-พักสิทธิ์-แบน พร้อมหลักฐานและเหตุผลมาตรฐาน
* รายงาน & รวมเคสซ้ำ ผสานรายงานเพจ/คนเดียวกัน ลดงานซ้ำซ้อน

**ตำรวจ นักสืบ**
* กรอกและส่งไฟล์คดี
* รับคดี เข้าถึงด้วยสิทธิ์ดูเคสที่ผู้ใช้ยินยอมแชร์

**ผู้ดูแลแพลตฟอร์มออนไลน์**
* แอปส่งรายชื่อผู้ขาย/ผู้ซื้อโกงให้ Shopee/Lazada เพื่อปิดบัญชีเร็วขึ้น
* เชื่อมฐานข้อมูลผู้ขายโกงจากหลายแพลตฟอร์มเข้าระบบกลาง
* หากพบธุรกรรมเสี่ยง ระบบแพลตฟอร์มสามารถพักการจ่ายเงินจนกว่าจะเคลียร์ข้อพิพาท
* เชื่อมต่อเพจ/กรุ๊ปดึงโพสต์/แชตเข้ามาตรวจในแอป (ด้วยสิทธิ์ผู้ใช้)

# Initial Architecture Diagram

graph TB
    subgraph "Users"
        A1[🛒 ผู้ขายออนไลน์<br/>Seller Dashboard]
        A2[💳 ผู้ซื้อ<br/>Buyer Mobile/Web App]
        A3[👮 เจ้าหน้าที่<br/>Authority Portal]
        A4[🔧 ผู้ดูแลแพลตฟอร์ม<br/>Admin Dashboard]
    end

    subgraph "🌍 Internet & CDN Layer"
        B1[🌐 Amazon CloudFront<br/>Global CDN]
        B2[🛡️ AWS WAF<br/>Web Application Firewall]
        B3[🔒 Route 53<br/>DNS & SSL/TLS]
    end

    subgraph "🎨 Presentation Layer"
        C1[📱 React SPA<br/>S3 Static Website<br/>Mobile Responsive]
        C2[📊 Admin Dashboard<br/>S3 Static Website<br/>React + Chart.js]
    end

    subgraph "🚪 API Gateway Layer"
        D1[🚪 API Gateway<br/>RESTful APIs<br/>Rate Limiting & CORS]
        D2[🔑 API Keys<br/>& Usage Plans]
        D3[📝 API Documentation<br/>Swagger/OpenAPI]
    end

    subgraph "🔐 Authentication & Authorization"
        E1[👤 Amazon Cognito<br/>User Pools]
        E2[🎫 Cognito Identity Pools<br/>Temporary AWS Credentials]
        E3[🔒 AWS IAM<br/>Role-based Access Control]
    end

    subgraph "⚡ Compute Layer"
        F1[⚡ Lambda: User Management<br/>Registration, Login, Profile]
        F2[⚡ Lambda: Report Processing<br/>Submit, Validate, Store Reports]
        F3[⚡ Lambda: Blacklist API<br/>Search, Update, Verify Accounts]
        F4[⚡ Lambda: Notification Service<br/>Send Alerts via SNS/SQS]
        F5[⚡ Lambda: Analytics Engine<br/>Generate Statistics & Reports]
        F6[⚡ Lambda: Investigation Tools<br/>Cross-reference Data Analysis]
    end

    subgraph "💾 Data Storage Layer"
        G1[🗄️ RDS PostgreSQL<br/>Multi-AZ Deployment<br/>User Profiles & Reports]
        G2[⚡ DynamoDB<br/>Global Tables<br/>Real-time Blacklist]
        G3[📁 S3 Bucket: Evidence<br/>Images, Documents<br/>Lifecycle Management]
        G4[📁 S3 Bucket: Logs<br/>Application & Access Logs<br/>Intelligent Tiering]
        G5[🔄 ElastiCache Redis<br/>Cluster Mode<br/>Session & Query Cache]
    end

    subgraph "📡 Integration & Messaging"
        H1[📢 Amazon SNS<br/>Push Notifications<br/>Multi-protocol Delivery]
        H2[📬 Amazon SQS<br/>Message Queues<br/>Decoupled Processing]
        H3[🔄 EventBridge<br/>Event Routing<br/>Real-time Processing]
        H4[📧 Amazon SES<br/>Email Notifications<br/>Bounce Handling]
    end

    subgraph "📊 Monitoring & Analytics"
        I1[📊 CloudWatch<br/>Metrics & Dashboards]
        I2[🔍 CloudWatch Logs<br/>Centralized Logging]
        I3[🕵️ AWS X-Ray<br/>Distributed Tracing]
        I4[⚠️ CloudWatch Alarms<br/>Automated Alerts]
    end

    subgraph "🔒 Security & Compliance"
        J1[🔐 AWS KMS<br/>Encryption Key Management]
        J2[🗝️ Secrets Manager<br/>Database Credentials<br/>API Keys]
        J3[🛡️ VPC<br/>Private/Public Subnets<br/>NAT Gateway]
        J4[📋 AWS Config<br/>Compliance Monitoring]
    end

    subgraph "🔄 DevOps & Deployment"
        K1[📦 CodeCommit<br/>Source Control]
        K2[🏗️ CodeBuild<br/>Build & Test]
        K3[🚀 CodePipeline<br/>CI/CD Pipeline]
        K4[📋 CloudFormation<br/>Infrastructure as Code]
        K5[🔧 Systems Manager<br/>Parameter Store]
    end

    %% User Connections
    A1 --> B3
    A2 --> B3
    A3 --> B3
    A4 --> B3

    %% Internet Layer
    B3 --> B2
    B2 --> B1
    B1 --> C1
    B1 --> C2

    %% API Flow
    C1 --> D1
    C2 --> D1
    D1 --> D2
    D1 --> D3

    %% Authentication Flow
    D1 --> E1
    E1 --> E2
    E2 --> E3

    %% Lambda Functions
    D1 --> F1
    D1 --> F2
    D1 --> F3
    D1 --> F4
    D1 --> F5
    D1 --> F6

    %% Data Connections
    F1 --> G1
    F2 --> G1
    F3 --> G2
    F1 --> G5
    F3 --> G5
    F2 --> G3
    F5 --> G4

    %% Messaging
    F4 --> H1
    F2 --> H2
    F6 --> H3
    F4 --> H4

    %% Monitoring
    F1 --> I1
    F2 --> I1
    F3 --> I1
    I1 --> I2
    I1 --> I3
    I1 --> I4

    %% Security
    G1 --> J1
    G2 --> J1
    G3 --> J1
    F1 --> J2
    All --> J3
    All --> J4

    %% DevOps
    K1 --> K2
    K2 --> K3
    K3 --> C1
    K3 --> F1
    K4 --> J3
    K5 --> J2

    classDef users fill:#e1f5fe
    classDef cdn fill:#f3e5f5
    classDef frontend fill:#e8f5e8
    classDef api fill:#fff3e0
    classDef auth fill:#fce4ec
    classDef compute fill:#e0f2f1
    classDef storage fill:#f1f8e9
    classDef messaging fill:#e3f2fd
    classDef monitoring fill:#fff8e1
    classDef security fill:#ffebee
    classDef devops fill:#f9fbe7

    class A1,A2,A3,A4 users
    class B1,B2,B3 cdn
    class C1,C2 frontend
    class D1,D2,D3 api
    class E1,E2,E3 auth
    class F1,F2,F3,F4,F5,F6 compute
    class G1,G2,G3,G4,G5 storage
    class H1,H2,H3,H4 messaging
    class I1,I2,I3,I4 monitoring
    class J1,J2,J3,J4 security
    class K1,K2,K3,K4,K5 devops

# Assumption & Constraints

# Well-Architected Analysis

# Development/Improvement Plan

# Success Criteria
1.ลดความเสี่ยงการถูกโกง
- จำนวนผู้เสียหายจากการซื้อ-ขายออนไลน์ต้องลดลง
- จำนวนเงินที่สูญเสียจากมิจฉาชีพจะลดลง
- อัตราการเกิดเหตุการณ์โกงลดลงเมื่อเปรียบเทียบก่อน-หลังโปรเจค

2.คนซื้อขายออนไลน์ปลอดภัยมากขึ้น
- เหตุการณ์ถูกโกงลดลง คนที่โดนหลอกน้อยลง
- เงินหรือของที่หายไปจากมิจฉาชีพลดลง

3.ผู้ใช้รู้วิธีป้องกันตัวเอง
- คนเริ่มระบุสัญญาณโกงได้ เช่น เจอร้านแปลก ๆ หรือวิธีจ่ายเงินที่น่าสงสัย
- คนเข้าใจวิธีตรวจสอบผู้ขายมากขึ้น

4.เพิ่มความรู้ของผู้ใช้งาน
- ผู้ใช้สามารถระบุสัญญาณมิจฉาชีพได้มากขึ้น (วัดจาก pre-test/post-test)
- จำนวนคนที่เข้าใจวิธีป้องกันการถูกโกงเพิ่มขึ้น

5.สร้างเครือข่ายและรายงานเหตุการณ์
- จำนวนชุมชนมีการจัดกิจกรรมที่ร่วมมือเผยแพร่ความรู้เพิ่มขึ้น
- มีช่องทางรายงานมิจฉาชีพที่ใช้งานง่ายและใช้จริง

6.ตัวชี้วัดเชิงคุณภาพ
- ผู้เข้าร่วมสามารถเล่าเรื่องตัวอย่างกลโกงและวิธีป้องกันได้ถูกต้อง
- ความพึงพอใจของผู้เข้าร่วมกิจกรรมสูง
- ความสนใจจากสื่อหรือชุมชนออนไลน์เพิ่มขึ้น




