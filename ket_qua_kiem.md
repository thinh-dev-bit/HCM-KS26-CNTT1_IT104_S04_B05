# Phiếu ghi kết quả kiểm

Họ tên: Trịnh Phú Thịnh
Lớp: HCM-KS26-CNTT1
Ngày kiểm: 17/12/2026
Trình duyệt và phiên bản: Microsoft Edge 159.0.4402.55

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | 65/65 mục đạt |
| Trình kiểm W3C: số lỗi, số cảnh báo | 0 lỗi, 0 cảnh báo |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | Dừng ở ô Họ tên (`id="ho-ten"`), báo yêu cầu nhập liệu và không gửi biểu mẫu |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Dừng ở ô Mật khẩu (`id="mat-khau"`), báo cần ít nhất 8 ký tự (đang có 7 ký tự) và không gửi biểu mẫu |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | `file:///C:/dat-mua` (không hiển thị dữ liệu khách hàng hay mật khẩu trên thanh địa chỉ) |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | `file:///C:/dat-mua?ho_ten=L%C3%AA+Minh+Th%C6%B0&email=minhthu%40example.com&mat_khau=maytrang26&so_dien_thoai=0912345678&so_luong=1&ngay_nhan=2026-12-05&thanh_toan=tien_mat&dich_vu=goi_qua&tinh_thanh=da_nang&ghi_chu=` — Có, mật khẩu (`mat_khau=maytrang26`) hiện rõ ngay trên thanh địa chỉ |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 5 vùng: `banner` (`header`), `navigation` (`nav`), `main` (`main`), `complementary` (`aside`), `contentinfo` (`footer`) |
| Ngăn Accessibility: tên của ô mật khẩu | `Mật khẩu` |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không phải cuộn ngang ở cả 390 px và 1280 px, nội dung đọc được bình thường |

Một điều tôi phải sửa sau khi kiểm (nếu có): Không có lỗi cần sửa (đạt 65/65 mục kiểm tự động, 0 lỗi và 0 cảnh báo trên W3C).
