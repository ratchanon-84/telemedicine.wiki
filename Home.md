# 🏥 Telemedicine Registration System Wiki

ระบบลงทะเบียนผู้ป่วยสำหรับโรงพยาบาลที่รองรับการทำงานตลอด 24 ชั่วโมง พร้อมระบบแจ้งเตือนผ่าน LINE Messaging API และจัดเก็บข้อมูลบน Google Sheets โดยไม่ต้องใช้เซิร์ฟเวอร์ฐานข้อมูลราคาแพง

---

## 📌 สารบัญ (Table of Contents)
1. [ภาพรวมและสถาปัตยกรรมระบบ (Architecture)](#1-ภาพรวมและสถาปัตยกรรมระบบ-architecture)
2. [คู่มือการติดตั้งระบบ (Getting Started)](#2-คู่มือการติดตั้งระบบ-getting-started)
3. [การตั้งค่า LINE Messaging API](#3-การตั้งค่า-line-messaging-api)
4. [ข้อมูลและโครงสร้างของ Environment Variables](#4-ข้อมูลและโครงสร้างของ-environment-variables)

---

## 1. 🏗️ ภาพรวมและสถาปัตยกรรมระบบ (Architecture)

ระบบนี้ทำหน้าที่เป็นตัวกลางรับข้อมูลจากผู้ป่วย ส่งไปบันทึกบนคลาวด์ และส่งสัญญาณแจ้งเตือนไปยังกลุ่มเจ้าหน้าที่พยาบาลทันทีเมื่อมีการลงทะเบียนใหม่

### แผนผังการไหลของข้อมูล (Data Flow)

```mermaid
sequenceDiagram
    autonumber
    Patient->>Next.js Frontend: กรอกฟอร์มลงทะเบียน
    Next.js Frontend->>Google Apps Script: ส่งข้อมูลผ่าน HTTP POST
    Google Apps Script->>Google Sheet: บันทึกข้อมูลผู้ป่วยใหม่
    Google Apps Script->>LINE Messaging API: ส่งคำขอแจ้งเตือน (Push Message)
    LINE Messaging API->>Nurses (LINE): แจ้งเตือนพยาบาล "มีผู้ป่วยลงทะเบียนใหม่"
```

### หน้าที่ของเทคโนโลยีที่ใช้ (Tech Stack)
* **Next.js & Tailwind CSS**: ส่วนหน้าบ้าน (Frontend) สำหรับให้ผู้ป่วยกรอกข้อมูลได้อย่างสะดวก รองรับการใช้งานผ่านมือถือ 100%
* **Google Apps Script**: ทำหน้าที่เป็น Backend Web App คอยรับค่า ประมวลผล และส่งต่อไปยังปลายทาง
* **Google Sheets**: ใช้แทนฐานข้อมูลหลัก (Database) ในการจัดเก็บข้อมูลอย่างปลอดภัยและเปิดดูได้ง่าย
* **LINE Messaging API**: ตัวกลางด่วนในการส่งข้อความแจ้งเตือนเข้าไปยังหน้าจอของพยาบาล

---

## 2. 🚀 คู่มือการติดตั้งระบบ (Getting Started)

ทำตามขั้นตอนต่อไปนี้เพื่อเปิดใช้งานระบบลงทะเบียนบนสภาพแวดล้อมของคุณเอง

### ขั้นตอนที่ 1: เตรียม Google Sheets & Apps Script
1. สร้าง **Google Sheets** ใหม่ขึ้นมาเพื่อใช้เก็บข้อมูลผู้ป่วย
2. ไปที่เมนูแถบข้างบน เลือก **Extensions** > **Apps Script**
3. คัดลอกโค้ดจากโฟลเดอร์ `google-apps-script/` ใน Repository นี้ไปวางแทนที่ทั้งหมด
4. กดปุ่ม **Deploy** (ปรับใช้) > เลือก **New Deployment** (การปรับใช้ใหม่)
5. ตั้งค่าประเภทเป็น **Web App** (เว็บแอป)
6. ในช่อง *Who has access* (ใครมีสิทธิ์เข้าถึง) ให้เลือกเป็น **Anyone** (ทุกคน)
7. กด Deploy และคัดลอก **Web App URL** เก็บเอาไว้

### ขั้นตอนที่ 2: ตั้งค่าบนคอมพิวเตอร์ของคุณ (Local Setup)
1. ทำการ Clone โปรเจกต์นี้ลงเครื่องคอมพิวเตอร์ของคุณ:
   ```bash
   git clone https://github.com
   cd registration
   ```
2. ติดตั้ง Library และ Dependencies ที่จำเป็น:
   ```bash
   npm install
   ```
3. สร้างไฟล์สำหรับเก็บค่าตัวแปรสภาพแวดล้อมชื่อ `.env.local` ไว้ที่ Root Folder (ดูหัวข้อที่ 4)
4. เปิดใช้งานโปรเจกต์ในโหมดพัฒนา (Development Mode):
   ```bash
   npm run dev
   ```

---

## 3. 💬 การตั้งค่า LINE Messaging API

เพื่อให้อะแอปพลิเคชันสามารถส่งข้อความแจ้งเตือนเข้า LINE ของพยาบาลได้อัตโนมัติ ให้ทำตามขั้นตอนนี้:

1. สมัครใช้งานและเข้าสู่ระบบ [LINE Developers Console](https://line.biz)
2. สร้าง **Provider** และสร้าง Channel ใหม่โดยเลือกประเภทเป็น **Messaging API**
3. ไปที่แท็บ **Messaging API** เลื่อนลงมาด้านล่างสุด แล้วกดออกรหัส **Channel Access Token (Long-lived)**
4. คัดลอกรหัส Token ดังกล่าวไปใส่ในไฟล์ตั้งค่าของโปรเจกต์ หรือนำไปผูกในโค้ดของ Google Apps Script เพื่อใช้ส่งข้อความกลุ่ม

---

## 4. 🔑 ข้อมูลและโครงสร้างของ Environment Variables

สร้างไฟล์ `.env.local` ไว้ที่โฟลเดอร์หลักของโปรเจกต์ Next.js และระบุค่าต่างๆ ดังนี้:

```env
# URL ของ Google Apps Script Web App ที่ได้จากขั้นตอนการ Deploy
NEXT_PUBLIC_APPS_SCRIPT_URL=https://google.com

# ค่า Configuration อื่นๆ (ถ้ามีเพิ่มเติมในอนาคต)
NEXT_PUBLIC_API_VERSION=v1
```

---
💡 **หมายเหตุประกอบเอกสาร**: ระบบนี้เป็นระบบใช้งานจริง (Production-ready) ซึ่งได้รับการยืนยันการใช้งานโดยเทศบาลเมืองกำแพงเพชร เรียบร้อยแล้ว
