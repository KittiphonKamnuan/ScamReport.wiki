# 🛡️ ScamReport - ระบบรายงานและป้องกันการฉ้อโกงออนไลน์

<div align="center">

![ScamReport Banner](https://via.placeholder.com/800x200/1e3a8a/ffffff?text=ScamReport+%7C+Online+Fraud+Protection+System)

**ระบบที่พัฒนาขึ้นเพื่อช่วยเหลือผู้ประกอบการออนไลน์และผู้บริโภคในการป้องกันและรายงานการฉ้อโกง**

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Architecture-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)

</div>

---

## 👥 สมาชิกในทีม

| 🏷️ ชื่อ-สกุล | 🆔 รหัสนักศึกษา | 🐙 GitHub Account | 💼 Role |
|---------------|----------------|------------------|---------|
| **กิตติธัช เด่นสกุลประเสริฐ** | `6609650079` | [@gittidech](#) | 🎯 Project Manager |
| **พิรญาณ์ เอนอ่อน** | `6609650087` | [@pirawan](#) | 🔒 Security Lead |
| **กิตติภณ คำนวล** | `6609650186` | [@kittipan](#) | 🏗️ Backend Developer |
| **ณัฏฐ์ ศรีสุวรรณกุล** | `6609650327` | [@nut](#) | 🎨 Frontend Developer |
| **ธนกฤต พิบูลย์สวัสดิ์** | `6609650400` | [@thanakrit](#) | 🤖 ML Engineer |
| **พชร พรพงศ์** | `6609650509` | [@pachorn](#) | ☁️ DevOps Engineer |

---

## 📋 Quick Navigation

<table>
<tr>
<td align="center" width="150">

### 📄 Documentation
**[📝 Proposal](./Proposal)**  
ข้อเสนอโปรเจ็ค

**[🎯 Checkpoint 1](./Checkpoint-1)**  
รายงานครั้งที่ 1

**[🚀 Checkpoint 2](./Checkpoint-2)**  
รายงานครั้งที่ 2

**[✅ Final Report](./Final)**  
รายงานสุดท้าย

</td>
<td align="center" width="150">

### 🔧 Development
**[📖 Technical Docs](./Technical-Documentation)**  
เอกสารทางเทคนิค

**[📊 Project Board](#)**  
แผนงานและ Tasks

**[🐛 Issues](#)**  
ปัญหาและการแก้ไข

**[🔄 Pull Requests](#)**  
การทบทวนโค้ด

</td>
<td align="center" width="150">

### 📈 Progress
**[📸 Demo Videos](#)**  
วิดีโอการสาธิต

**[📝 Meeting Notes](./Meeting-Notes)**  
บันทึกการประชุม

**[🧪 Test Results](#)**  
ผลการทดสอบ

**[🎭 User Feedback](#)**  
ผลตอบรับผู้ใช้

</td>
</tr>
</table>

---

## 🎯 Project Overview

> **ScamReport** คือระบบที่ออกแบบมาเพื่อต่อสู้กับปัญหาการฉ้อโกงออนไลน์ที่เพิ่มมากขึ้นในประเทศไทย โดยใช้เทคนโลยีคลาวด์และปัญญาประดิษฐ์ในการสร้างเครือข่ายป้องกันที่มีประสิทธิภาพ

### 🔍 สิ่งที่เราแก้ไข
- 🚨 **การฉ้อโกงผ่านลิงก์แปลก** - ป้องกันการขโมยข้อมูลส่วนบุคคล
- 💰 **การโอนเงินไม่ได้รับของ** - ตรวจสอบความน่าเชื่อถือของผู้ขาย
- ⚠️ **การขาดข้อมูลเตือนภัย** - สร้างระบบแจ้งเตือนแบบ Real-time
- 🔒 **การไม่มีมาตรฐานความปลอดภัย** - พัฒนาระบบตรวจสอบที่เชื่อถือได้

### 🏗️ Architecture ภาพรวม

```mermaid
graph TB
    subgraph "👥 Users"
        A[🛒 ผู้ขาย]
        B[💳 ผู้ซื้อ] 
        C[👮 เจ้าหน้าที่]
    end
    
    subgraph "🌐 Frontend"
        D[📱 Web App<br/>S3 + CloudFront]
        E[📲 Mobile API]
    end
    
    subgraph "⚡ Backend Services"
        F[🚪 API Gateway]
        G[⚡ Lambda Functions]
        H[🧠 ML Services]
    end
    
    subgraph "💾 Data Layer"
        I[📊 RDS PostgreSQL<br/>User & Reports]
        J[⚡ DynamoDB<br/>Real-time Blacklist]
        K[📁 S3<br/>Evidence Storage]
    end
    
    A --> D
    B --> D
    C --> D
    D --> F
    E --> F
    F --> G
    G --> H
    G --> I
    G --> J
    G --> K