# Thiết kế IP giao tiếp I2C đọc cảm biến khoảng cách laser ST VL53L0X trên FPGA Arty A7-35T

> **Học phần:** Thực tập cơ sở 2 — Học viện Kỹ thuật Mật mã (Khoa Điện tử - Vi mạch)  
> **Sinh viên thực hiện:** Nguyễn Quang Huân (`DT070220`)  
> **Giảng viên hướng dẫn:** ThS. Nguyễn Thanh Ngọc  
> **Nền tảng phần cứng & công cụ:** Digilent Arty A7-35T (`xc7a35ticsg324-1L`) • Module ST VL53L0X (GY-530) • Xilinx Vivado 2022.2

---

## 1. Tổng quan dự án

Dự án xây dựng hoàn chỉnh một hệ thống đo khoảng cách quang học Time-of-Flight (ToF) bằng **Verilog-2001 thuần RTL** (không dùng vi xử lý mềm MicroBlaze), hoạt động đồng bộ trên miền xung nhịp duy nhất **$100\text{ MHz}$** với độ trễ thấp, định thời chính xác và dễ tái sử dụng.

### Các đặc điểm kỹ thuật chính
- **Lõi IP I2C Master (`i2c_master.v`):** Chuẩn cực thu hở Open-Drain (`IOBUF`, `1'b0`/`1'bz`), tốc độ $100\text{ kHz}$ chia 4 pha (`QUARTER_DIV = 250`), đồng bộ 2 tầng Flip-Flop chống siêu ổn định, hỗ trợ đầy đủ `START`, `REPEATED START`, `ACK/NACK`, `STOP` và **Clock Stretching**.
- **Bộ điều khiển cảm biến chuẩn ST API (`vl53l0x_ctrl.v`):** Triển khai đầy đủ lưu đồ thư viện `STSW-IMG005` bằng phần cứng FSM phân tầng (33 trạng thái chính + 9 trạng thái Sub-FSM):
  - Reset cứng bằng chân `XSHUT` ($1\text{ ms}$ thấp + $3\text{ ms}$ chờ boot), xác thực Model ID (`0xC0 == 0xEE`).
  - Bật chế độ I/O $2,8\text{ V}$ (`0x89 |= 0x01`), đọc và khôi phục `stop_variable` (`0x91`).
  - Truy xuất bộ nhớ NVM qua cơ chế **NVM Read Strobe** (`0x94 -> 0x83 -> 0x90..0x93`) để đọc thông số SPAD (`0x6B`) và khoảng cách kiểm chuẩn xuất xưởng $400\text{ mm}$ (`0x75`/`0x76`), tự động tính độ bù $\Delta_{\text{Q10.2}} = (6400 - D_{400}) \gg 2$ và nạp vào thanh ghi phần cứng `0x28:0x29` (**không cần gán offset tay trên FPGA**, `DEFAULT_OFFSET_MM = 0`).
  - Lọc mặt nạ 48-bit Reference SPAD (`0xB0..0xB5`), nạp đủ ROM **80 thanh ghi Default Tuning Settings**, thiết lập chế độ **High Accuracy ($200\text{ ms}$, $0,25\text{ MCPS}$, VCSEL 14/10 PCLK)** và hiệu chuẩn tham chiếu **VHV + Phase**.
  - Giám sát Watchdog Timeout ($400\text{ ms}$) và giải phóng bus an toàn (`CMD_STOP`) khi gặp `NACK`, tự động phục hồi cảm biến bằng xung `XSHUT`.
- **Khối lọc số thích nghi pipeline 4 tầng (`dist_filter.v`):** Độ trễ $40\text{ ns}$ (4 chu kỳ clock), tích hợp bù offset có dấu bão hòa, lọc trung vị 3 mẫu (**Median-3**) triệt gai nhiễu đơn mẫu, lọc trung bình mũ thích nghi dấu phẩy tĩnh **Q16.3 Adaptive EMA** ($\alpha = 1/4$, bám tức thời khi $|\Delta| \ge 15\text{ mm}$) và hiệu chuẩn động 8 mẫu tại mốc $100\text{ mm}$ qua nút `BTN1`.
- **Hiển thị 3 vùng đo trực quan & UART $115200\text{ bps}$:** Phân vùng theo 3 mốc chuẩn ($50\text{ mm}$ Đỏ, $100\text{ mm}$ Xanh lá cây, $150\text{ mm}$ Xanh dương; ngoài $200\text{ mm}$ báo `[OR]` tắt đèn) kết hợp xuất bản tin ASCII 21 byte qua cổng USB-UART.

---

## 2. Cấu trúc thư mục & danh mục mã nguồn

```text
VL53L0X_Arty-A7-35/
├── VL53L0X_Arty-A7-35.xpr                        # Tệp dự án Xilinx Vivado 2022.2
├── README.md
└── VL53L0X_Arty-A7-35.srcs/
    ├── sources_1/new/                            # 7 tệp mã nguồn thiết kế RTL
    │   ├── i2c_master.v                          # (285 dòng) Lõi IP I2C Master 100 kHz Open-Drain
    │   ├── vl53l0x_ctrl.v                        # (1052 dòng) Bộ điều khiển ST API + NVM + Sub-FSM 9 trạng thái
    │   ├── dist_filter.v                         # (251 dòng) Bộ lọc pipeline 4 tầng Median-3 + Adaptive EMA Q16.3
    │   ├── bin16_to_bcd.v                        # (71 dòng) Chuyển đổi 16-bit Binary -> 5 chữ số BCD (Double Dabble)
    │   ├── uart_reporter.v                       # (145 dòng) Đóng gói chuỗi ASCII 21 byte ([OK]/[OR]/[CL]/Err)
    │   ├── uart_tx.v                             # (101 dòng) Bộ phát nối tiếp UART 115200 bps, 8N1
    │   └── top_vl53l0x_arty_a7.v                 # (328 dòng) Module đỉnh tích hợp 6 khối RTL & giải mã 3 vùng LED
    ├── sim_1/new/                                # 4 Testbench tự kiểm tra + 1 mô hình cảm biến
    │   ├── tb_bin16_to_bcd.v                     # (73 dòng) Kiểm chứng 7 giá trị phủ dải 16-bit
    │   ├── tb_uart_tx.v                          # (101 dòng) Kiểm chứng khung truyền 8N1 115200 bps
    │   ├── tb_i2c_master.v                       # (196 dòng) Kiểm chứng START -> W -> Sr -> R -> NACK -> STOP
    │   ├── vl53l0x_i2c_slave_model.v             # (239 dòng) Mô hình hành vi VL53L0X (bank 0xFF, NVM, SPAD, VHV/Phase)
    │   └── tb_top_vl53l0x_system.v               # (226 dòng) Kiểm chứng tích hợp 6 kịch bản toàn hệ thống
    └── constrs_1/new/
        └── arty_a7_35t.xdc                       # (40 dòng) Ràng buộc 17 chân LVCMOS33, clock 100 MHz, PULLUP Pmod JA
```

---

## 3. Đấu nối phần cứng & giao diện vận hành

### Đấu nối VL53L0X (GY-530) với cổng Pmod JA trên Arty A7-35T

| Chân VL53L0X | Chân Pmod JA | Chân FPGA | Chuẩn & ghi chú |
| :---: | :---: | :---: | :--- |
| `VIN / VCC` | Chân 6 (`VCC`) | Nguồn $3,3\text{ V}$ | Cấp nguồn trực tiếp từ kit |
| `GND` | Chân 5 (`GND`) | Mass chung | Nối đất tham chiếu |
| `SCL` | Chân 1 (`JA1`) | `G13` | `LVCMOS33`, bật `PULLUP true` (Open-Drain) |
| `SDA` | Chân 2 (`JA2`) | `B11` | `LVCMOS33`, bật `PULLUP true` (Open-Drain) |
| `XSHUT` | Chân 3 (`JA3`) | `A11` | `LVCMOS33`, kéo thấp $1\text{ ms}$ reset cứng rồi giữ mức `1` |

### Quy ước hiển thị LED cho 3 vùng đo (`50 / 100 / 150 mm`)

| Trạng thái / Vùng đo | Ngưỡng khoảng cách | `led[3:0]` | LED RGB 0 (`R,G,B`) | Bản tin UART (`115200 8N1`) |
| :--- | :---: | :---: | :---: | :--- |
| **Vùng 1 (Mốc $50\text{ mm}$)** | $0 < d < 75\text{ mm}$ | `1111` | **Đỏ** `(1,0,0)` | `Dist: 00xx mm [OK]` |
| **Vùng 2 (Mốc $100\text{ mm}$)** | $75 \le d < 125\text{ mm}$ | `0011` | **Xanh lá cây** `(0,1,0)` | `Dist: 0xxx mm [OK]` |
| **Vùng 3 (Mốc $150\text{ mm}$)** | $125 \le d \le 200\text{ mm}$ | `0001` | **Xanh dương** `(0,0,1)` | `Dist: 0xxx mm [OK]` |
| **Ngoài 3 vùng đo** | $d > 200\text{ mm}$ / $d=0$ / lỗi pha | `0000` | **Tắt đèn** `(0,0,0)` | `Dist: ---- mm [OR]` |
| **Đang hiệu chuẩn `BTN1`** | Thu 8 mẫu tại mốc $100\text{ mm}$ | `0001` $\rightarrow$ `1111` | **Xanh lơ** `(0,1,1)` | `Dist: 0xxx mm [CL]` |
| **Lỗi I2C / Đang khởi tạo** | `i2c_err=1` hoặc chưa sẵn sàng | `1001` | **Đỏ** `(1,0,0)` | `Err : I2C NACK/TO!` |

### Nút nhấn & công tắc điều khiển trên kit
- **`CK_RST` (`C2`) / `BTN0` (`D9`):** Reset toàn bộ hệ thống và khởi tạo lại cảm biến qua `XSHUT`.
- **`BTN1` (`C9`):** Kích hoạt hiệu chuẩn offset động 8 mẫu tại mốc chuẩn $100\text{ mm}$ (chống rung $20\text{ ms}$).
- **`SW0` (`A8`):** `1` = Giữ nguyên giá trị đo cuối (*Hold*); `0` = Đo liên tục ($\approx 4,9\text{ Hz}$).
- **`SW1` (`C11`):** `1` = Tạm ngắt gửi UART; `0` = Bật truyền UART.

---

## 4. Kết quả kiểm chứng mô phỏng & Implementation (Vivado 2022.2)

### Kết quả kiểm chứng tự động (Self-Checking Testbenches — `31/31 PASS`)

| Testbench | Phạm vi kiểm thử | Kết quả | Thời gian kết thúc |
| :--- | :--- | :---: | :---: |
| `tb_bin16_to_bcd.v` | 7 giá trị phủ toàn dải 16-bit (`0` đến `65535`), trễ 17 chu kỳ ($170\text{ ns}$) | **7 PASSED, 0 FAILED** | — |
| `tb_uart_tx.v` | 4 byte (`'V'`, `'L'`, `0x55`, `0xAA`) chuẩn 8N1 $115200\text{ bps}$ | **4 PASSED, 0 FAILED** | $347,465\ \mu\text{s}$ |
| `tb_i2c_master.v` | Chuỗi `START -> 0x52 -> Sr -> 0x53 -> READ 0xEE + NACK -> STOP` | **3 PASSED, 0 FAILED** | $73,475\ \mu\text{s}$ |
| `tb_top_vl53l0x_system.v` | 6 kịch bản: ST API + NVM `0x0FB0`, $50\text{ mm}$ Đỏ, lọc gai $500\text{ mm}$, $100\text{ mm}$ Xanh lá, $150\text{ mm}$ Xanh dương, $300\text{ mm}$ `[OR]` tắt đèn, hiệu chuẩn `BTN1` | **17 PASSED, 0 FAILED** | $2.947,845\ \mu\text{s}$ (`$stop`) |

### Báo cáo tài nguyên, định thời và công suất sau Implementation (`xc7a35ticsg324-1L`)

| Hạng mục | Sử dụng | Khả dụng | Tỷ lệ / Ghi chú |
| :--- | :---: | :---: | :--- |
| **Slice LUTs** | `1.017` | `20.800` | `4,89%` |
| **Slice Registers (FFs)** | `681` | `41.600` | `1,64%` (`0` Latch) |
| **Slices** | `355` | `8.150` | `4,36%` |
| **Block RAM / DSP48E1** | `0 / 0` | `50 / 90` | `0,00%` (thuần logic) |
| **Bonded IOB / BUFGCTRL** | `17 / 1` | `210 / 32` | `8,10% / 3,13%` |
| **Timing (@ $100\text{ MHz}$)** | $\text{WNS}_{\text{intra}} = +2,774\text{ ns}$ | $\text{WHS} = +0,121\text{ ns}$ | $F_{\max} \approx 138,39\text{ MHz}$, $\text{WNS}_{\text{all}} = +2,439\text{ ns}$, `0` lỗi |
| **Công suất & DRC** | $0,072\text{ W}$ ($25,3^\circ\text{C}$) | `0` lỗi DRC | `1.570 / 1.570` net định tuyến hoàn tất |

---

## 5. Hướng dẫn chạy nhanh trên Vivado 2022.2

1. **Clone kho mã nguồn:**
   ```bash
   git clone https://github.com/nguyen-quang-huan/I2C_VL53L0X.git
   ```
2. **Mở dự án:** Khởi chạy **Xilinx Vivado 2022.2** → **Open Project** → chọn `VL53L0X_Arty-A7-35.xpr`.
3. **Chạy mô phỏng toàn hệ thống:**
   - Trong **Sources → Simulation Sources**, đảm bảo `tb_top_vl53l0x_system` là Top.
   - Chọn **Flow Navigator → Simulation → Run Behavioral Simulation**. Mô phỏng tự dừng tại `$stop` ($2,95\text{ ms}$) và in `Verification Summary: 17 PASSED, 0 FAILED` trên Tcl Console.
4. **Tổng hợp và nạp kit Arty A7-35T:**
   - Chọn **Generate Bitstream** → mở **Hardware Manager → Open Target → Auto Connect → Program Device** với tệp `top_vl53l0x_arty_a7.bit`.
   - Mở **Hercules / Tera Term / PuTTY** tại cổng COM của board với cấu hình **`115200 baud, 8N1, No Flow Control`** (nhớ bóc lớp phim bảo vệ màu vàng trên mắt cảm biến VL53L0X trước khi đo).
