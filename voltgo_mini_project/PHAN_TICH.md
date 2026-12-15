# PHÂN TÍCH VÀ THIẾT KẾ – MINI PROJECT VOLTGO STATION

- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Máy đo (CPU, hệ điều hành) và phiên bản Python:**

## 1. Lựa chọn cấu trúc dữ liệu

| Chức năng | Cấu trúc đã chọn | Thao tác chính và Big-O | Lý do chọn | Phương án đã loại và vì sao |
|---|---|---|---|---|
| Hàng xe chờ (FR-01, FR-05) | Hai LinkedQueue | Thêm O(1), kiểm tra trùng O(n) | FIFO | list lấy đầu O(n) |
| Gọi xe luân phiên ưu tiên/thường (FR-06) | Hai Queue và biến đếm | O(1) | Đảm bảo lượt xe thường | Không cần sắp xếp |
| Xe rời hàng chờ (FR-07) | LinkedQueue | O(n) | Duyệt tìm biển số | Không dùng dict |
| Lịch sạc có Hoàn tác, Làm lại (FR-03) | | | | |
| Danh sách 5 xe vừa gọi (FR-06) | deque | O(1) | Tự bỏ xe cũ nhất | list phải xóa đầu |
| Tính tiền theo bậc (FR-08) | Đệ quy | O(b²) do cắt bảng giá | Xử lý từng bậc | Không dùng vòng lặp |

## 2. Độ phức tạp các phương thức

| Phương thức | Big-O (xấu nhất) | Lý do (một câu) |
|---|---|---|
| LinkedQueue.enqueue | | |
| LinkedQueue.dequeue | | |
| LinkedQueue.roi_hang | | |
| LichSac.huy_lich | | |
| LichSac.hoan_tac (thao tác huỷ) | | |
| TramSac.xe_den | O(n) | Kiểm tra trùng |
| TramSac.goi_xe | O(1) | Lấy đầu hàng |

## 3. Số đo hiệu năng (chức năng 10 trên máy của bạn)

```text
(Dán bảng in ra từ chức năng 10 – xoá dòng này)

```

Nhận xét: khi n gấp đôi, thời gian mỗi cột tăng khoảng mấy lần? Vì sao? Kết luận nên dùng cách nào cho VoltGo.

(Viết 3-5 câu – xoá dòng này)

## 4. Phân tích mã do AI sinh (ai_thong_ke.py)

| Hàm | Đúng/Sai với yêu cầu | Big-O | Giải thích |
|---|---|---|---|
| ai_tong_kwh | Đúng | O(n) | 10 và 20 cho tổng 30 |
| ai_bo_phien_xong | Sai | O(n²) | Hai phiên xong liên tiếp có thể bị bỏ sót, sửa đầu vào |
| ai_dem_luot | Đúng | O(n²) | A, B, A cho (A, 2), (B, 1) |
