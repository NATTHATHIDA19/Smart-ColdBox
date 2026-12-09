# Smart-ColdBox

**ระบบจำลองการติดตามตำแหน่ง ตรวจสอบความปลอดภัย และควบคุมอุณหภูมิตู้เก็บสินค้าระหว่างขนส่งด้วย FreeRTOS**

[Buy IoT-Based Cold Chain Monitoring System](https://images.openai.com/static-rsc-4/6hSsIL4EWHkUDpOg_45jte5uzAJv1huA4xeQ5ks0-97k1tw1PftNIKde-Vlj0e5swkZUQU5DX21MY3b7PbMwzW5dsiAY6YUbxj9_4tMJdfbN-LEuYBkg2TwSfMf3VrWs9SIahwZG9BuUfW06JEFJUN_LiMNzemA9PuV4b8Q6pnw?purpose=inline)

[ESP32 Secure Entry Tracker](https://images.openai.com/static-rsc-4/v0nFYbNzCSFmvHrhQjEGUCebN_Tc4ahG0pI3iLWWSDH0SGveZHH9PkC9nvGXpUV2y0u1DGVsMNJhp6iDAAhaGwGw03hDVPbHqPbqvuIc6QjpO449_icKtrpOcQWRSKSmPcvpXSNRtQwjtM8yjljQHXfctI1-QcP3B55sbTUfCtM?purpose=inline)

[IoT-based Smart Logistics and Supply Chain Management System](https://images.openai.com/static-rsc-4/Huj0mTrU1VwnR2gT952iOUIpU9cRlHKKR95WBRTRLzr0dAKBLhcXnpQP4NaP1a9U9czgeJMUk8TQq6DaVcHbehordNVl75VhGg7HnhYzmhxZ1qmIPxlXVB5Va0IaEyaqKNzRVYq25MI_v7lefwWBRi7FxvVmAAZzG84fxwnUpCM?purpose=inline)

11

ผมจะออกแบบให้เป็น **ตู้จำลองระบบขนส่งสินค้า** ที่มีอุปกรณ์ทำงานจริง แต่ไม่จำเป็นต้องสร้างตู้แช่เย็นจริง เพื่อควบคุมงบประมาณให้อยู่ในช่วง 1,000–1,500 บาท และเน้นให้เห็นการทำงานของ RTOS อย่างชัดเจน

แนวคิดสำคัญคือ ตู้หนึ่งใบจะสามารถติดตามตำแหน่ง ตรวจสอบผู้เปิดตู้ ตรวจสอบอุณหภูมิ และสั่งงานระบบระบายอากาศอัตโนมัติได้พร้อมกัน

## **1. หลักการและแนวคิดของโครงงาน**

โครงงานนี้เป็นการจำลองระบบขนส่งสินค้าที่ต้องควบคุมสภาพแวดล้อมและความปลอดภัย เช่น อาหารแช่เย็นหรือสินค้าที่ต้องจัดเก็บในอุณหภูมิเหมาะสม

ระบบจะใช้ ESP32 เป็นตัวควบคุมหลัก โดยใช้ FreeRTOS แบ่งการทำงานออกเป็นหลาย Task เพื่อให้แต่ละส่วนทำงานพร้อมกัน

**ฟังก์ชันหลัก 3 ระบบ**

[NEO-6M GPS Module with Antenna | High Accuracy GPS Receiver for Arduin  – Harish Projects](https://images.openai.com/static-rsc-4/CWzksx-_rerRqSx7fXh6lhMku_vVCshrgKrPkeZeLSLM_69o4ja33kVTnGIgtTbt3OmtxNPB7DfGQE3d9uaFM7xLghIdoIOnHj0XKO3gw9FhRN7uu4Rcjc1O4o9XpCulYeh34Rf4VbVSSINUjqGgL1doJ-GP_aHijwLnUeqC5d0?purpose=inline)

**1. GPS Tracking**

ตรวจสอบตำแหน่งของตู้สินค้า และส่งพิกัดผ่าน Wi-Fi ไปแสดงบนเว็บไซต์

[13.56MHz RFID module RC522 RFID Reader Writer module with RFID TAG S50 Fudan Card Key SPI Read Write for Arduino - Educational Engineering Team](https://images.openai.com/static-rsc-4/JlLRw-lZQtgI0aVZum_bUV3hFm-d3szYZuLfbReP54b4gF_nUfdbU9WOhzhdch2nkpZAtOIipwamDuuMclN0c0m00eSBfCYpW3vvcujxDntmdRtt9nGqVtnZxNsoiN8V198wGpE-xzKPsQBW7ur3_VLfHthrsw0AxZubtXTrR7Y?purpose=inline)

**2. RFID Access Control**

ตรวจสอบสิทธิ์ผู้เปิดตู้ หากบัตรถูกต้องจะสั่ง Servo ปลดล็อก หากไม่ถูกต้องจะปฏิเสธและแจ้งเตือน

[2 Pack DS18B20 Temperature Sensor Module Kit with Waterproof Stainless Steel Probe, TO-92 for Arduino and Raspberry Pi – BigaMart](https://images.openai.com/static-rsc-4/2yxg4cRDPguf2OBfdDH7Y6Ost_HdC3Kr1giSj-FLQxiy3LB-D1L7LA97jTjqWgxDcbqrNgTxALGJIkNfBOtUEgKVtzrkeIQimEuzQObAdG0X0baQiS0xHRpMOchL3KnTZBczvEzzdhSqaTzoBMwt2DtwpKZ40TgZN2BmoqtqJQI?purpose=inline)

**3. Automatic Temperature Control**

ตรวจสอบอุณหภูมิและสั่งเปิด-ปิดพัดลมระบายอากาศตามค่าที่กำหนด เพื่อสาธิตการควบคุมอัตโนมัติ

นอกจากนี้ยังมี OLED สำหรับแสดงสถานะ และ Buzzer สำหรับแจ้งเตือน

## **2. ขอบเขตการทำงานของโครงงาน**

| ระบบ         | ความสามารถ                    |
| ------------ | ----------------------------- |
| GPS          | อ่าน Latitude และ Longitude   |
| Wi-Fi        | ส่งข้อมูลไปยังเว็บไซต์        |
| RFID         | ตรวจสอบบัตรที่ได้รับอนุญาต    |
| Door Lock    | Servo ปลดล็อกและล็อกตู้       |
| Temperature  | ตรวจวัดอุณหภูมิภายในตู้       |
| Auto Control | เปิด-ปิดพัดลมอัตโนมัติ        |
| Alarm        | แจ้งเตือนเมื่อเกิดความผิดปกติ |
| Display      | แสดงข้อมูลบน OLED             |

**ขอบเขตที่กำหนดเพื่อไม่ให้งานใหญ่เกินไป**

- ใช้ GPS NEO-6M จำนวน 1 ตัว
- ใช้ RFID RC522 จำนวน 1 ตัว
- ใช้ DS18B20 จำนวน 1 ตัว
- ใช้ Servo Motor จำลองกลอนประตู
- ใช้พัดลม 5V จำลองการควบคุมระบบระบายอากาศ
- ใช้เว็บไซต์แสดงตำแหน่งและสถานะตู้
- ใช้ FreeRTOS เป็นระบบจัดการ Task

## **3. ภาพรวมการทำงานของระบบ (Block Diagram)**

**ESP32 DevKit V1**

Main Controller + FreeRTOS

**Input Devices**

GPS NEO-6M · RFID RC522 · DS18B20 · Reed Switch

**FreeRTOS Task Management**

GPS Task · RFID Task · Sensor Task · Control Task · Communication Task

**Output Devices**

Servo · Fan · Buzzer · OLED

**Communication**

Wi-Fi · Firebase · Website

**Web Dashboard**

GPS Map · Temperature · Access History · System Status

การทำงานจะไม่ใช่การรอให้ GPS เสร็จก่อน แล้วจึงอ่านอุณหภูมิ แต่ละ Task จะทำงานแยกกันตามช่วงเวลาที่กำหนด โดยสื่อสารข้อมูลผ่าน Queue และ Event Group

## **4. รายการอุปกรณ์ทั้งหมด (Hardware)**

ราคาด้านล่างเป็นราคาประมาณสำหรับวางแผนจัดซื้อ อาจเปลี่ยนตามร้านค้าและคุณภาพอุปกรณ์

[ESP32 WiFi Bluetooth Geliştirme Kartı CP2102 Driver DevKit V1 30 Pin Mikrodenetleyici Fiyatı | Reyonex](https://images.openai.com/static-rsc-4/MTawsEDORl9L7HNq_MYc53JadxxhmAcE9qhTXbQXXhbnu-ztx_r7j3TrkyacsUsZqUR7uuhDQYo57mEapIQaOGzOJBTsjqwKD-v6OAPCZ0H-PcWi8l3AFsXxBCVLZRE-h13XTLCWZpF4M7ng69eyu16Mg25AlpFzTTxiXJlwBsQ?purpose=inline)

**1. ESP32 DevKit V1**

อุปกรณ์หลัก

- จำนวน 1 บอร์ด
- ควบคุมอุปกรณ์ทั้งหมด
- รองรับ Wi-Fi และ FreeRTOS

  ประมาณ 150–220 บาท

[UBLOX NEO-6M GPS Module with EEPROM for MWC/AeroQuad GY-NEO6MV2 | Maamoon Est. | Electronics Online Store Egypt](https://images.openai.com/static-rsc-4/2lfClBA3KmO3kdKF5c19FDT7c7IKbGiYbBWDMhHXtOER14ezdIDT631dYjKUGIZAV_3apNkWbA_5fpWh8BSbPvgNnlvEzF_D2__za10GRHI4tVJKnaN-f4bYNWnwbri3MgujnKWt86pGh5t-61qelJKPTJC_x9kfVAF_61UMVjU?purpose=inline)

**2. GPS NEO-6M**

- จำนวน 1 ตัว
- รับพิกัดตำแหน่ง
- เชื่อมต่อ ESP32 ผ่าน UART

  ประมาณ 100–180 บาท

[RFID Reader Module RC522  – Harish Projects](https://images.openai.com/static-rsc-4/Yz4lRif0-i9R4VmjhaT7UkBbUNK59Gk9CSNJ3L4D4BpuX1Hbl9aQPZTMA27lh78Y_DgwfNTgPmnjkwdO9uikwgwsQx4xUgcXWIcnMTQSjBGBE3GVHKCpKMlvHK3IxjjM2ncC_gzxQnzin4sENmwdoluvLfzLyJQqVCs1fkYc11c?purpose=inline)

**3. RFID RC522**

- จำนวน 1 ชุด
- ใช้บัตรสำหรับยืนยันตัวผู้เปิดตู้
- สื่อสารผ่าน SPI

  ประมาณ 40–80 บาท

[Waterproof probe with temperature sensor DS18B20 Botland - Robotic Shop](https://images.openai.com/static-rsc-4/jWpYvynO35hHhbkYqRMjmVLM8lQ27fMJmFgnNikMDjFiKuiK7_pylSd9fBlnp00yY0kRVVTWvRAxi4iagLIWSxDBDBysKiq-khBhVf6-YzaKFEWfAUhBXEk2qDBpblj2FLah7zWS4CmYT1eN-E06pPbPoDgLG7ks_YhcHEY669I?purpose=inline)

**4. DS18B20**

- จำนวน 1 ตัว
- ตรวจวัดอุณหภูมิ
- เชื่อมต่อผ่าน OneWire

  ประมาณ 40–70 บาท

[Tower Pro SG90 9g Micro Servo 180° & 360° | Arduino RC | NZ Stock  – NZN Electronics](https://images.openai.com/static-rsc-4/xZqrxLFyiGki-8m_kkmy5ybKX2ZLwxGJ7_JvzSqny8BFEgp5mwMCqJ3lY0uXUHsn6CtnMHmjSLg7MYbgAS-Q3solcksiV9YG6JlZqBnSMnz5lifZH7kmmr0iLloqF85g-nsk13LYRLTxYl6qXzjESoW9YI6Urg-sb2u3qXWKt0s?purpose=inline)

**5. Servo Motor SG90**

- จำนวน 1 ตัว
- จำลองกลอนล็อกประตูตู้

  ประมาณ 35–60 บาท

[Shopee Brasil | Ofertas incríveis. Melhores preços do mercado](https://images.openai.com/static-rsc-4/h6BXOQE9GeqDIwCpLnmWli7pfOUxtW8aeY5aIOSO8_pqpxjYd0TFJNU75uo7CAXklsxlG67sABHQCFIzH_B403TXdHsdfWoJEojgnhkkaNHHYQaai_KziPNw0fcCokBDXt-2i7hAOxHwb2T5j2L6hIrvSrgSJhBBmwDMVOFndcI?purpose=inline)

**6. พัดลม DC 5V**

- จำนวน 1 ตัว
- จำลองการระบายอากาศ
- ควบคุมผ่าน MOSFET

  ประมาณ 35–60 บาท

[Monday Kids 0.96 inch IIC Serial Yellow Blue OLED Display Module 128X64 I2C SSD1306 12864 LCD Screen Board GND VCC SCL SDA 0.96" for Arduino](https://images.openai.com/static-rsc-4/VSKpLSAQOUofLqKWROX1Hp84XwNaVX17L4uj4dQvyyvG_HBUPT0ZbdrcralwA7LQM3Q-CmBI5ht-eJblLw77jpsOolM1f4WvNn4txSSAldm6Ak5NINmZg3wxNnOrarWlwm5V5ZNfBBwn2oHoFC6yZW94qE2bS3dcWZjy1JyUf4g?purpose=inline)

**7. OLED 0.96 นิ้ว**

- จำนวน 1 จอ
- แสดงอุณหภูมิ สถานะ GPS และประตู

  ประมาณ 45–75 บาท

[Active Buzzer Module - 3.3-5V | Fastbit Embedded](https://images.openai.com/static-rsc-4/yBuBBKx8e5NIxynAB3FjGmJcCcF1QIOpQ4_FoCHe48JG-N2SlaOWFkciP9boyeCcwrWSZd-iTgmj_y5yaq6-DZBldMKy8TOWmCqhyS6cDGtMaN6ysL97ScWskV5i4od6oryDoIdMWqZrMiAaC6b5LwP_c72yu51myICTl6w2ZY0?purpose=inline)

**8. Active Buzzer**

- จำนวน 1 ตัว
- แจ้งเตือนเมื่อบัตรไม่ถูกต้องหรือเกิดความผิดปกติ

  ประมาณ 10–25 บาท

[Shopee Philippines | Shop Online with Promos and Vouchers](https://images.openai.com/static-rsc-4/ii8KuBA8ADaoaA1PZ9dOB5Y0vjjyIbOdzcrGXNl7QyU8tsUhJ6tMxv0hMrSmz9K7Qmwp5s8XNQqG7bFAAy_VLAB-yP_i1p0u913c9ljvM_4D4SYqAWOPw5fzHN1D0M5vNuVWGd7OtBSzEjDfSLlMWL_QHW7tcdpqpm28DqhprzI?purpose=inline)

**9. Magnetic Reed Switch**

- จำนวน 1 ชุด
- ตรวจสอบว่าประตูเปิดหรือปิด

  ประมาณ 15–30 บาท

[Module điều khiển động cơ DC dùng MOSFET PWM 5V-36V 15A 			 			 			 Linh Kiện 888](https://images.openai.com/static-rsc-4/up_sdTdV83ODlDEKttQigfqB1a_tNn1CBxGqqmBNlPlPhwd2ysLXgHc5xaFsKmyNNhXo71Pphh3TqLJFIuyY0vyHR7LClXm6nkCSTA6WuO_583J8kNoe25g4Jui8fnfrgiS9FVTbdxHrjyokM3NUmLryefoU4RZqmm7aJpvzXXo?purpose=inline)

**10. MOSFET Driver**

- จำนวน 1 ตัว
- ใช้ควบคุมการจ่ายไฟให้พัดลม

  ประมาณ 25–50 บาท

อุปกรณ์ประกอบเพิ่มเติม:

- ตัวต้านทาน 4.7kΩ สำหรับ DS18B20
- สาย Jumper และ Breadboard
- แหล่งจ่ายไฟ USB 5V ที่จ่ายกระแสเพียงพอ
- กล่องจำลองตู้สินค้า
- ตัวต้านทานและอุปกรณ์ประกอบวงจร

## **5. การกำหนด GPIO ของ ESP32**

ผมกำหนดขา GPIO ให้โดยคำนึงถึงการไม่ชนกันระหว่างอุปกรณ์ และหลีกเลี่ยงขาที่มีข้อจำกัดในการบูต

| อุปกรณ์       | ESP32 GPIO   | รูปแบบการเชื่อมต่อ |
| ------------- | ------------ | ------------------ |
| GPS TX        | GPIO16 (RX2) | UART2              |
| GPS RX        | GPIO17 (TX2) | UART2              |
| RFID SDA/SS   | GPIO5        | SPI                |
| RFID SCK      | GPIO18       | SPI                |
| RFID MOSI     | GPIO23       | SPI                |
| RFID MISO     | GPIO19       | SPI                |
| RFID RST      | GPIO27       | Digital            |
| DS18B20 DATA  | GPIO4        | OneWire            |
| OLED SDA      | GPIO21       | I2C                |
| OLED SCL      | GPIO22       | I2C                |
| Servo Signal  | GPIO26       | PWM                |
| Fan MOSFET IN | GPIO25       | Digital/PWM        |
| Buzzer        | GPIO33       | Digital            |
| Reed Switch   | GPIO32       | Digital Input      |

GPIO จัดสรรแล้ว

ขา 3.3V และ GND ใช้ร่วมกันตามความเหมาะสม โดยอุปกรณ์ SPI, I2C และ UART ใช้บัสคนละชุด จึงสามารถทำงานร่วมกันได้

## **6. วงจร Schematic และการต่ออุปกรณ์**

### **6.1 วงจรภาพรวม**

[ESP32-Based Multifunctional Sensor System with RFID and User Feedback - How-to Guide and Editable Circuit | Cirkit Designer](https://images.openai.com/static-rsc-4/k69LF54GjRjot3aa09RV94TKwzI2o0YW5vX1NzCAOpjDGwVHoxQb4LTObmC7muRxrYGYjXSLAiBbYZxYc7xJjnnGFXLEQw4tzVlL_hDlgn-rpp4NPnGQjW7EOzK9Wrj0Q1ZmaVXWXcOEeEsc3jLkS1_keym91v_c-Rvpa9JfyXs?purpose=inline)

[docs.cirkitdesigner.com](https://docs.cirkitdesigner.com/project/published/dbd3afbd-938c-4e81-985a-62b14175cc0d/esp32-based-multifunctional-sensor-system-with-rfid-and-user-feedback?utm_source=chatgpt.com)

ภาพนี้ใช้เป็นภาพอ้างอิงการจัดวางอุปกรณ์ ส่วนการต่อจริงให้ยึดตาราง GPIO และรายละเอียดด้านล่างเป็นหลัก

### **6.2 การต่อวงจรแยกตามอุปกรณ์**

**A. GPS NEO-6M**

| GPS | ESP32                       |
| --- | --------------------------- |
| VCC | 3.3V หรือแรงดันตามรุ่นโมดูล |
| GND | GND                         |
| TX  | GPIO16                      |
| RX  | GPIO17                      |

GPS ส่งข้อมูล NMEA ผ่าน UART2 โดยใช้ไลบรารี TinyGPSPlus ช่วยแยก Latitude และ Longitude

**B. RFID RC522**

| RC522  | ESP32  |
| ------ | ------ |
| 3.3V   | 3.3V   |
| GND    | GND    |
| SDA/SS | GPIO5  |
| SCK    | GPIO18 |
| MOSI   | GPIO23 |
| MISO   | GPIO19 |
| RST    | GPIO27 |

ข้อควรระวัง: RC522 ใช้ไฟ 3.3V ห้ามจ่าย 5V ให้โมดูล และไม่ควรป้อนสัญญาณ 5V เข้า GPIO ของ ESP32

**C. DS18B20**

| DS18B20 | ESP32 |
| ------- | ----- |
| VDD     | 3.3V  |
| GND     | GND   |
| DATA    | GPIO4 |

ใส่ตัวต้านทาน 4.7kΩ ระหว่าง DATA กับ 3.3V เพื่อให้สัญญาณ OneWire ทำงานได้เสถียร

**D. OLED**

| OLED | ESP32  |
| ---- | ------ |
| VCC  | 3.3V   |
| GND  | GND    |
| SDA  | GPIO21 |
| SCL  | GPIO22 |

**E. Servo Motor SG90**

| Servo               | การต่อ           |
| ------------------- | ---------------- |
| VCC (แดง)           | แหล่งจ่าย 5V แยก |
| GND (น้ำตาล/ดำ)     | GND ร่วม         |
| Signal (ส้ม/เหลือง) | GPIO26           |

ไม่ควรจ่ายไฟให้ Servo จากขา 3.3V ของ ESP32 เพราะอาจทำให้บอร์ดรีเซตเมื่อ Servo เคลื่อนที่

**F. พัดลม 5V ผ่าน MOSFET**

```
แหล่งจ่าย +5V
      |
      +------ Fan (+)
                Fan (-)
                  |
               MOSFET
                  |
                 GND

ESP32 GPIO25 ---- Gate/Input
ESP32 GND ------- GND ร่วม
```

เลือก MOSFET ที่รองรับ Logic Level 3.3V และกระแสของพัดลม โดยใช้โมดูลขับที่มีวงจรป้องกันเหมาะสม

**G. Reed Switch และ Buzzer**

- Reed Switch ต่อระหว่าง GPIO32 กับ GND และตั้งค่า `INPUT_PULLUP`
- Buzzer ใช้ Active Buzzer ที่รองรับแรงดันควบคุม 3.3V หรือใช้ทรานซิสเตอร์ขับตามชนิดโมดูล

**ข้อควรระวังเรื่องไฟเลี้ยง**

Servo และพัดลมควรใช้แหล่งจ่าย 5V ที่จ่ายกระแสได้เพียงพอ ส่วน ESP32 สามารถใช้ USB แยกได้ โดยต้องต่อ GND ร่วมกัน ห้ามนำ 5V ไปต่อเข้าขา GPIO หรือขา 3.3V

## **7. งบประมาณโครงงาน**

ผมจัดงบให้ไม่เกิน 1,500 บาท โดยเลือกใช้อุปกรณ์ที่จำเป็นต่อการสาธิตทั้ง 3 ระบบ

| รายการ                        | ราคาประมาณ    |
| ----------------------------- | ------------- |
| ESP32 DevKit V1               | 180 บาท       |
| GPS NEO-6M                    | 140 บาท       |
| RFID RC522 พร้อมบัตร          | 60 บาท        |
| DS18B20                       | 50 บาท        |
| Servo SG90                    | 45 บาท        |
| พัดลม 5V                      | 45 บาท        |
| OLED 0.96 นิ้ว                | 55 บาท        |
| Buzzer                        | 15 บาท        |
| Reed Switch                   | 20 บาท        |
| MOSFET Driver                 | 35 บาท        |
| Breadboard + Jumper           | 100 บาท       |
| Power Supply 5V               | 120 บาท       |
| กล่องจำลองตู้สินค้า           | 150 บาท       |
| ตัวต้านทานและอุปกรณ์เบ็ดเตล็ด | 50 บาท        |
| **รวม**                       | **1,065 บาท** |

งบประมาณเป้าหมาย

# **1,065 บาท**

งบสูงสุด

**1,500 บาท**

เหลืองบประมาณ 435 บาท

ราคาเป็นประมาณการ ยังไม่รวมค่าขนส่ง และอาจต้องปรับตามอุปกรณ์จริง

งบที่เหลือสามารถใช้สำหรับซื้อสายไฟเพิ่ม อุปกรณ์ยึดประตู หรือวัสดุทำตู้ให้สวยงามขึ้น

## **8. การออกแบบ FreeRTOS Task**

ส่วนนี้เป็นหัวใจสำคัญของโครงงาน เพราะต้องแสดงให้เห็นว่าใช้ RTOS ในการจัดการงานจริง

ผมเสนอให้แบ่งออกเป็น 6 Tasks

| Task                  | หน้าที่              | Priority |
| --------------------- | -------------------- | -------- |
| Task 1: Temperature   | อ่านอุณหภูมิ         | 3        |
| Task 2: GPS           | อ่านพิกัด GPS        | 2        |
| Task 3: RFID          | ตรวจสอบบัตร          | 3        |
| Task 4: Control       | ควบคุมพัดลมและ Servo | 4        |
| Task 5: Display       | แสดงผล OLED          | 1        |
| Task 6: Communication | ส่งข้อมูลไปเว็บไซต์  | 1        |

### **รายละเอียดการทำงานแต่ละ Task**

**Task 1: Temperature Task**

- อ่านค่า DS18B20 ทุก 1 วินาที
- ส่งค่าอุณหภูมิผ่าน Queue
- ตรวจสอบว่าอุณหภูมิสูงหรือต่ำกว่าค่าที่กำหนด

**Task 2: GPS Task**

- อ่านข้อมูล GPS ผ่าน UART2
- แยก Latitude และ Longitude
- ตรวจสอบว่ามีพิกัดที่ใช้ได้หรือไม่
- ส่งพิกัดผ่าน Queue ไปยัง Communication Task

**Task 3: RFID Task**

- ตรวจสอบว่ามีบัตรถูกแตะหรือไม่
- เปรียบเทียบ UID กับรายการบัตรที่อนุญาต
- หากถูกต้อง ส่ง Event เพื่อขอปลดล็อก
- หากไม่ถูกต้อง ส่ง Event แจ้งเตือน

**Task 4: Control Task**

เป็น Task ที่มีความสำคัญสูงสุด

- รับข้อมูลอุณหภูมิ
- ตรวจสอบสถานะประตู
- ควบคุมพัดลมอัตโนมัติ
- ควบคุม Servo เมื่อได้รับสิทธิ์จาก RFID
- สั่งแจ้งเตือนเมื่อพบความผิดปกติ

**Task 5: Display Task**

- แสดงอุณหภูมิ
- แสดงสถานะ GPS
- แสดงสถานะประตู
- แสดงสถานะระบบระบายอากาศ

**Task 6: Communication Task**

- เชื่อมต่อ Wi-Fi
- ส่งข้อมูลไป Firebase
- อัปเดตข้อมูลบนเว็บไซต์
- จัดการการเชื่อมต่อเมื่อ Wi-Fi หลุด

### **การใช้เทคนิค FreeRTOS**

| เทคนิค         | นำไปใช้ทำอะไร                         |
| -------------- | ------------------------------------- |
| Task           | แบ่งงานเป็น 6 ส่วน                    |
| Queue          | ส่งข้อมูล GPS และอุณหภูมิ             |
| Mutex          | ป้องกันการเข้าถึง OLED พร้อมกัน       |
| Event Group    | แจ้งสถานะประตูและอุณหภูมิผิดปกติ      |
| Software Timer | ตั้งเวลาล็อกประตูอัตโนมัติ            |
| Task Priority  | ให้ความสำคัญกับการควบคุมก่อนการแสดงผล |

ข้อแนะนำ: ควรให้ Task ที่อ่าน GPS ใช้ UART แบบไม่บล็อกการทำงาน และจัดการการอ่าน DS18B20 แบบ asynchronous หรือแยกช่วงเริ่มแปลงค่าและอ่านผล เพื่อไม่ให้ Task อื่นต้องรอเซนเซอร์

### **ตัวอย่างลำดับการทำงาน**

```

          ESP32 FreeRTOS
                 |
       +---------+---------+
       |         |         |
   Temperature  GPS      RFID
       |         |         |
       v         v         v
     Queue     Queue    Event Group
       |         |         |
       +---------+---------+
                 |
                 v
           Control Task
                 |
       +---------+---------+
       |         |         |
     Servo      Fan      Buzzer
       |
       v
    Door Lock

       GPS + Temperature
                 |
                 v
         Communication
                 |
                 v
          Firebase / Web

```

## **9. การออกแบบเว็บไซต์ Dashboard**

ผมแนะนำให้ทำเว็บไซต์เพื่อแสดงข้อมูลจาก ESP32 โดยใช้ Firebase เป็นตัวกลาง

[브런치](https://images.openai.com/static-rsc-4/96ra5lZEavf15u-utSPskEFO2CQQfykiK-FAYEFB33295kzWuH3aTHNtk5y9-PeyLpN6ZtY7ZMgzt1rbMFf_j8de2qnPdPow_1rGgCRg4ii-XXczTd9xbb1t2exYJej6o32O4VQmkaXlqIx7llO7TjcnB9Uwthx_2VUSzoXLHOI?purpose=inline)

[brunch.co.kr](https://brunch.co.kr/%40connectus/448?utm_source=chatgpt.com)

เว็บไซต์ควรมี 4 ส่วนหลัก

| หน้า Dashboard | ข้อมูลที่แสดง                  |
| -------------- | ------------------------------ |
| GPS Tracking   | ตำแหน่งตู้สินค้าบนแผนที่       |
| Temperature    | อุณหภูมิแบบ Real-time          |
| Security       | ประวัติการแตะบัตรและสถานะประตู |
| System Status  | สถานะพัดลมและการเชื่อมต่อ      |

เทคโนโลยีที่ใช้:

- HTML, CSS, JavaScript
- Firebase Realtime Database
- Leaflet + OpenStreetMap
- Chart.js

การทำงานคือ ESP32 ส่งข้อมูลผ่าน Wi-Fi ไป Firebase แล้วเว็บไซต์ดึงข้อมูลมาแสดงผล

หมายเหตุ: ต้องมี Wi-Fi ที่ใช้งานได้ และ GPS ต้องรับสัญญาณดาวเทียมได้ก่อนจึงจะมีพิกัดที่เชื่อถือได้

## **10. ลำดับการทำงานของโครงงาน (Flowchart)**

\#chatgpt-mermaid-\_r_12m\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_12m\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_12m\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_12m\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_12m\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_12m\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_12m\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_12m\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_12m\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_12m\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_12m\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_12m\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_12m\_ p{margin:0;}#chatgpt-mermaid-\_r_12m\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_12m\_ .label text,#chatgpt-mermaid-\_r_12m\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ .node rect,#chatgpt-mermaid-\_r_12m\_ .node circle,#chatgpt-mermaid-\_r_12m\_ .node ellipse,#chatgpt-mermaid-\_r_12m\_ .node polygon,#chatgpt-mermaid-\_r_12m\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ .rough-node .label text,#chatgpt-mermaid-\_r_12m\_ .node .label text,#chatgpt-mermaid-\_r_12m\_ .image-shape .label,#chatgpt-mermaid-\_r_12m\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_12m\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ .rough-node .label,#chatgpt-mermaid-\_r_12m\_ .node .label,#chatgpt-mermaid-\_r_12m\_ .image-shape .label,#chatgpt-mermaid-\_r_12m\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_12m\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_12m\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_12m\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_12m\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_12m\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_12m\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_12m\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_12m\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_12m\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_12m\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_12m\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_12m\_ .icon-shape,#chatgpt-mermaid-\_r_12m\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_12m\_ .icon-shape p,#chatgpt-mermaid-\_r_12m\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_12m\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_12m\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_12m\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_12m\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_12m\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_12m\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_12m\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_12m\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_12m\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_12m\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_12m\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_12m\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_12m\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_12m\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_12m\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_12m\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ .node rect,#chatgpt-mermaid-\_r_12m\_ .node circle,#chatgpt-mermaid-\_r_12m\_ .node ellipse,#chatgpt-mermaid-\_r_12m\_ .node polygon,#chatgpt-mermaid-\_r_12m\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_12m\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_12m\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_12m\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_12m\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_12m\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}StartInitialize ESP32Create FreeRTOS TasksRead TemperatureRead GPSScan RFIDTemperatureTurn Fan ONMaintain Fan StateTurn Fan OFFAuthorized?Unlock ServoAlarmSend GPS DataUpdate DisplayUpdate WebsiteHighNormalLowYesNo

## **11. แผนการทดสอบและสาธิต**

ผมแนะนำให้เตรียมการสาธิตทั้งหมด 6 สถานการณ์ เพื่อให้อาจารย์เห็นการทำงานครบทุกฟังก์ชัน

| สถานการณ์         | ผลลัพธ์ที่ต้องการ        |
| ----------------- | ------------------------ |
| 1. เปิดระบบ       | ESP32 เริ่มทำงานทุก Task |
| 2. GPS รับพิกัด   | เว็บไซต์แสดงตำแหน่ง      |
| 3. แตะบัตรถูกต้อง | Servo ปลดล็อกประตู       |
| 4. แตะบัตรผิด     | Buzzer แจ้งเตือน         |
| 5. อุณหภูมิสูง    | พัดลมเปิดอัตโนมัติ       |
| 6. อุณหภูมิลดลง   | พัดลมปิดอัตโนมัติ        |

สำหรับการสาธิตอุณหภูมิ สามารถใช้การเปลี่ยนแปลงอุณหภูมิจริงหรือทดสอบด้วยค่าเซนเซอร์ที่เปลี่ยนแปลงจริงได้ ไม่ควรใช้การเปลี่ยนค่าตัวแปรแทนเซนเซอร์เพียงอย่างเดียวในการสาธิตระบบจริง

## **12. การแบ่งหน้าที่สมาชิก 2 คน**

**สมาชิกคนที่ 1: Hardware & Sensor**

- ต่อวงจร ESP32
- GPS NEO-6M
- RFID RC522 และ Servo
- DS18B20 และพัดลม
- ทดสอบอุปกรณ์แต่ละส่วน

  **สมาชิกคนที่ 2: Software & RTOS**
- เขียนโปรแกรม FreeRTOS
- สร้างและจัดการ Tasks
- Queue, Mutex และ Event Group
- พัฒนา Firebase และเว็บไซต์
- ทดสอบการทำงานร่วมกัน

  **งานที่ทำร่วมกัน**
- ออกแบบตู้จำลอง
- รวมระบบ Hardware และ Software
- ทดสอบสถานการณ์ต่าง ๆ
- จัดทำรายงานและนำเสนอ

## **13. ข้อจำกัดและสิ่งที่ต้องระวัง**

1. GPS NEO-6M ควรทดสอบกลางแจ้ง เพราะรับสัญญาณในอาคารได้ไม่ดี
2. RFID RC522 เป็นระบบยืนยันบัตรระดับต้นแบบ ไม่ใช่ระบบรักษาความปลอดภัยระดับสูง
3. พัดลม 5V เป็นเพียงการจำลองระบบระบายอากาศ ไม่สามารถทำความเย็นต่ำกว่าอุณหภูมิห้องได้
4. หาก Wi-Fi หลุด ระบบตรวจวัดอุณหภูมิและควบคุมอุปกรณ์ภายในตู้ควรยังทำงานต่อได้
5. ควรให้ระบบควบคุมทำงานใน ESP32 เป็นหลัก ไม่พึ่งเว็บไซต์ในการตัดสินใจเปิด-ปิดพัดลม

# **14. แผนการพัฒนาโครงงาน**

ผมแนะนำให้ทำตามลำดับนี้ เพื่อไม่ให้สมาชิกทั้งสองคนต้องแก้ปัญหาทุกระบบพร้อมกัน

1. **สัปดาห์ที่ 1: เตรียม Hardware**

   ต่อ ESP32, GPS, RFID และ DS18B20 ทดสอบแยกทีละอุปกรณ์
2. **สัปดาห์ที่ 2: พัฒนา FreeRTOS**

   สร้าง Task, Queue, Mutex และ Event Group ให้ทำงานร่วมกัน
3. **สัปดาห์ที่ 3: ระบบควบคุมและเว็บไซต์**

   เพิ่ม Servo, Fan, Buzzer และเชื่อมต่อ Firebase
4. **สัปดาห์ที่ 4: รวมระบบและทดสอบ**

   สร้างตู้จำลอง ทดสอบทุกสถานการณ์ และเตรียมสาธิต

## **15. สรุปข้อเสนอโครงงานสำหรับนำเสนออาจารย์**

# Smart Cold Chain Tracking & Security System

**ระบบติดตามตำแหน่ง ตรวจสอบความปลอดภัย และควบคุมอุณหภูมิตู้เก็บสินค้าระหว่างขนส่งด้วย RTOS**

**หลักการและเหตุผล**

การขนส่งสินค้าบางประเภทจำเป็นต้องมีการควบคุมอุณหภูมิและตรวจสอบความปลอดภัยระหว่างการขนส่ง หากไม่มีระบบติดตามและตรวจสอบที่เหมาะสม อาจทำให้สินค้าได้รับความเสียหายหรือเกิดการเข้าถึงตู้สินค้าโดยไม่ได้รับอนุญาต

โครงงานนี้จึงนำ ESP32 และ FreeRTOS มาพัฒนาระบบจำลองตู้เก็บสินค้าระหว่างขนส่ง โดยสามารถติดตามตำแหน่ง ตรวจสอบสิทธิ์ผู้เปิดตู้ และควบคุมระบบระบายอากาศตามอุณหภูมิที่ตรวจวัดได้

**วัตถุประสงค์**

1. เพื่อพัฒนาระบบตรวจสอบตำแหน่งตู้สินค้าด้วย GPS
2. เพื่อพัฒนาระบบยืนยันตัวผู้เปิดตู้ด้วย RFID
3. เพื่อพัฒนาระบบตรวจวัดและควบคุมอุณหภูมิอัตโนมัติ
4. เพื่อประยุกต์ใช้ FreeRTOS ในการจัดการงานหลายงานพร้อมกัน
5. เพื่อแสดงข้อมูลสถานะของระบบผ่านเว็บไซต์

**ขอบเขตของโครงงาน**

- ใช้ ESP32 DevKit V1 เป็นตัวควบคุมหลัก
- ใช้ GPS NEO-6M สำหรับตรวจสอบตำแหน่ง
- ใช้ RFID RC522 สำหรับยืนยันตัวผู้เปิดตู้
- ใช้ DS18B20 สำหรับตรวจวัดอุณหภูมิ
- ใช้ Servo Motor จำลองการล็อกและปลดล็อกประตู
- ใช้พัดลม DC 5V จำลองการควบคุมระบบระบายอากาศ
- ใช้ FreeRTOS แบ่งการทำงานเป็นหลาย Task
- ส่งข้อมูลผ่าน Wi-Fi ไปยังเว็บไซต์ Dashboard

**เครื่องมือและเทคโนโลยี**

ESP32, FreeRTOS, GPS NEO-6M, RFID RC522, DS18B20, Servo Motor, DC Fan, Firebase และ Web Dashboard

**งบประมาณโดยประมาณ:** 1,000–1,500 บาท

**จำนวนสมาชิก:** 2 คน

## **16. ขั้นตอนต่อไปที่ผมแนะนำ**

ก่อนเริ่มซื้ออุปกรณ์ ผมอยากให้เราออกแบบชิ้นงานให้ชัดเจนก่อน โดยเฉพาะตำแหน่งติดตั้งอุปกรณ์และวงจรจริง

ผมสามารถจัดทำต่อเป็นชุดแบบก่อสร้างได้ โดยมี 3 ส่วนสำคัญ:

1. **Schematic ฉบับละเอียด:** วาดวงจรเชื่อมต่อ ESP32 กับอุปกรณ์ทุกตัว พร้อมหมายเลข GPIO, VCC, GND และวงจรขับ
2. **PCB Layout:** ออกแบบแผงวงจรใน KiCad สำหรับ ESP32 และอุปกรณ์เชื่อมต่อ
3. **โครงสร้างตู้จำลอง:** ออกแบบตำแหน่ง GPS, RFID, Servo, Sensor, OLED และพัดลม ว่าควรติดตั้งตรงไหน

จุดที่ผมแนะนำเป็นพิเศษคือ ให้ GPS อยู่ด้านบนของตู้, RFID อยู่บริเวณด้านหน้าใกล้ประตู, Servo อยู่ด้านในบริเวณกลอนประตู และ DS18B20 อยู่ภายในตู้ เพื่อให้ชิ้นงานดูเป็นระบบขนส่งสินค้าจริงครับ

ถ้าคุณต้องการ ฉันสามารถ:

- ต่อเนื่องการออกแบบ Task FreeRTOS
- ขยายสคริปต์การเชื่อมต่อและควบคุมอุปกรณ์
- สร้างแผนการทดสอบและตรวจสอบโครงงาน
