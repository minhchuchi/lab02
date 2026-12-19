# FIT4112 – Lab 3: Báo cáo phân cụm khách hàng

**Họ tên / MSSV:** *(Nguyễn Quang Minh & 1871020400)* 
**Lớp:** *(CNTT 18-04)* 
**Lộ trình:** Applied  
**Nguồn dữ liệu:** `data/raw/retail_transactions_demo.csv` (dữ liệu giả lập)  
**Repo bài làm (nếu có):** *(Sinh viên điền link repo nếu nộp qua GitHub)*

## 1. Đặc trưng khách hàng
- **Số dòng giao dịch trước/sau làm sạch:** 933 / 928 dòng (464 hóa đơn hợp lệ). Đã loại bỏ hóa đơn hủy (`InvoiceNo` bắt đầu bằng `C`), dòng có `Quantity <= 0` hoặc `UnitPrice <= 0`, thiếu `CustomerID`, ngoài `United Kingdom` hoặc ngày mua không hợp lệ.
- **Số khách hàng:** 96 khách hàng duy nhất.
- **Giải thích:**
  - **Recency:** Số ngày kể từ lần mua gần nhất đến ngày tham chiếu (`2026-07-01`). Giá trị càng nhỏ nghĩa là khách hàng mua càng gần đây.
  - **Frequency:** Số hóa đơn duy nhất (`nunique(InvoiceNo)`) của mỗi khách hàng, phản ánh số lần quay lại mua sắm (không dùng số dòng để tránh hóa đơn nhiều món bị đếm lặp).
  - **Monetary:** Tổng chi tiêu hợp lệ (`sum(Quantity * UnitPrice)`) của khách hàng trong dữ liệu.
- **Ngày tham chiếu để tính Recency:** `2026-07-01`.

## 2. Cấu hình K-Means và lựa chọn k
- **Biến đổi đặc trưng:** So sánh `log1p + StandardScaler` và `StandardScaler` trực tiếp (`scaler-only`) với `KMeans(n_clusters=k, random_state=42, n_init=10)`.
- **Vì sao phải chuẩn hóa:** K-Means sử dụng khoảng cách Euclidean. Trong dữ liệu RFM gốc, `Monetary` dao động rất lớn (31.50 – 3,418.56, độ lệch chuẩn 1,291.40) so với `Frequency` (2 – 9, độ lệch chuẩn 2.65) và `Recency` (3 – 157, độ lệch chuẩn 59.72). Nếu không chuẩn hóa, `Monetary` sẽ áp đảo hoàn toàn khoảng cách giữa các điểm.
- **Các k đã thử:** `k = 2, 3, 4, 5` trên cả hai cấu hình đặc trưng.
- **Cấu hình & k chọn:** `log1p + StandardScaler`, `k = 4`.

| Cấu hình đặc trưng | k | Silhouette | Cụm nhỏ nhất (khách) | Ghi chú |
|---|---:|---:|---:|---|
| `log1p+scaler` | 2 | 0.590 | 48 | Gộp chung nhiều nhóm hành vi |
| `log1p+scaler` | 3 | 0.694 | 24 | Vẫn còn 1 cụm lớn (48 khách) chưa tách bạch |
| **`log1p+scaler`** | **4** | **0.823** | **24** | **Chọn: 4 cụm cân bằng (24/cụm), tách rõ theo RFM** |
| `log1p+scaler` | 5 | 0.759 | 12 | Silhouette giảm, tách nhỏ không cần thiết |
| `scaler-only` | 2 | 0.640 | 24 | Mất cân bằng kích thước (72 vs 24) |
| `scaler-only` | 3 | 0.720 | 24 | Còn 1 cụm lớn (48 khách) |
| `scaler-only` | 4 | 0.883 | 24 | Silhouette cao trên demo nhưng nhạy ngoại lệ Monetary |
| `scaler-only` | 5 | 0.862 | 8 | Tách cụm nhỏ (8 khách), giảm tính ổn định |

**Vì sao chọn k/cấu hình này:** Tại `k = 4`, cả hai cấu hình đều chia đều 96 khách hàng thành 4 nhóm rõ rệt (24 khách/nhóm). Dù `scaler-only` đạt silhouette 0.883 trên dữ liệu demo, cấu hình `log1p + StandardScaler` (`silhouette = 0.823`) được chọn vì `log1p` nén độ lệch phải của `Monetary` và `Frequency`, giúp mô hình ổn định hơn trước các khách hàng chi tiêu đột biến trong thực tế bán lẻ, đồng thời tạo ra 4 phân khúc dễ diễn giải và hành động.

## 3. Phân khúc khách hàng

| Cụm (ID) | Số khách | Recency trung vị | Frequency trung vị | Monetary trung vị | Tên nhóm đề xuất |
|---:|---:|---:|---:|---:|---|
| 0 | 24 | 16.0 ngày | 2.0 | 35.40 | Khách mới / Ít mua gần đây – Giá trị thấp |
| 1 | 24 | 100.0 ngày | 6.0 | 576.30 | Khách từng mua thường xuyên – Nguy cơ rời bỏ |
| 2 | 24 | 8.0 ngày | 8.0 | 3,049.44 | Khách hàng VIP / Trung thành giá trị cao |
| 3 | 24 | 150.0 ngày | 2.0 | 35.40 | Khách ngủ đông / Đã rời bỏ – Giá trị thấp |

**Lưu ý:** Tên nhóm được đặt hoàn toàn dựa trên giá trị RFM gốc, không dựa vào số hiệu cụm (0/1/2/3).

## 4. Hai đề xuất và giới hạn
1. **Nhóm Khách hàng VIP / Trung thành giá trị cao (Cụm 2):** Triển khai chương trình chăm sóc VIP (ưu đãi sớm sản phẩm mới, miễn phí vận chuyển, gói combo cao cấp `Luxury Decor` + `Premium Bundle`), vì nhóm này có `Recency` trung vị thấp nhất (8.0 ngày), `Frequency` cao nhất (8.0 hóa đơn) và `Monetary` trung vị đạt 3,049.44 (gấp ~5.3 lần Cụm 1 và ~86 lần Cụm 0/3).
2. **Nhóm Khách từng mua thường xuyên – Nguy cơ rời bỏ (Cụm 1):** Gửi chiến dịch tái kích hoạt (Win-back) qua email/tin nhắn kèm mã giảm giá có thời hạn cho nhóm sản phẩm văn phòng (`Desk Organizer`, `Office Essentials`), vì nhóm này từng có tần suất và chi tiêu tốt (`Frequency = 6.0`, `Monetary = 576.30`) nhưng đã 100.0 ngày chưa quay lại, cần kéo lại trước khi rơi vào trạng thái ngủ đông như Cụm 3 (`Recency = 150.0`).

**Giới hạn phân tích:**
- Dữ liệu sử dụng là dữ liệu giả lập quy mô nhỏ (96 khách hàng), không thể dùng để suy rộng trực tiếp cho khách hàng thật.
- Chưa có dữ liệu phản hồi sau chiến dịch để đo hiệu quả kinh doanh thực tế (ROI, tỷ lệ chuyển đổi); chỉ số Silhouette chỉ phản ánh độ tách biệt hình học trong không gian đặc trưng.
- Phân cụm RFM phụ thuộc vào mốc thời gian tham chiếu (`2026-07-01`) và hành vi mua theo mùa; doanh nghiệp cần đánh giá lại mô hình định kỳ (hàng tháng/hàng quý) vì khách hàng có thể dịch chuyển giữa các cụm theo thời gian.
