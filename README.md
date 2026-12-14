# Lười — Đóng logo hàng loạt

**Lười** là phần mềm miễn phí cho tất cả mọi người, chạy ngay trên trình duyệt (GitHub Pages), xử lý ảnh hoàn toàn trên máy của bạn:

- Chọn thư mục ảnh gốc và thư mục lưu ảnh (File System Access API, Chrome/Edge).
- Đóng logo hàng loạt: thêm logo của riêng bạn, chỉnh vị trí 9 ô hoặc kéo thả trực tiếp trên ảnh xem trước, kích thước, độ mờ, khoảng cách mép. Logo bạn thêm chỉ đóng lên ảnh của thư mục đó, logo của website vẫn là Lười.
- Lưu preset thông số + logo đóng lên ảnh trên trình duyệt để lần sau dùng lại ngay; đổi tên, cập nhật hoặc xóa preset đã lưu (xóa có xác nhận).
- Cân màu trung tính (gray-world) và cân sáng, tăng nét nhẹ sau khi thu nhỏ.
- Xuất cạnh dài tối đa 2048px, JPEG/WebP chất lượng cao hoặc PNG, giữ tên file và cấu trúc thư mục con.
- Trình duyệt không hỗ trợ ghi thư mục sẽ tải về một file ZIP.

Ảnh không được tải lên máy chủ nào.

## Bảo vệ danh tính

- Bật/tắt trong mục Tinh chỉnh. Khi bật, web tự dò vị trí khuôn mặt ngay trên trình duyệt (YuNet chạy cục bộ, quét toàn ảnh + ảnh lật + ô cắt 2×2/3×3 phóng to rồi gộp khung trùng), mặc định làm mờ mắt mọi khuôn mặt.
- Bấm vào khuôn mặt người được phép lộ diện trong ảnh xem trước để giữ nguyên (khung xanh), các khuôn mặt còn lại vẫn mờ mắt (khung đỏ).
- Trước khi xuất hàng loạt, web đưa rà soát từng ảnh; khung xem ảnh mở rộng, zoom/kéo/toàn màn hình để chọn mặt tiện hơn; vẽ mờ thủ công bằng cách quét chuột liên tục lên các khuôn mặt rồi bấm Dừng; chỉnh mức mờ và kích thước dải che mắt.
- Chỉ phát hiện vị trí khuôn mặt, không nhận diện danh tính người, ảnh không gửi lên máy chủ.

## Giấy phép

MIT — xem file [LICENSE](LICENSE). Mô hình dò mặt YuNet thuộc OpenCV Zoo, giấy phép MIT (xem `yunet/LICENSE.txt`).
