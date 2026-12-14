# ĐÓNG LOGO — Caritas Đà Lạt

Website tĩnh chạy trên GitHub Pages, xử lý ảnh hoàn toàn ngay trên trình duyệt:

- Chọn thư mục ảnh gốc và thư mục lưu ảnh (File System Access API, Chrome/Edge).
- Đóng logo Caritas Đà Lạt (nền trong suốt) hàng loạt, chỉnh được vị trí 9 ô hoặc kéo thả trực tiếp trên ảnh xem trước, kích thước, độ mờ, khoảng cách mép.
- Cân màu trung tính (gray-world) và cân sáng, tăng nét nhẹ sau khi thu nhỏ.
- Xuất cạnh dài tối đa 2048px, JPEG/WebP chất lượng cao hoặc PNG, giữ tên file và cấu trúc thư mục con.
- Trình duyệt không hỗ trợ ghi thư mục sẽ tải về một file ZIP.

Ảnh không được tải lên máy chủ nào.

## Bảo vệ danh tính người yếu thế / bệnh nhân

- Bật/tắt trong mục Tinh chỉnh. Khi bật, web tự dò vị trí khuôn mặt ngay trên trình duyệt (YuNet chạy cục bộ, quét toàn ảnh + ảnh lật + ô cắt 2×2/3×3 phóng to rồi gộp khung trùng), mặc định làm mờ mắt mọi khuôn mặt.
- Bấm vào khuôn mặt nhân viên trong ảnh xem trước để giữ nguyên (khung xanh), các khuôn mặt còn lại vẫn mờ mắt (khung đỏ).
- Trước khi xuất hàng loạt, web đưa rà soát từng ảnh; vẽ mờ thủ công bằng cách quét chuột liên tục lên các khuôn mặt rồi bấm Dừng, xóa khung thừa khi máy sót/thừa; chỉnh mức mờ và kích thước dải che mắt.
- Chỉ phát hiện vị trí khuôn mặt, không nhận diện danh tính người, ảnh không gửi lên máy chủ. Máy không tự phân biệt bệnh nhân với nhân viên nên bước bấm giữ mặt nhân viên là chốt an toàn.
