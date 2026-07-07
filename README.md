# ĐIỀU KHIỂN VÀ GIÁM SÁT HỆ THỐNG CHIẾT RÓT VÀ ĐÓNG NẮP TỰ ĐỘNG NHIỀU CHAI
*(Automatic Multi-Bottle Filling and Capping System)*

Đồ án môn học Điều khiển lập trình | Trường Đại học Công nghệ Kỹ thuật TP. Hồ Chí Minh (HCMUTE)

---

# 📖 Giới thiệu (Introduction)

Dự án xây dựng mô hình **hệ thống chiết rót và đóng nắp chai tự động nhiều chai** ứng dụng công nghệ điều khiển PLC Siemens S7-1200 kết hợp giao diện giám sát WinCC.

Hệ thống thực hiện tự động các công đoạn:
- Cấp chai
- Chiết rót chất lỏng
- Cấp nắp
- Đóng nắp
- Xuất sản phẩm hoàn thiện

Toàn bộ quá trình vận hành được điều khiển đồng bộ giữa:
- PLC Siemens S7-1200
- Cảm biến quang
- Hệ thống khí nén
- Động cơ bước
- Băng tải và bàn xoay

Giao diện WinCC cho phép người vận hành theo dõi trạng thái hệ thống theo thời gian thực và điều khiển trực tiếp các cơ cấu chấp hành.

---

# ✨ Chức năng chính (Features)

## ⚙️ Chế độ Auto (Tự động)

Hệ thống vận hành hoàn toàn tự động:
- Tự động cấp chai vào vị trí làm việc
- Chiết rót đồng thời nhiều chai
- Tự động cấp nắp và xoáy nắp
- Xuất thành phẩm ra băng tải đầu ra
- Đồng bộ hoạt động giữa:
  - Băng tải
  - Bàn xoay
  - Xi lanh khí nén
  - Van điện từ
  - Động cơ đóng nắp

---

## 🛠 Chế độ Manual (Thủ công)

Cho phép người vận hành điều khiển riêng lẻ từng cơ cấu:
- Băng tải
- Van chiết rót
- Xi lanh khí nén
- Động cơ xoáy nắp
- Bàn xoay

Phù hợp cho:
- Kiểm tra thiết bị
- Bảo trì hệ thống
- Hiệu chỉnh cơ khí
- Debug chương trình PLC

---

## 📊 Giám sát WinCC SCADA

Hệ thống hỗ trợ giao diện giám sát trực quan:
- Hiển thị trạng thái hoạt động thiết bị
- Theo dõi số lượng sản phẩm
- Hiển thị trạng thái cảm biến
- Điều khiển Start / Stop / Reset
- Theo dõi trạng thái lỗi hệ thống
- Có mô phỏng giúp người vận hành hiểu quy trình hoạt động của hệ thống chiết rót

---

## 🚨 Hệ thống an toàn

- Nút Emergency Stop (E-Stop)
- Cách ly điều khiển và công suất bằng relay trung gian
- Dừng toàn bộ hệ thống khi có sự cố
- Bảo vệ thiết bị và người vận hành

---

# 🛠 Công nghệ và thiết bị sử dụng

## 💻 Phần mềm

- **TIA Portal V16**
- **WinCC Professional**

---

## 🔌 Thiết bị điều khiển

- **PLC Siemens S7-1200 CPU 1214C DC/DC/DC**
- **Module mở rộng SM1223 16DI/16DO**
- **Driver động cơ bước TB6600**

---

## ⚡ Thiết bị điện & điều khiển

- Nguồn tổ ong 24VDC
- Relay trung gian
- Nút nhấn Start / Stop / Reset
- Emergency Stop
- Đèn báo trạng thái

---

## 📡 Cảm biến

- Cảm biến quang E3F-DS10P1
- Cảm biến quang E3F-DS30P1

---

## ⚙️ Cơ cấu chấp hành

- Động cơ giảm tốc DC 24V
- Động cơ bước Nema 23
- Xi lanh khí nén
- Van điện từ 5/2
- Băng tải
- Bàn xoay chia độ

---

# 📂 Cấu trúc dự án (Project Structure)

```bash
├── PLC_Program/
│   ├── Dự án TIA Portal V16
│   └── WinCC SCADA
│
├── Mechanical/
│   ├── Hệ thống băng tải
│   ├── Bàn xoay
│   └── Cơ cấu khí nén
│
├── Electrical/
│   ├── Sơ đồ đấu dây
│   ├── IO Mapping
│   └── Mạch nguồn
│
└── Report/
    └── Final_Report.pdf
```

---

# 📷 Quy trình hoạt động

```text
Cấp chai
   ↓
Phát hiện chai bằng cảm biến
   ↓
Chiết rót tự động
   ↓
Đưa chai đến bàn xoay
   ↓
Cấp nắp
   ↓
Xoáy nắp
   ↓
Xuất thành phẩm
```

---

# 📊 Kết quả đạt được

- ✅ Hệ thống hoạt động ổn định
- ✅ Chiết rót đồng thời nhiều chai
- ✅ Đóng nắp chính xác
- ✅ Đồng bộ tốt giữa PLC và cơ khí
- ✅ Giao diện WinCC trực quan
- ✅ Dễ dàng mở rộng thêm chức năng

---

# 🏭 Ứng dụng thực tế

Mô hình có thể ứng dụng trong:
- 🥤 Nhà máy nước giải khát
- 🏭 Dây chuyền đóng chai tự động
- 🍱 Nhà máy thực phẩm
- 📦 Hệ thống đóng gói sản phẩm
- 🎓 Mô hình đào tạo PLC & SCADA

---

# 🔮 Hướng phát triển

- 🤖 Tích hợp xử lý ảnh AI / Camera Vision
- 📦 Đếm sản phẩm bằng Barcode/QR Code
- 🗄 Kết nối cơ sở dữ liệu SQL
- 🌐 Giám sát từ xa qua WebServer
- ☁️ Tích hợp IoT và MQTT
- ⚙️ Tối ưu thuật toán PID và điều khiển tốc độ

---

# 👥 Nhóm thực hiện (Contributors)

| Họ và tên | MSSV |
|---|---|
| **Bùi Viết Tiến Dũng** | 23151228 |
| **Trần Nguyễn Thanh Lộc** | 23151277 |

---

# 👨‍🏫 Giảng viên hướng dẫn

**PGS. TS. Lê Chí Kiên**

---

# 📌 Ghi chú (Note)

- Hệ thống hoạt động ở quy mô mô hình thực nghiệm.
- Một số cơ cấu được gia công thủ công nên vẫn tồn tại sai số nhỏ cơ khí.
- Đề tài tập trung nghiên cứu:
  - Điều khiển PLC
  - Đồng bộ hệ thống tự động
  - Giám sát SCADA WinCC
---
## Link 
[🎥 Video Demo Sản Phẩm]([https://youtube.com/shorts/ThaLz9AZ7bE?feature=share](https://youtu.be/NhJ-a6_U5Ak)) <br>
[📄File Code]([https://ejournal.ptti.web.id/index.php/jfsc/article/view/368](https://drive.google.com/drive/folders/1GN0AI1iumnqyT6bsJiWo8ALvXel9vfkX?usp=sharing))
