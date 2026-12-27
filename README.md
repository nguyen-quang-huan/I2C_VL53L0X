# Thiết kế bộ giao tiếp I2C đọc cảm biến khoảng cách laser ST VL53L0X trên FPGA Arty A7-35T

[![FPGA](https://img.shields.io/badge/FPGA-Artix--7%20Arty%20A7--35T-blue)](https://digilent.com/reference/programmable-logic/arty-a7/start)
[![HDL](https://img.shields.io/badge/HDL-Verilog--2001%20Pure%20RTL-informational)](#3-cấu-trúc-thư-mục--danh-mục-mã-nguồn)
[![Tool](https://img.shields.io/badge/Tool-Xilinx%20Vivado%202022.2-purple)](#6-hướng-dẫn-chạy-nhanh--khắc-phục-sự-cố)
[![Simulation](https://img.shields.io/badge/Testbenches-31%2F31%20PASS-brightgreen)](#5-kết-quả-kiểm-chứng-mô-phỏng--implementation-vivado-20222)
[![Demo](https://img.shields.io/badge/YouTube-Video%20Kiểm%20Chứng%20Thực%20Tế-red?logo=youtube)](https://youtu.be/3vw-dOlukaA?si=8fkNcJsElKBuCHO5)

> **Học phần:** Thực tập cơ sở 2 — Học viện Kỹ thuật Mật mã (Khoa Điện tử - Vi mạch)  
> **Sinh viên thực hiện:** Nguyễn Quang Huân (`DT070220`)  
> **Giảng viên hướng dẫn:** ThS. Nguyễn Thanh Ngọc  
> **Nền tảng phần cứng & công cụ:** Digilent Arty A7-35T (`xc7a35ticsg324-1L`) • Module ST VL53L0X (GY-530) • Xilinx Vivado 2022.2

---

## 1. Video kiểm chứng thực tế trên phần cứng

[![Video kiểm chứng thực tế VL53L0X trên FPGA Arty A7-35T](https://img.youtube.com/vi/3vw-dOlukaA/hqdefault.jpg)](https://youtu.be/3vw-dOlukaA?si=8fkNcJsElKBuCHO5)

- **Link xem trực tiếp:** [https://youtu.be/3vw-dOlukaA](https://youtu.be/3vw-dOlukaA?si=8fkNcJsElKBuCHO5)
- **Nội dung kiểm chứng trong video:**
  - Khởi động hệ thống tự động trên kit Arty A7-35T (không dùng vi xử lý mềm): reset cứng `XSHUT`, đọc NVM bù sai số xuất xưởng và cấu hình chế độ **High Accuracy (200 ms)**.
  - Kiểm chứng phản hồi trực quan theo **3 vùng đo mục tiêu** (`50 mm` LED Đỏ `1111`, `100 mm` LED Xanh lá `0011`, `150 mm` LED Xanh dương `0001`) và trạng thái **ngoài vùng đo** (`> 200 mm` tắt đèn `0000`, báo `[OR]`).
  - Đối chiếu đồng thời dữ liệu khoảng cách cập nhật liên tục qua cổng USB-UART (`115200 bps`, định dạng ASCII `Dist: 0xxx mm [OK]`).

---

## 2. Tổng quan & kiến trúc hệ thống RTL

Dự án xây dựng hoàn chỉnh hệ thống đo khoảng cách quang học Time-of-Flight (ToF) bằng **Verilog-2001 thuần RTL** (không sử dụng vi xử lý mềm MicroBlaze), hoạt động đồng bộ trên một miền xung nhịp duy nhất **100 MHz** với độ trễ thấp, định thời chặt chẽ và chiếm dụng tài nguyên nhỏ gọn.

### Sơ đồ khối kiến trúc

```mermaid
flowchart LR
    VL53["Cảm biến ST VL53L0X\n(GY-530, I2C 0x29)"]
    I2C["i2c_master.v\nI2C 100 kHz Open-Drain\nClock Stretching"]
    CTRL["vl53l0x_ctrl.v\nST API FSM (33 + 9 trạng thái)\nNVM Offset + 80-Reg Tuning"]
    FILT["dist_filter.v\nPipeline 4 tầng (40 ns)\nMedian-3 + Adaptive EMA Q16.3"]
    BCD["bin16_to_bcd.v\nDouble Dabble\n16-bit -> 5 BCD"]
    REP["uart_reporter.v\nĐóng gói chuỗi\nASCII 21 byte"]
    TX["uart_tx.v\nUART 115200 bps\n8N1"]
    LED["Bộ giải mã 3 vùng\n(top_vl53l0x_arty_a7.v)\nLED RGB 0 + led[3:0]"]
    PC["PC Terminal\n(USB-UART)"]

    VL53 <-->|"SCL / SDA"| I2C
    CTRL -->|"XSHUT"| VL53
    I2C <-->|"cmd / rx_data"| CTRL
    CTRL -->|"raw_dist_mm"| FILT
    FILT -->|"distance_mm\n(<= 200 mm)"| BCD
    FILT -->|"distance_mm / oor"| LED
    BCD -->|"bcd_dist"| REP
    REP -->|"tx_data"| TX
    TX -->|"uart_txd_in"| PC
```

### Các đặc điểm kỹ thuật chính
- **Khối giao tiếp I2C Master (`i2c_master.v`):** Chuẩn cực thu hở Open-Drain (`1'b0`/`1'bz`), tốc độ **100 kHz** chia 4 pha (`QUARTER_DIV = 250`), đồng bộ 2 tầng Flip-Flop chống siêu ổn định, hỗ trợ đầy đủ `START`, `REPEATED START`, `ACK/NACK`, `STOP` và **Clock Stretching**.
- **Bộ điều khiển cảm biến chuẩn ST API (`vl53l0x_ctrl.v`):** Triển khai đầy đủ quy trình thư viện `STSW-IMG005` bằng máy trạng thái phân tầng (33 trạng thái chính + 9 trạng thái Sub-FSM):
  - Reset cứng qua chân `XSHUT` (kéo thấp 1 ms + chờ khởi động 3 ms), xác thực Model ID (`0xC0 == 0xEE`).
  - Bật chế độ I/O 2,8 V (`0x89 |= 0x01`), đọc và khôi phục `stop_variable` (`0x91`).
  - Truy xuất bộ nhớ NVM qua cơ chế **NVM Read Strobe** (`0x94 -> 0x83 -> 0x90..0x93`) để đọc cấu hình SPAD (`0x6B`) và khoảng cách kiểm chuẩn xuất xưởng 400 mm (`0x75`/`0x76`), tự động tính độ bù:

    $$\Delta_{\text{Q10.2}} = \frac{6400 - D_{400}}{4} = (6400 - D_{400}) \gg 2$$

    và nạp trực tiếp vào thanh ghi phần cứng `0x28:0x29` (**không cần gán offset thủ công trên FPGA**, `DEFAULT_OFFSET_MM = 0`).
  - Lọc mặt nạ 48-bit Reference SPAD (`0xB0..0xB5`), nạp đủ bảng ROM **80 thanh ghi Default Tuning Settings**, cấu hình chế độ **High Accuracy** (Timing Budget **200 ms**, `0,25 MCPS`, chu kỳ VCSEL `14/10 PCLK`) và chạy hiệu chuẩn tham chiếu **VHV + Phase**.
  - Tích hợp **Watchdog Timeout (400 ms)** và quy trình giải phóng bus an toàn (`CMD_STOP`) khi gặp `NACK`, tự động khôi phục cảm biến bằng xung `XSHUT`.
- **Khối lọc số thích nghi pipeline 4 tầng (`dist_filter.v`):** Độ trễ **40 ns** (4 chu kỳ clock), tích hợp cộng offset có dấu bão hòa, lọc trung vị 3 mẫu (**Median-3**) triệt gai nhiễu đơn mẫu, lọc trung bình mũ thích nghi dấu phẩy tĩnh **Q16.3 Adaptive EMA** (α = 1/4, bám tức thời khi |Δ| ≥ 15 mm) và hiệu chuẩn động 8 mẫu tại mốc 100 mm bằng nút `BTN1`.
- **Hiển thị 3 vùng đo trực quan & UART 115200 bps:** Phân vùng cố định quanh 3 mốc chuẩn (**50 mm** Đỏ, **100 mm** Xanh lá cây, **150 mm** Xanh dương; ngoài **200 mm** báo `[OR]` tắt đèn) kết hợp xuất bản tin ASCII 21 byte qua cổng USB-UART.

---

## 3. Cấu trúc thư mục & danh mục mã nguồn

```text
VL53L0X_Arty-A7-35/
├── VL53L0X_Arty-A7-35.xpr                        # Tệp dự án Xilinx Vivado 2022.2
├── README.md
└── VL53L0X_Arty-A7-35.srcs/
    ├── sources_1/new/                            # 7 tệp mã nguồn thiết kế RTL (2.233 dòng)
    │   ├── i2c_master.v                          # (285 dòng)  Khối giao tiếp I2C Master 100 kHz Open-Drain
    │   ├── vl53l0x_ctrl.v                        # (1052 dòng) Bộ điều khiển ST API + NVM + Sub-FSM 9 trạng thái
    │   ├── dist_filter.v                         # (251 dòng)  Bộ lọc pipeline 4 tầng Median-3 + Adaptive EMA Q16.3
    │   ├── bin16_to_bcd.v                        # (71 dòng)   Chuyển đổi 16-bit Binary -> 5 chữ số BCD (Double Dabble)
    │   ├── uart_reporter.v                       # (145 dòng)  Đóng gói chuỗi ASCII 21 byte ([OK]/[OR]/[CL]/Err)
    │   ├── uart_tx.v                             # (101 dòng)  Bộ phát nối tiếp UART 115200 bps, 8N1
    │   └── top_vl53l0x_arty_a7.v                 # (328 dòng)  Module đỉnh tích hợp 6 khối RTL & giải mã 3 vùng LED
    ├── sim_1/new/                                # 4 Testbench tự kiểm tra + 1 mô hình cảm biến (835 dòng)
    │   ├── tb_bin16_to_bcd.v                     # (73 dòng)   Kiểm chứng 7 giá trị phủ dải 16-bit
    │   ├── tb_uart_tx.v                          # (101 dòng)  Kiểm chứng khung truyền 8N1 115200 bps
    │   ├── tb_i2c_master.v                       # (196 dòng)  Kiểm chứng START -> W -> Sr -> R -> NACK -> STOP
    │   ├── vl53l0x_i2c_slave_model.v             # (239 dòng)  Mô hình hành vi VL53L0X (bank 0xFF, NVM, SPAD, VHV/Phase)
    │   └── tb_top_vl53l0x_system.v               # (226 dòng)  Kiểm chứng tích hợp 6 kịch bản toàn hệ thống
    └── constrs_1/new/
        └── arty_a7_35t.xdc                       # (40 dòng)   Ràng buộc 17 chân LVCMOS33, clock 100 MHz, PULLUP Pmod JA
```

---

## 4. Đấu nối phần cứng & giao diện vận hành

### Đấu nối VL53L0X (GY-530) với cổng Pmod JA trên Arty A7-35T

> **Lưu ý quan trọng:** Bảng đấu nối dưới đây khớp chính xác với tệp ràng buộc phần cứng [`arty_a7_35t.xdc`](VL53L0X_Arty-A7-35.srcs/constrs_1/new/arty_a7_35t.xdc) dùng để sinh bitstream.

| Chân VL53L0X | Chân Pmod JA | Chân FPGA | Tín hiệu RTL | Chuẩn & ghi chú |
| :---: | :---: | :---: | :---: | :--- |
| `XSHUT` | Chân 1 (`JA1`) | `G13` | `ja_xshut` | `LVCMOS33`, kéo thấp 1 ms reset cứng rồi giữ mức `1` |
| `SDA` | Chân 3 (`JA3`) | `A11` | `ja_sda` | `LVCMOS33`, bật `PULLUP true` (Open-Drain) |
| `SCL` | Chân 4 (`JA4`) | `D12` | `ja_scl` | `LVCMOS33`, bật `PULLUP true` (Open-Drain) |
| `GND` | Chân 5 (`GND`) | Mass chung | — | Nối đất tham chiếu |
| `VIN / VCC` | Chân 6 (`VCC`) | Nguồn 3,3 V | — | Cấp nguồn 3,3 V trực tiếp từ cổng Pmod JA |

### Phân bổ các chân hệ thống trên board Arty A7-35T
- **Xung nhịp & UART:** `clk` (`E3`, 100 MHz), `uart_txd_in` (`D10`, FPGA TX → FTDI USB-UART).
- **4 LED đơn xanh lá (`led[3:0]`):** `H5`, `J5`, `T9`, `T10` (thước đo khoảng cách / tiến độ hiệu chuẩn).
- **LED RGB 0 (`led0_r`, `led0_g`, `led0_b`):** `G6`, `F6`, `E1` (chỉ thị màu vùng đo).
- **Nút nhấn & công tắc điều khiển:**
  - `CK_RST` (`C2`) / `BTN0` (`D9`): Reset toàn bộ hệ thống và khởi tạo lại cảm biến qua `XSHUT`.
  - `BTN1` (`C9`): Kích hoạt hiệu chuẩn offset động 8 mẫu tại mốc chuẩn **100 mm** (có chống rung 20 ms).
  - `SW0` (`A8`): `1` = Giữ nguyên giá trị đo cuối (*Hold*); `0` = Đo liên tục (≈ 4,9 Hz).
  - `SW1` (`C11`): `1` = Tạm ngắt gửi UART; `0` = Bật truyền UART.

### Quy ước hiển thị LED cho 3 vùng đo (`50 / 100 / 150 mm`)

| Trạng thái / Vùng đo | Ngưỡng khoảng cách | `led[3:0]` | LED RGB 0 (`R,G,B`) | Bản tin UART (`115200 8N1`) |
| :--- | :---: | :---: | :---: | :--- |
| **Vùng 1 (Mốc 50 mm)** | `0 < d < 75 mm` | `1111` | **Đỏ** `(1,0,0)` | `Dist: 00xx mm [OK]` |
| **Vùng 2 (Mốc 100 mm)** | `75 ≤ d < 125 mm` | `0011` | **Xanh lá cây** `(0,1,0)` | `Dist: 0xxx mm [OK]` |
| **Vùng 3 (Mốc 150 mm)** | `125 ≤ d ≤ 200 mm` | `0001` | **Xanh dương** `(0,0,1)` | `Dist: 0xxx mm [OK]` |
| **Ngoài 3 vùng đo** | `d > 200 mm` / `d = 0` / lỗi pha | `0000` | **Tắt đèn** `(0,0,0)` | `Dist: ---- mm [OR]` |
| **Đang hiệu chuẩn `BTN1`** | Thu 8 mẫu tại mốc 100 mm | `0001` → `1111` | **Xanh lơ** `(0,1,1)` | `Dist: 0xxx mm [CL]` |
| **Lỗi I2C / Đang khởi tạo** | `i2c_err = 1` hoặc chưa sẵn sàng | `1001` | **Đỏ** `(1,0,0)` | `Err : I2C NACK/TO!` |

---

## 5. Kết quả kiểm chứng mô phỏng & Implementation (Vivado 2022.2)

### Kết quả kiểm chứng tự động (Self-Checking Testbenches — `31/31 PASS`)

| Testbench | Phạm vi kiểm thử | Kết quả | Thời gian kết thúc |
| :--- | :--- | :---: | :---: |
| `tb_bin16_to_bcd.v` | 7 giá trị phủ toàn dải 16-bit (`0` đến `65535`), trễ 17 chu kỳ (170 ns/mẫu) | **7 PASSED, 0 FAILED** | ~1,3 µs |
| `tb_uart_tx.v` | 4 byte (`'V'`, `'L'`, `0x55`, `0xAA`) chuẩn 8N1 115200 bps | **4 PASSED, 0 FAILED** | 347,465 µs |
| `tb_i2c_master.v` | Chuỗi `START -> 0x52 -> Sr -> 0x53 -> READ 0xEE + NACK -> STOP` | **3 PASSED, 0 FAILED** | 73,475 µs |
| `tb_top_vl53l0x_system.v` | 6 kịch bản: ST API + NVM `0x0FB0`, 50 mm Đỏ, lọc gai 500 mm, 100 mm Xanh lá, 150 mm Xanh dương, 300 mm `[OR]` tắt đèn, hiệu chuẩn `BTN1` | **17 PASSED, 0 FAILED** | 2.947,845 µs (`$stop`) |

### Báo cáo tài nguyên, định thời và công suất sau Implementation (`xc7a35ticsg324-1L`)

| Hạng mục | Sử dụng | Khả dụng | Tỷ lệ / Ghi chú |
| :--- | :---: | :---: | :--- |
| **Slice LUTs** | `1.086` | `20.800` | `5,22%` |
| **Slice Registers (FFs)** | `710` | `41.600` | `1,71%` (`0` Latch) |
| **Slices** | `379` | `8.150` | `4,65%` |
| **Block RAM / DSP48E1** | `0 / 0` | `50 / 90` | `0,00%` (thuần logic) |
| **Bonded IOB / BUFGCTRL** | `17 / 1` | `210 / 32` | `8,10% / 3,13%` |
| **Timing (@ 100 MHz)** | `WNS = +2,327 ns` | `WHS = +0,106 ns` | `Fmax ≈ 130,33 MHz`, `WPWS = +4,500 ns`, `0` lỗi định thời |
| **Định tuyến, Công suất & DRC** | `0,072 W` (`25,3 °C`) | `0` vi phạm DRC | `1.690 / 1.690` net định tuyến hoàn tất (`0` lỗi routing) |

---

## 6. Hướng dẫn chạy nhanh & khắc phục sự cố

### Quy trình chạy trên Xilinx Vivado 2022.2
1. **Clone kho mã nguồn:**
   ```bash
   git clone https://github.com/nguyen-quang-huan/I2C_VL53L0X.git
   ```
2. **Mở dự án:** Khởi chạy **Xilinx Vivado 2022.2** → **Open Project** → chọn `VL53L0X_Arty-A7-35.xpr`.
3. **Chạy mô phỏng toàn hệ thống:**
   - Trong **Sources → Simulation Sources**, đảm bảo `tb_top_vl53l0x_system` được đặt làm Top.
   - Chọn **Flow Navigator → Simulation → Run Behavioral Simulation**. Mô phỏng tự dừng tại `$stop` (`2,95 ms`) và in `Verification Summary: 17 PASSED, 0 FAILED` trên Tcl Console.
4. **Tổng hợp và nạp kit Arty A7-35T:**
   - Chọn **Generate Bitstream** → mở **Hardware Manager → Open Target → Auto Connect → Program Device** với tệp `top_vl53l0x_arty_a7.bit`.
   - Mở **Hercules / Tera Term / PuTTY** tại cổng COM của board với cấu hình **`115200 baud, 8N1, No Flow Control`**.

### Khắc phục sự cố thường gặp

| Hiện tượng | Nguyên nhân phổ biến | Cách xử lý |
| :--- | :--- | :--- |
| LED đỏ + `led[3:0] = 1001`, UART báo `Err : I2C NACK/TO!` | Cắm nhầm chân `SCL`/`SDA`/`XSHUT` hoặc lỏng dây Pmod JA | Kiểm tra lại bảng chân ở Mục 4 (`JA1=XSHUT`, `JA3=SDA`, `JA4=SCL`, `Pin5=GND`, `Pin6=3,3V`) rồi nhấn `BTN0` để reset |
| Kết quả đo lệch dương `+30..50 mm` ở mọi khoảng cách | Chưa bóc lớp phim bảo vệ màu vàng trên mắt cảm biến VL53L0X | Bóc sạch lớp màng bảo vệ quang học trên mặt cảm biến trước khi đo |
| Đặt vật ngoài `200 mm` nhưng LED tắt và UART báo `[OR]` | Hoạt động bình thường theo thiết kế 3 vùng (`≤ 200 mm`) | Đưa vật vào vùng `50 / 100 / 150 mm` hoặc tăng tham số `MAX_RANGE_MM` trong `top_vl53l0x_arty_a7.v` nếu cần đo xa |
| Không thấy dữ liệu trên Terminal PC | `SW1` đang gạt lên `1` (Mute UART) hoặc sai baudrate/COM | Gạt `SW1 = 0`, kiểm tra đúng cổng COM của FTDI và đặt `115200 8N1` |
| Sai số lệch cố định sau khi bấm nhầm `BTN1` | `BTN1` kích hoạt hiệu chuẩn động tại mốc chuẩn `100 mm` | Đặt mặt phẳng trắng đúng mốc `100 mm` rồi bấm `BTN1` (chờ LED xanh lơ `0001 -> 1111` hoàn tất), hoặc nhấn `BTN0` để khôi phục `offset = 0` |

---

## 7. Tài liệu tham khảo

- STMicroelectronics, *VL53L0X World's Smallest Time-of-Flight Ranging and Gesture Detection Sensor — Datasheet (DS11555)*.
- STMicroelectronics, *VL53L0X API User Manual (UM2039)* & *STSW-IMG005 Reference Software*.
- NXP Semiconductors, *I2C-bus Specification and User Manual (UM10204)*.
- Digilent Inc., *Arty A7 Reference Manual (Artix-7 FPGA Development Board)*.
