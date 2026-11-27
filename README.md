# 🌐 ND02: IoT & Web-Based Hardware Control — สรุปองค์ความรู้ (Week 01 – Week 05)

> **โครงการ:** สัปดาห์แห่งการเรียนรู้ด้วยตนเองและจัดทำมินิโปรเจกต์ชิ้นที่ 1 (Self-learning & Mini-Project #1)  
> **รายวิชา / แทร็ก:** ND02 — Web-Based IoT Monitor & Control  
> **ผู้จัดทำ:** [ใส่ชื่อ-นามสกุล ของคุณ] ([ใส่รหัสนักศึกษา])  

---

## 📋 สารบัญ (Table of Contents)
1. [ภาพรวมการเรียนรู้ (Overview)](#-1-ภาพรวมการเรียนรู้-overview)
2. [สรุปเนื้อหารายสัปดาห์ (Week 01 – Week 05)](#-2-สรุปเนื้อหารายสัปดาห์-week-01--week-05)
   - [Week 01: สถาปัตยกรรมระบบ IoT และการเข้าถึงฮาร์ดแวร์ผ่านเว็บเบราว์เซอร์](#week-01-สถาปัตยกรรมระบบ-iot-และการเข้าถึงฮาร์ดแวร์ผ่านเว็บเบราว์เซอร์)
   - [Week 02: พื้นฐานการพัฒนาเว็บสมัยใหม่ด้วย TypeScript และ Vite](#week-02-พื้นฐานการพัฒนาเว็บสมัยใหม่ด้วย-typescript-และ-vite)
   - [Week 03: การเชื่อมต่ออุปกรณ์ผ่านสายด้วย Web Serial API](#week-03-การเชื่อมต่ออุปกรณ์ผ่านสายด้วย-web-serial-api)
   - [Week 04: การเชื่อมต่อแบบไร้สายพลังงานต่ำด้วย Web Bluetooth API (BLE)](#week-04-การเชื่อมต่อแบบไร้สายพลังงานต่ำด้วย-web-bluetooth-api-ble)
   - [Week 05: สถาปัตยกรรมแอปพลิเคชัน Monitor & Control](#week-05-สถาปัตยกรรมแอปพลิเคชัน-monitor--control)
3. [สรุปการฝึกปฏิบัติ Git & GitHub (Week 06)](#-3-สรุปการฝึกปฏิบัติ-git--github-week-06)
4. [แหล่งเรียนรู้และเอกสารอ้างอิง (References)](#-4-แหล่งเรียนรู้และเอกสารอ้างอิง-references)

---

## 🎯 1. ภาพรวมการเรียนรู้ (Overview)

ตลอดระยะเวลา 5 สัปดาห์ที่ผ่านมา การเรียนรู้มุ่งเน้นไปที่การเชื่อมต่อโลกของ **ฮาร์ดแวร์ (Embedded Systems / Microcontrollers)** เข้ากับ **เว็บแอปพลิเคชันสมัยใหม่ (Modern Web Applications)** โดยตรงผ่าน **Browser Hardware APIs** ทำให้เว็บเบราว์เซอร์สามารถทำหน้าที่เป็นหน้าต่างควบคุมและแสดงผลข้อมูล (Dashboard) ได้โดยไม่ต้องติดตั้งซอฟต์แวร์เสริม (Driverless / Zero-install)

```text
+-------------------+       Web Serial (USB/UART)        +-----------------------+
|  Microcontroller  | <================================> |      Web Browser      |
| (ESP32 / Arduino) |      Web Bluetooth (BLE GATT)      | (TypeScript + Vite)   |
+-------------------+                                    +-----------------------+
```

---

## 📚 2. สรุปเนื้อหารายสัปดาห์ (Week 01 – Week 05)

### Week 01: สถาปัตยกรรมระบบ IoT และการเข้าถึงฮาร์ดแวร์ผ่านเว็บเบราว์เซอร์
* **แนวคิดหลัก:** เปลี่ยนมุมมองจากระบบ IoT แบบดั้งเดิมที่ต้องส่งข้อมูลขึ้น Cloud เสมอ มาเป็นการสื่อสารแบบ **Local / Direct-to-Browser** ซึ่งช่วยลดความหน่วง (Latency) และเพิ่มความปลอดภัย
* **Browser Hardware APIs:** ศึกษาความสามารถของเว็บเบราว์เซอร์ยุคใหม่ (เช่น Chrome, Edge) ในการเข้าถึงพอร์ตเชื่อมต่อทางกายภาพภายใต้มาตรฐานความปลอดภัยที่เข้มงวด:
  * **HTTPS / Secure Context:** การเข้าถึงฮาร์ดแวร์ต้องทำงานบน `https://` หรือ `localhost` เท่านั้น
  * **User Gesture:** การเชื่อมต่ออุปกรณ์ต้องเกิดจากการกดปุ่มหรือสั่งงานโดยผู้ใช้โดยตรง (เช่น `click` event) เพื่อป้องกันเว็บไซต์แอบเข้าถึงอุปกรณ์โดยไม่ได้รับอนุญาต

---

### Week 02: พื้นฐานการพัฒนาเว็บสมัยใหม่ด้วย TypeScript และ Vite
* **เครื่องมือพัฒนา (Tooling):**
  * **Vite:** Build tool ที่ช่วยให้การรัน Development Server รวดเร็ว (Hot Module Replacement) และจัดเตรียมไฟล์สำหรับ Production ได้อย่างมีประสิทธิภาพ
  * **TypeScript:** ภาษาที่ต่อยอดจาก JavaScript โดยเพิ่มระบบ **Static Typing** ช่วยลดข้อผิดพลาดของข้อมูลที่รับส่งระหว่างเว็บกับฮาร์ดแวร์ (เช่น การระบุชนิดข้อมูลของตัวแปร Sensor หรือโครงสร้าง Packet)
* **สิ่งที่ได้ลงมือปฏิบัติ:**
  * สร้างโปรเจกต์ด้วยคำสั่ง `npm create vite@latest`
  * จัดโครงสร้างโฟลเดอร์แยกส่วนระหว่าง UI (HTML/CSS) และ Logic การควบคุม (TypeScript)
  * การจัดการ DOM และ Event Listeners เพื่อรับคำสั่งจากผู้ใช้งาน

---

### Week 03: การเชื่อมต่ออุปกรณ์ผ่านสายด้วย Web Serial API
* **หลักการทำงาน:** **Web Serial API** ช่วยให้เว็บแอปพลิเคชันสามารถอ่านและเขียนข้อมูลไปยังอุปกรณ์อนุกรม (Serial Devices เช่น ESP32, Arduino) ผ่านพอร์ต USB ได้โดยตรง
* **ขั้นตอนสำคัญในการทำงาน:**
  1. **Request Port:** เรียก `navigator.serial.requestPort()` เพื่อให้ผู้ใช้เลือกพอร์ต COM/TTY
  2. **Open Port:** กำหนดค่าการสื่อสารให้ตรงกับฝั่ง Microcontroller โดยเฉพาะค่า **Baud Rate** (เช่น `115200`)
  3. **Read & Write Streams:** ใช้ `ReadableStream` และ `WritableStream` ร่วมกับ `TextDecoderStream` / `TextEncoderStream` เพื่อแปลงข้อมูลไบต์เป็นข้อความ

* **ตัวอย่างโค้ดพื้นฐาน (Web Serial):**
```typescript
async function connectSerial() {
  try {
    // 1. ขอสิทธิ์เข้าถึงพอร์ตจากผู้ใช้
    const port = await navigator.serial.requestPort();
    // 2. เปิดการเชื่อมต่อที่ความเร็ว 115200 bps
    await port.open({ baudRate: 115200 });
    console.log("เชื่อมต่อ Serial สำเร็จ!");
  } catch (error) {
    console.error("เกิดข้อผิดพลาดในการเชื่อมต่อ:", error);
  }
}
```

---

### Week 04: การเชื่อมต่อแบบไร้สายพลังงานต่ำด้วย Web Bluetooth API (BLE)
* **หลักการทำงาน:** **Web Bluetooth API** เปิดโอกาสให้เบราว์เซอร์สื่อสารกับอุปกรณ์ที่ใช้เทคโนโลยี **Bluetooth Low Energy (BLE)** ผ่านโปรโตคอล **GATT (Generic Attribute Profile)**
* **โครงสร้างของ BLE GATT:**
  * **Server / Peripheral:** ตัวอุปกรณ์ฮาร์ดแวร์ (เช่น บอร์ด ESP32)
  * **Service (UUID):** กลุ่มของฟังก์ชันการทำงาน (เช่น Battery Service, Environmental Sensing)
  * **Characteristic (UUID):** ช่องทางย่อยที่ใช้เก็บค่าข้อมูลจริง สามารถกำหนดสิทธิ์ได้ เช่น `Read`, `Write`, และ `Notify` (แจ้งเตือนอัตโนมัติเมื่อค่าเปลี่ยน)
* **สิ่งที่ได้ลงมือปฏิบัติ:**
  * สแกนหาอุปกรณ์ BLE รอบข้างด้วย `navigator.bluetooth.requestDevice()`
  * เชื่อมต่อ GATT Server และดึงค่าจาก Characteristic
  * ใช้ `startNotifications()` เพื่อรับค่าจากเซนเซอร์แบบ Real-time โดยไม่ต้องคอยส่งคำสั่งถามซ้ำ (Polling)

---

### Week 05: สถาปัตยกรรมแอปพลิเคชัน Monitor & Control
* **การออกแบบระบบ (System Architecture):** การนำความรู้ทั้งหมดมาประกอบเป็นแอปพลิเคชันที่สมบูรณ์ โดยแบ่งหน้าที่การทำงานอย่างชัดเจน (Separation of Concerns):
  1. **Hardware / Transport Layer:** จัดการการเชื่อมต่อ (Serial หรือ BLE) การรับ-ส่งข้อมูลดิบ และการจัดการสถานะการเชื่อมต่อ (Connected / Disconnected)
  2. **Protocol / Parser Layer:** แปลงรูปแบบข้อมูลให้เป็นมาตรฐานเดียวกัน เช่น การรับส่งข้อมูลในรูปแบบ **JSON** (`{"temp": 28.5, "led": 1}`) หรือข้อความคั่นด้วยเครื่องหมาย (`CSV`)
  3. **UI / Presentation Layer:** ส่วนแสดงผล (Monitor) เช่น กราฟ ตัวเลขสถานะ และส่วนควบคุม (Control) เช่น ปุ่มกด สวิตช์เปิด-ปิด (Toggle) หรือแถบเลื่อน (Slider)
* **การจัดการข้อผิดพลาด (Error Handling):** การรับมือเมื่อสายหลุดกะทันหัน หรือข้อมูลที่ส่งมาไม่สมบูรณ์ (Packet loss / Malformed JSON) เพื่อไม่ให้หน้าเว็บค้าง

---

## 🛠️ 3. สรุปการฝึกปฏิบัติ Git & GitHub (Week 06)

ในการจัดทำเอกสารสรุปฉบับนี้ ได้นำเครื่องมือ **Git** และ **GitHub Desktop** มาใช้ในการบริหารจัดการเวอร์ชัน (Version Control) ตามกระบวนการทำงานดังนี้:

1. **Repository Initialization:** สร้าง Repository ใหม่บน GitHub และตั้งค่าเป็น `Public` เพื่อเผยแพร่ผลงาน
2. **Local Cloning:** ใช้ GitHub Desktop ทำการ Clone โปรเจกต์ลงบนเครื่องคอมพิวเตอร์
3. **Markdown Documentation:** เขียนและจัดรูปแบบเอกสารทางเทคนิคด้วยภาษา Markdown (`README.md`)
4. **Commit & Push:** บันทึกการเปลี่ยนแปลงเป็นระยะพร้อมคำอธิบาย (Commit Message) ที่สื่อความหมาย และอัปโหลดขึ้นสู่ Remote Repository

---

## 🔗 4. แหล่งเรียนรู้และเอกสารอ้างอิง (References)

* **คู่มือภาคปฏิบัติ Git & GitHub:** [GitHub Hands-On: A Practical Guide for Beginners](https://github.com/drsanti/github-hands-on)
* **เอกสารประกอบการเรียน ND02:**
  * [Track Index (ND02)](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/README.md)
  * [Documents & Materials](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/docs/README.md)
  * [Course Index (KMUTT ND69)](https://github.com/drsanti/kmutt-nd69/blob/main/README.md)
* **เอกสารมาตรฐานเว็บ (MDN Web Docs):**
  * [Web Serial API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)
  * [Web Bluetooth API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)

---
*จัดทำขึ้นเพื่อเป็นส่วนหนึ่งของกิจกรรมการเรียนรู้รายสัปดาห์ ND02 — Week 06*