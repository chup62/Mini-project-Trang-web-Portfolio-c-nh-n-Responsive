# Lựa chọn kỹ thuật và lý do

Mức AI: AI-0 (tự viết, không nhờ AI viết hộ). Viết ít nhất 3 mục, mỗi mục một tiêu đề cấp hai `##`, từ 25 từ trở lên, có phần "Lý do".
Mỗi mục trả lời: bạn chọn cách nào, có cách nào khác, vì sao chọn cách này, kiểm bằng gì (số đo ở một bề rộng cụ thể).
Xóa các dòng hướng dẫn trong dấu chú thích khi viết xong.

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: dùng Flexbox với `flex-basis` tính theo phần trăm còn lại sau khoảng trống: 100% cho 1 thẻ, `calc((100% - 24px) / 2)` cho 2 thẻ và `calc((100% - 72px) / 4)` cho 4 thẻ. Các thẻ dùng `flex: 1 1` ở từng breakpoint để cùng một hàng có chiều rộng bằng nhau. Cách khác là đặt `width` cố định bằng pixel, nhưng cách đó dễ tạo khoảng trống hoặc tràn khung khi container thay đổi.

Lý do: công thức trừ đúng tổng `gap` và chia đều phần còn lại, nên thẻ lấp kín hàng mà vẫn co theo container. Mình đã kiểm 1280 px; với container 1088 px và 3 khoảng trống 24 px, mỗi thẻ dự án rộng khoảng 254 px, đúng bố cục 4 thẻ. Thẻ dùng `margin-top: auto` để nút Xem dự án nằm sát đáy.

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: viết quy tắc gốc cho bố cục điện thoại 390 px, sau đó dùng đúng hai media query `min-width: 768px` và `min-width: 1024px`. Mỗi khối chỉ ghi các thay đổi cần thiết so với quy tắc trước, thay vì sao chép toàn bộ CSS.

Lý do: ưu tiên điện thoại trước giúp trang luôn có bố cục cơ bản, rõ ràng và có thể hoạt động ở màn hình nhỏ; media query sau mới mở rộng lưới và đổi hướng hàng. Hai điểm ngắt 768 px và 1024 px lấy trực tiếp từ bản giao thiết kế, dựa trên chiều rộng layout chứ không dựa trên tên hãng hay loại máy cụ thể. Mình kiểm hoạt động qua script ở 390, 768, 1024 và 1280 px.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: dùng `.container` với `max-width: 1152px`, `margin: 0 auto` và đệm ngang 16 px rồi đổi đệm thành 32 px từ 768 px. Mọi ảnh dùng `max-width: 100%`, `height: auto`, và trang dùng `box-sizing: border-box`.

Lý do: container giữ phần nội dung giữa trang, đồng thời giới hạn độ rộng ở màn hình lớn; đệm nội dung tạo khoảng cách an toàn ở màn hình nhỏ. Cách dùng chiều rộng 100% của toàn bộ khung cùng lề âm có thể làm phát sinh tràn và không ổn định. Mình kiểm các bề rộng 390 và 1280 px, nơi vùng nội dung lần lượt là 358 px và 1088 px; khi kéo khung trong khoảng 320 đến 1400 px, không thấy thanh cuộn ngang trên bố cục đã dùng.
