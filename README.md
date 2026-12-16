<div align="center">
  <img src="assets/cover-banner.svg" alt="Smart Watering Tower Banner" width="100%"/>

  <br/><br/>

  <h1>🌱 Smart Watering Tower — Hệ Thống Tưới Cây Tự Động 2-DOF</h1>

  <p>
    <strong>Closed-Loop Automated Plant Irrigation System using STM32 Nucleo-F411RE, 2-DOF Pan/Tilt Mechanism, ToF VL53L0X &amp; MATLAB/Simulink</strong>
    <br/>
    <em>Hệ thống tưới cây tự động vòng kín ứng dụng STM32 Nucleo-F411RE, cơ cấu xoay 2 bậc tự do (Pan/Tilt), cảm biến khoảng cách ToF VL53L0X &amp; mô hình hóa trên MATLAB/Simulink</em>
  </p>

  <p>
    <img src="https://img.shields.io/badge/MCU-STM32%20Nucleo--F411RE-00BFA5?style=for-the-badge&logo=stmicroelectronics&logoColor=white" alt="STM32"/>
    <img src="https://img.shields.io/badge/Modeling-MATLAB%20%2F%20Simulink-FF8A00?style=for-the-badge&logo=mathworks&logoColor=white" alt="Simulink"/>
    <img src="https://img.shields.io/badge/Control-Discrete%20PID%20%2B%206--State%20FSM-00B8FF?style=for-the-badge" alt="PID + FSM"/>
    <img src="https://img.shields.io/badge/Mechanism-2--DOF%20Pan%2FTilt%20Servo-2ECC71?style=for-the-badge" alt="2-DOF"/>
    <img src="https://img.shields.io/badge/Hardware-KiCad%20Schematic-314CB0?style=for-the-badge&logo=kicad&logoColor=white" alt="KiCad"/>
    <img src="https://img.shields.io/badge/License-MIT-94A3B8?style=for-the-badge" alt="MIT License"/>
  </p>

  <p>
    <strong>Skills Demonstrated:</strong>
    <code>Embedded Systems (STM32F411RE)</code> •
    <code>Closed-Loop Control (Discrete PID)</code> •
    <code>Finite State Machine (FSM)</code> •
    <code>MATLAB / Simulink (MBED)</code> •
    <code>Sensor Fusion (I2C ToF + 12-bit ADC)</code> •
    <code>Power &amp; Schematic Design (KiCad)</code>
  </p>
</div>

---

## 📖 Tổng quan dự án / Project Overview

**Smart Watering Tower** là hệ thống tưới cây tự động thông minh có khả năng **quét và lập bản đồ vị trí chậu cây** bằng cảm biến khoảng cách laser **ToF VL53L0X**, kết hợp **cơ cấu 2 bậc tự do (2-DOF Pan/Tilt)** để định hướng vòi phun chính xác tới từng chậu cần nước. Thay vì bật/tắt (ON/OFF) thông thường, lưu lượng máy bơm được điều tiết mượt mà thông qua **bộ điều khiển PID rời rạc** và **máy trạng thái hữu hạn (FSM 6 trạng thái)** chạy thời gian thực trên **STM32 Nucleo-F411RE**.

> **Smart Watering Tower** is an intelligent closed-loop irrigation system that autonomously **scans and maps plant pot coordinates** using a **VL53L0X Time-of-Flight (ToF)** sensor and directs a **2-DOF pan/tilt nozzle** toward the target pot. Pump flow is smoothly regulated via a **discrete PID controller** orchestrated by a **6-state Finite State Machine (FSM)** running on an **STM32 Nucleo-F411RE**.

### 📊 Thông số kỹ thuật chính / Key Specifications

| Thông số / Parameter | Giá trị / Value | Ghi chú / Notes |
| :--- | :--- | :--- |
| **Phạm vi quét & định vị / Scan Range** | $10^\circ \to 160^\circ$, $20\text{–}60\text{ cm}$ | Servo Pan + cảm biến ToF VL53L0X (`0x29`) |
| **Chu kỳ lấy mẫu PID / Sampling Period** | $T_s = 0.5\text{ s}$ | Rời rạc hóa bằng phương pháp Backward Euler |
| **Chu kỳ giám sát ẩm / Monitor Interval** | $1.0\text{ s}$ | Đọc ADC 12-bit từ 2 cảm biến độ ẩm (`PA0`, `PA1`) |
| **Tín hiệu PWM Servo / Servo PWM** | $50\text{ Hz}$ ($T = 20\text{ ms}$) | Độ rộng xung $0.9 \to 1.9\text{ ms}$ ($0^\circ \to 160^\circ$) |
| **Tín hiệu PWM Bơm / Pump PWM** | $2\text{ kHz}$ | Điều khiển bơm R385 12V qua MOSFET `D4184` |

---

## 🏗️ Kiến trúc hệ thống & Thuật toán / System Architecture & Control

### 1. Sơ đồ luồng tín hiệu vòng kín / Closed-Loop Signal Flow

```mermaid
flowchart LR
    subgraph SENSORS["Cảm biến & Đầu vào / Inputs"]
        TOF["ToF VL53L0X\n(I2C1 0x29)"]
        MOIST["Cảm biến ẩm 1 & 2\n(ADC PA0 / PA1)"]
        BTN["Nút nhấn B1\n(GPIO PC13)"]
    end

    subgraph MCU["STM32 Nucleo-F411RE (Simulink / MBED)"]
        FSM["6-State FSM\nfcn_FSM_Controller"]
        PID["Discrete PID(z)\nBackward Euler Ts=0.5s"]
        MAP["Servo & Pump Mapper\nfcn_Servo_Map / Limiter"]
    end

    subgraph ACT["Cơ cấu chấp hành / Actuators"]
        SERVO["2-DOF Servo MG996R\nPan (PB4) & Tilt (PC7)"]
        PUMP["Bơm R385 12V\nMOSFET D4184 (PB6)"]
        BUZZ["Buzzer\n(PA10)"]
    end

    TOF -->|Scan_Dist| FSM
    MOIST -->|Moisture1, Moisture2| FSM
    BTN -->|Btn_Reset| FSM
    FSM -->|Pan/Tilt Angle| MAP
    FSM -->|Active_Moisture| PID
    PID -->|PID_Duty| MAP
    FSM -->|Pump_Enable| MAP
    FSM -->|Buzzer_Out| BUZZ
    MAP -->|PWM 50Hz| SERVO
    MAP -->|PWM 2kHz| PUMP
```

### 2. Máy trạng thái hữu hạn 6 trạng thái / 6-State FSM

```mermaid
stateDiagram-v2
    [*] --> CHECK : Power On
    CHECK --> MAP : Quét 10°–160° (ToF 20–60 cm)
    MAP --> MONITOR : Lưu tọa độ (θ, D) của 2 chậu
    MONITOR --> WATER : Phát hiện chậu khô (< Setpoint)
    WATER --> HOME : Đạt độ ẩm mục tiêu
    HOME --> MONITOR : Tắt bơm, về vị trí nghỉ & báo Buzzer
    MONITOR --> RESET : Nhấn nút B1 (PC13)
    WATER --> RESET : Nhấn nút B1 (PC13)
    RESET --> CHECK : Xóa bản đồ & quét lại
```

| Trạng thái / State | Chức năng / Function | Mô tả chi tiết / Description |
| :--- | :--- | :--- |
| `01 CHECK` | **Quét kiểm tra / Area Scan** | Servo quét $10^\circ \to 160^\circ$, cảm biến ToF VL53L0X đo khoảng cách $20\text{–}60\text{ cm}$. |
| `02 MAP` | **Lập bản đồ / Pot Mapping** | Phát hiện 2 chậu cây và lưu tọa độ góc $\theta$ cùng khoảng cách $D$. |
| `03 MONITOR` | **Giám sát ẩm / Moisture Monitor** | Đọc cảm biến độ ẩm đất `A0`/`A1` mỗi $1\text{ s}$, chọn chậu khô cần tưới. |
| `04 WATER` | **Tưới theo PID / PID Watering** | Servo xoay đúng tọa độ chậu, bơm R385 chạy PWM theo đầu ra PID rời rạc. |
| `05 HOME` | **Về vị trí nghỉ / Return Home** | Tắt bơm, đưa servo về vị trí mặc định và phát tín hiệu Buzzer hoàn tất. |
| `06 RESET` | **Lập bản đồ lại / Remap** | Kích hoạt khi nhấn nút `B1` (`PC13`) để quét lại vị trí chậu mới. |

### 3. Sơ đồ khối trên MATLAB/Simulink / Simulink Model

<details open>
<summary><strong>📸 Xem chi tiết các khối Simulink (Input • FSM • Output)</strong></summary>

<br/>

| Khối đầu vào (Input & Sensors) | Khối điều khiển trung tâm (6-State FSM) |
| :---: | :---: |
| <img src="assets/simulink-input.png" alt="Simulink Input Blocks" width="100%"/> | <img src="assets/simulink-fsm.png" alt="Simulink FSM Controller" width="100%"/> |
| *Đọc ToF VL53L0X (I2C 0x29), 2 cảm biến ẩm (ADC A0/A1) & nút nhấn PC13* | *Khối `fcn_FSM_Controller` quản lý 6 trạng thái hoạt động* |

<br/>

<div align="center">
  <img src="assets/simulink-output.png" alt="Simulink Output & PID Blocks" width="85%"/>
  <br/>
  <em>Khối PID rời rạc (`PID(z)`), giới hạn bơm (`fcn_Pump_Limiter`), ánh xạ góc Servo (`fcn_Servo_Map`) và xuất PWM/GPIO</em>
</div>

</details>

---

## 🧠 Quyết định kỹ thuật & Thách thức / Engineering Decisions & Challenges

### 1. Quyết định thiết kế & Đánh đổi / Engineering Decisions & Trade-offs

| Hạng mục / Aspect | Lựa chọn / Choice | Lý do & Đánh đổi / Rationale & Trade-off |
| :--- | :--- | :--- |
| **Thuật toán bơm** | **Discrete PID** thay vì ON/OFF | ON/OFF chỉ có 2 mức điều khiển, dễ gây dao động quanh ngưỡng đặt và tưới thừa/thiếu do quán tính thấm nước của đất. PID điều chỉnh lưu lượng mượt mà theo sai số. |
| **Rời rạc hóa PID** | **Backward Euler ($T_s = 0.5\text{ s}$)** | MCU xử lý theo chu kỳ lấy mẫu rời rạc; Backward Euler đơn giản, ổn định số học và dễ triển khai bằng tổng tích lũy + sai phân bậc 1 trên STM32. |
| **Cơ cấu phun** | **2-DOF Pan/Tilt + ToF** thay vì vòi cố định | Giảm số lượng bơm/van đường ống; có thể quét định vị lại vị trí chậu linh hoạt và tưới chọn lọc từng khu vực. |
| **Quản lý vận hành** | **6-State FSM** | Tách biệt rõ pha quét bản đồ, giám sát và tưới, tránh xung đột giữa chuyển động cơ khí (servo) và kích hoạt bơm. |

### 2. Thách thức thực tế & Giải pháp / Technical Challenges & Solutions

- **Nhiễu cảm ứng & dòng khởi động bơm 12V**: Động cơ DC bơm R385 tạo xung áp ngược khi đóng/ngắt PWM. **Giải pháp**: Dùng module MOSFET `D4184` kết hợp diode dập xung ngược `1N4007` và tụ `104nF` song song motor.
- **Sụt áp đường nguồn Servo & MCU**: Servo MG996R ăn dòng lớn khi quay tải dễ làm reset STM32 nếu dùng chung nguồn yếu. **Giải pháp**: Cấp nguồn Adapter `12V (3A/5A)` trực tiếp cho bơm, hạ áp qua Buck `XL4015 (12V → 5V)` kèm tụ lọc `1000µF` cho Servo/STM32 và **nối chung Mass (Common GND)** toàn hệ thống.

---

## 🔌 Phần cứng & Sơ đồ nguyên lý / Hardware & Pinout

### 1. Sơ đồ nguyên lý KiCad / KiCad Schematic

<div align="center">
  <img src="assets/kicad-schematic.png" alt="Smart Watering Tower KiCad Schematic" width="95%"/>
  <br/>
  <em>Sơ đồ kết nối tổng thể trên KiCad (`nucleo.kicad_sch`) — STM32 Nucleo-F411RE, nguồn 12V/5V, MOSFET bơm, 2 Servo, VL53L0X, cảm biến ẩm & Buzzer</em>
</div>

### 2. Bảng phân phối chân / Pinout & Interface Table

| Thiết bị / Device | Chân STM32 / Pin | Giao tiếp & Cấu hình / Interface & Config | Ghi chú / Notes |
| :--- | :--- | :--- | :--- |
| **Servo dưới (Pan)** | `PB4` (`TIM3_CH1` / `D5`) | PWM $50\text{ Hz}$ ($T = 20\text{ ms}$) | Xoay ngang $0^\circ \to 160^\circ$ ($0.9 \to 1.9\text{ ms}$) |
| **Servo trên (Tilt)** | `PC7` (`TIM3_CH2` / `D9`) | PWM $50\text{ Hz}$ ($T = 20\text{ ms}$) | Điều chỉnh góc phun dọc theo khoảng cách |
| **Bơm nước R385** | `PB6` (`TIM4_CH1` / `D10`) | PWM $2\text{ kHz}$ | Điều khiển qua module MOSFET `D4184` + diode `1N4007` |
| **Cảm biến ToF VL53L0X** | `PB8` (SCL) / `PB9` (SDA) | `I2C1` — $100\text{ kHz}$ (Addr `0x29`) | Đo khoảng cách định vị chậu ($20\text{–}60\text{ cm}$) |
| **Cảm biến ẩm Chậu 1 & 2** | `PA0` / `PA1` | ADC 12-bit | Đọc độ ẩm đất thời gian thực |
| **Buzzer cảnh báo** | `PA10` (`D2`) | GPIO Output | Báo trạng thái hệ thống / hoàn tất tưới |
| **Nút nhấn B1 (Reset)** | `PC13` | Digital Input | Kích hoạt trạng thái `RESET` để lập bản đồ lại |

### 3. Phân phối nguồn / Power Distribution

```text
Adapter 12V (3A / 5A)
  ├──► Bơm R385 (12V DC qua MOSFET D4184 + 1N4007 + 104nF)
  └──► Mạch hạ áp Buck XL4015 (12V → 5V, tụ lọc 1000µF)
         └──► Servo MG996R (Pan/Tilt) + STM32 Nucleo-F411RE + Buzzer
  (*) Mass chung / Common GND bắt buộc nối chung toàn hệ thống.
```

---

## 📁 Cấu trúc thư mục & Hướng dẫn chạy / Repository Structure & Getting Started

```text
Smart-Watering-Tower/
├── assets/
│   ├── cover-banner.svg                 # Ảnh bìa vector cho README
│   ├── kicad-schematic.png              # Sơ đồ nguyên lý mạch (KiCad)
│   ├── simulink-input.png               # Khối đầu vào cảm biến (Simulink)
│   ├── simulink-fsm.png                 # Khối FSM 6 trạng thái (Simulink)
│   └── simulink-output.png              # Khối PID & cơ cấu chấp hành (Simulink)
├── simulink/
│   └── Smartwatering.slx                # File mô hình MATLAB/Simulink hoàn chỉnh
├── docs/
│   └── Smart_Watering_Tower_Presentation.pptx  # Slide báo cáo chi tiết đề tài
├── media/
│   └── demo-watering-tower.mp4          # Video vận hành mô hình thực tế
├── .gitignore
├── LICENSE                              # MIT License
└── README.md                            # Tài liệu hướng dẫn song ngữ
```

1. **Mở mô hình Simulink / Open Simulink Model**:
   - Mở MATLAB/Simulink và nạp [`simulink/Smartwatering.slx`](simulink/Smartwatering.slx).
   - Cài đặt gói hỗ trợ **Embedded Coder / Simulink Coder** cho **STM32 Nucleo-F411RE** (MBED target) nếu build trực tiếp xuống phần cứng.
2. **Lắp ráp phần cứng / Hardware Wiring**:
   - Đấu nối theo [`assets/kicad-schematic.png`](assets/kicad-schematic.png) và bảng phân phối chân; đảm bảo **nối chung GND** giữa nguồn 12V và 5V.
3. **Xem tài liệu thuyết minh / View Presentation**:
   - Tham khảo chi tiết cơ sở lý thuyết trong [`docs/Smart_Watering_Tower_Presentation.pptx`](docs/Smart_Watering_Tower_Presentation.pptx).

---

## 📸 Hình ảnh & Video thực tế / Hardware Demo

- 🎬 **Video vận hành thực tế / Real-World Operation Demo**:
  - Xem trực tiếp trong repo / View in repo: [`media/demo-watering-tower.mp4`](media/demo-watering-tower.mp4)
  - Xem trên Google Drive / Watch on Google Drive: [Smart Watering Tower Demo Video](https://drive.google.com/file/d/18RpJSg_YvNXD-SZ53xEYzMK2TgSgPpNA/view?usp=drivesdk)

---

## 🚀 Hướng phát triển & Bản quyền / Roadmap & License

- **Fuzzy-PID Controller**: Nâng cấp từ PID rời rạc lên Fuzzy-PID để thích nghi tốt hơn với sự thay đổi độ ẩm phi tuyến của từng loại đất.
- **Telemetry & IoT Monitoring**: Bổ sung truyền dữ liệu độ ẩm và trạng thái FSM qua UART/ESP32 để giám sát từ xa.

Phát hành theo giấy phép [MIT License](LICENSE).

<div align="center">
  <sub>Developed by <a href="https://github.com/phanthetruong999-creator">phanthetruong999-creator</a> • Smart Watering Tower</sub>
</div>
