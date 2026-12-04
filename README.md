# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายธนพร วรรณวงศ์ (รหัสนักศึกษา 6714951014)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

## ผลการทดสอบการทำงาน

### ภาพแสดงสถานะระบบตอนปกติ (Online)
<img width="1919" height="1079" alt="ser3" src="https://github.com/user-attachments/assets/bf8a2f54-5035-4277-a39e-20734cb5466c" />

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
<img width="1919" height="1079" alt="ser4" src="https://github.com/user-attachments/assets/d6ea534d-a51d-486f-bac7-1a2bb32be7d8" />
