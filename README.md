<!-- ===================================================== -->
<!-- SEPIC DC-DC BUCK-BOOST CONVERTER (UC3843N + LM358)    -->
<!-- ===================================================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E293B,100:334155&height=170&section=header&text=SEPIC%20DC-DC%20Buck-Boost%20Converter&fontSize=34&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=UC3843N%20Current-Mode%20PWM%20%7C%20LM358%202-Level%20Current%20Limit%20(CV%2FCC)&descAlignY=64&descSize=15" width="100%" alt="SEPIC DC-DC Buck-Boost Converter"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Topology-SEPIC%20Buck--Boost-0EA5E9?style=for-the-badge" alt="Topology"/>
  <img src="https://img.shields.io/badge/PWM%20IC-UC3843N-22C55E?style=for-the-badge" alt="UC3843N"/>
  <img src="https://img.shields.io/badge/Vin-12V%20DC-F59E0B?style=for-the-badge" alt="Vin"/>
  <img src="https://img.shields.io/badge/Vout-4.65V%20~%2023.6V-EF4444?style=for-the-badge" alt="Vout"/>
  <img src="https://img.shields.io/badge/Freq-102.2%20kHz-8B5CF6?style=for-the-badge" alt="Frequency"/>
</p>

---

## 📌 Tổng quan dự án

Dự án thiết kế, tính toán, mô phỏng và thi công thực tế **bộ chuyển đổi nguồn xung DC-DC tăng/hạ áp không đảo cực tính (cấu trúc SEPIC)** sử dụng IC điều khiển PWM chế độ dòng điện **UC3843N** kết hợp Op-amp **LM358** để điều chỉnh điện áp vô cấp (**CV**) và giới hạn dòng điện bảo vệ 2 mức (**CC**).

### ✨ Điểm nổi bật
- **Không đảo cực tính & chung mass (GND):** Khắc phục nhược điểm đảo dấu điện áp của mạch Buck-Boost cơ bản nhờ cấu trúc SEPIC (`L1 = L2 = 100 µH`, tụ ghép năng lượng `C8 = 10 µF`).
- **Dải điện áp ngõ ra rộng:** Điều chỉnh liên tục từ **4.65 V – 23.6 V** (hạ áp Buck & tăng áp Boost) từ nguồn đầu vào **12 V DC**.
- **Giới hạn dòng bảo vệ 2 mức (CC):** Chọn ngưỡng **~1 A** hoặc **~2 A** qua công tắc `SW1`, tích hợp đèn LED `D7` báo trạng thái giới hạn dòng.
- **Độ chính xác cao:** Sai số điện áp không tải `< 0.7%` và sai số ngưỡng bảo vệ dòng `~1%` so với tính toán lý thuyết.

---

## 🔌 Sơ đồ nguyên lý (Schematic)

<p align="center">
  <img src="./SEPIC_Schematic_Dark.jpg" width="100%" alt="Sơ đồ nguyên lý mạch SEPIC DC-DC Buck-Boost UC3843N"/>
</p>

---

## 🖼️ Mạch in (PCB) & Sản phẩm thực tế

<table>
  <tr>
    <td width="50%" align="center">
      <b>Thiết kế mạch in PCB (Altium Designer)</b><br/><br/>
      <img src="./PCB.jpg" width="100%" alt="Thiết kế PCB mạch SEPIC UC3843N"/>
    </td>
    <td width="50%" align="center">
      <b>Mạch thi công &amp; đo kiểm thực tế</b><br/><br/>
      <img src="./ẢNH.jpg" width="100%" alt="Mạch SEPIC UC3843N thực tế"/>
    </td>
  </tr>
</table>

> *Sơ đồ nguyên lý được phân khối rõ ràng: Khối lọc nguồn vào (cầu chì 5 A), Khối công suất SEPIC (`L1`, `L2`, `Q1 IRF3710`, `C8`, `D1 MBR20100CT`), Khối điều khiển PWM `UC3843N` (kèm mạch bù dốc `Q2 2N3904`), và Khối hồi tiếp áp `RV1` + giới hạn dòng `LM358 (U2:A)`.*

---

## 📊 Thông số kỹ thuật thiết kế

| Thông số | Ký hiệu | Giá trị thiết kế | Ghi chú |
| :--- | :---: | :---: | :--- |
| **Cấu trúc công suất** | Topology | **SEPIC Buck-Boost** | 2 cuộn cảm rời `L1, L2 = 100 µH`, tụ ghép `C8 = 10 µF` |
| **Điện áp đầu vào** | `Vin` | **12 V DC** *(dải 9–24 V)* | Tụ lọc `C1 = 220 µF`, `C3 = 10 µF`; cầu chì bảo vệ `5 A` |
| **Dải điện áp ngõ ra** | `Vout` | **4.57 V – 25.25 V** *(lý thuyết)* | Điều chỉnh vô cấp qua biến trở `RV1 (10 kΩ)` |
| **Tần số đóng cắt** | `fs` / `T` | **≈ 102.2 kHz** / `9.78 µs` | Xác định bởi `R2 = 5.1 kΩ` và `C11 = 3.3 nF` |
| **Ngưỡng giới hạn dòng** | `Ilimit` | **1.00 A / 2.06 A** *(lý thuyết)* | Cảm biến qua Shunt `R4 = 0.1 Ω`, chuyển mức qua `SW1` |
| **IC điều khiển PWM** | `U1` | **UC3843N** *(DIP-8)* | Current-Mode PWM, bảo vệ dòng đỉnh qua `R3 = 0.15 Ω` |
| **IC giới hạn dòng (CC)** | `U2:A` | **LM358** *(DIP-8)* | Điều khiển vòng hồi tiếp dòng + LED `D7` báo mức `1 A` |
| **Linh kiện công suất** | `Q1`, `D1` | **IRF3710**, **MBR20100CT** | MOSFET kênh N (`100V, 57A`), Diode kép Schottky (`100V, 20A`) |

---

## 🧪 Kết quả đo đạc thực nghiệm

Thử nghiệm trên mạch PCB thực tế với nguồn cấp `Vin = 12.0 V DC` và tải công suất `R15 = 10 Ω (≥ 50 W)`, đo kiểm bằng **VOM** và **Oscilloscope**:

| Vị trí biến trở `RV1` | `Vset` không tải | `SW1` Đóng (Giới hạn 1 A – LED D7 SÁNG) | `SW1` Hở (Giới hạn 2 A – LED D7 TẮT) |
| :---: | :---: | :--- | :--- |
| **0%** | `25.3 V` | **CC:** `Iout = 0.99 A`, `Vout = 9.9 V` | **CC:** `Iout = 2.04 A`, `Vout = 20.4 V` |
| **5%** | `17.7 V` | **CC:** `Iout = 0.99 A`, `Vout = 9.9 V` | **CV:** `Iout = 1.77 A`, `Vout = 17.7 V` |
| **14%** | `12.0 V` | **CC:** `Iout = 0.99 A`, `Vout = 9.9 V` | **CV:** `Iout = 1.20 A`, `Vout = 12.0 V` |
| **30%** | `8.2 V` | **CV:** `Iout = 0.82 A`, `Vout = 8.2 V` | **CV:** `Iout = 0.82 A`, `Vout = 8.2 V` |
| **50%** | `6.3 V` | **CV:** `Iout = 0.63 A`, `Vout = 6.3 V` | **CV:** `Iout = 0.63 A`, `Vout = 6.3 V` |
| **100%** | `4.6 V` | **CV:** `Iout = 0.46 A`, `Vout = 4.6 V` | **CV:** `Iout = 0.46 A`, `Vout = 4.6 V` |

- **Đo thực tế trên đồng hồ LED 7 đoạn:** Chế độ hạ áp (Buck) đạt **`4.65 V`**; chế độ tăng áp (Boost) đạt **`23.6 V`** ổn định, không quá nhiệt bất thường.

---

## 🛠️ Lưu ý thiết kế PCB & Kiểm thử an toàn

1. **Tối ưu vòng dòng cao tần (High-di/dt Loop):** Đường mạch qua `C1 – L1 – Q1 – C8 – D1 – C6/C7` đi ngắn và bản đồng rộng (`≥ 2.5 mm`) để giảm điện cảm ký sinh và EMI.
2. **Tách mass (Star Ground):** Tách riêng mass tín hiệu (`SGND` của `UC3843N`, `LM358`, hồi tiếp `VFB`) và mass công suất (`PGND`), chỉ nối chung tại một điểm sao duy nhất.
3. **Tản nhiệt & Lọc nhiễu:** Gắn tản nhiệt nhôm cho `IRF3710` và `MBR20100CT`; đặt tụ gốm `100 nF` sát chân nguồn IC.
4. **Quy trình đo nguội trước khi đóng tải:** Kiểm tra thông mạch tránh ngắn nguồn, cấp `12 V` giới hạn dòng ở chế độ không tải để kiểm tra `VREF = 5.0 V` (chân 8) và xung PWM `~102 kHz` (chân 6) trước khi đóng tải `10 Ω`.

---

## 📁 Cấu trúc thư mục dự án

```text
├── SEPIC_Schematic_Dark.jpg    # Sơ đồ nguyên lý trực quan
├── PCB.jpg                     # Hình ảnh thiết kế mạch in PCB
├── ẢNH.jpg                     # Hình ảnh mạch thi công thực tế
├── MO_PHONG.pdsprj             # File mô phỏng mạch trên Proteus
└── sdnl.pdf                    # Bản vẽ sơ đồ nguyên lý (PDF)
```

---

## 👨‍💻 Tác giả

- **Ngô Bỉnh Hoàng** – Sinh viên ngành Điện tử – Tin học Công nghiệp, Trường Đại học Giao thông Vận tải – Phân hiệu tại TP. Hồ Chí Minh (UTC2)
- **GitHub:** [github.com/hoangngo2464-lgtm](https://github.com/hoangngo2464-lgtm)

