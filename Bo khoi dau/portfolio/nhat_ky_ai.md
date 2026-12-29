# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao). Mỗi đoạn mã AI viết mà bạn đưa vào trang là một dòng.
Quyết định chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Bằng chứng là thông báo của script, của trình kiểm W3C, hoặc số đo ở một bề rộng cụ thể
(ví dụ "390 px: ô nhập rộng 316 px, cao 47,6 px"). Cần ít nhất 3 dòng, trong đó ít nhất 1 dòng Sửa hoặc Loại bỏ.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Cấu trúc form liên hệ với action="/lien-he" và các ràng buộc HTML | Giữ | Cấu trúc đúng yêu cầu; thuộc tính bắt buộc và pattern giữ được kiểm tra ở trình duyệt mà không cần gửi dữ liệu thật | Script `kiem_tra.py`: ô Họ tên/Thư điện tử/Lời nhắn được đánh dấu bắt buộc; ô Số điện thoại dùng pattern 10 chữ số bắt đầu bằng 0 |
| Bố cục `.project-card` dạng Flexbox với nút sát đáy và các ảnh 16:10 | Sửa | Phiên bản ban đầu dự kiến chưa có `margin-top: auto`, nên nút không thẳng hàng khi mô tả các thẻ có độ dài khác nhau | 390 px: thẻ dự án xếp một cột; 1024 px: thẻ tự giãn đều, nút được căn đáy bằng `margin-top: auto` |
| Danh sách hành trình ba mốc, chuyển sang hàng ngang ở desktop | Giữ | Đáp ứng phần Nâng cao và giữ bố cục dọc dễ đọc trên điện thoại | Script kiểm thẻ `.journey-item` có viền trái, nền trắng và `.journey-list` chuyển `flex-direction: row` từ 1024 px |
| Quy tắc `overflow-x: hidden` trên `body` | Loại bỏ | Ẩn tràn có thể che lỗi chứ không giải quyết nguyên nhân và script cần kiểm trang thật không có cuộn ngang | Cuộn ngang được kiểm bằng CSS không có bề rộng cố định trên thẻ và ảnh có `max-width: 100%`; giữ container/ảnh co giãn thay cho che tràn |

## Câu lệnh đã gửi AI

1. "Dựng lại toàn bộ trang portfolio theo thiet_ke.md, thêm nội dung của mình, đúng bố cục ba breakpoint và phần hành trình nâng cao."
