Hãy viết mã nguồn hoàn chỉnh (gộp trong 1 file index.html duy nhất dùng HTML5, CSS3, JavaScript và thư viện Three.js qua CDN) để tạo một trang web tương tác 3D chủ đề "[ĐIỀN TÊN DỰ ÁN CỦA BẠN - VD: HẢI ĐĂNG TRI THỨC]" mang phong cách kể chuyện kết hợp đồ họa 3D giống như một ngọn hải đăng giữa đại dương với 10 tầng kiến trúc.

YÊU CẦU CHI TIẾT VỀ GIAO DIỆN & TÍNH NĂNG:

1. MÀN HÌNH MỞ ĐẦU (INTRO OVERLAY):
- Nền tối mờ phủ lên cảnh 3D phía sau, hiệu ứng kính mờ (glassmorphism).
- Hiển thị tiêu đề lớn dự án, dòng phụ đề nhỏ "[ĐIỀN MÔN HỌC/DỰ ÁN]", và câu trích dẫn truyền cảm hứng: "[ĐIỀN CÂU TRÍCH DẪN CỦA BẠN]".
- Có 2 nút bấm: "Bắt đầu hành trình khám phá" (tắt màn hình chờ, đưa camera bay mượt mà vào ngọn hải đăng) và nút nhỏ "Bỏ qua mở đầu (Skip Intro)".

2. CẢNH QUAN 3D & NGỌN HẢI ĐĂNG 10 TẦNG (THREE.JS):
- Dựng mô hình 3D ngọn hải đăng sừng sững trên mỏm đá giữa mặt biển có sóng chuyển động nhẹ.
- Cấu trúc tháp chia rõ rệt thành 10 tầng kiến trúc xếp chồng từ chân đá lên tới đỉnh đèn hải đăng (mỗi tầng có lan can, cửa sổ phát sáng ấm áp, phân tách rõ ràng để người dùng nhìn thấy 10 tầng riêng biệt). Trên đỉnh có chùm tia sáng quét xoay vòng liên tục.
- Tương tác chuột/cảm ứng: Cho phép người dùng "Giữ và kéo" ngang để xoay góc nhìn quanh ngọn hải đăng từ 0° đến 180°.
- Hiệu ứng chuyển đổi 2 thế giới theo góc xoay (0° -> 180°):
  + Ở góc 0° (Mặt Sáng — Ban Ngày): Bầu trời xanh trong, mặt trời rực rỡ, ánh sáng vàng ấm, biển xanh êm ả, có vài cánh chim hải âu bay lượn.
  + Ở góc 90° (Chuyển Giao — Hoàng Hôn/Chạng Vạng): Trời chuyển tím cam, mây kéo tới, sóng biển mạnh hơn.
  + Ở góc 180° (Mặt Tối — Đêm Bão): Bầu trời tối sầm, mưa rơi, có hiệu ứng tia chớp lóe sáng ngẫu nhiên, biển động dữ dội, ngọn đèn hải đăng tỏa sáng rực rỡ nhất xuyên màn đêm.

3. BẢNG ĐIỀU KHIỂN & THANH CÔNG CỤ (HUD):
- Góc trên bên trái: Tên dự án, chỉ số góc xoay hiện tại (VD: "0° • Mặt Sáng — Bình Minh Cơ Hội"), nút ẩn/hiện bảng điều khiển và nút "Reset 0°".
- Thanh chuyển nhanh trạng thái ở cạnh dưới/trên gồm 3 nút bấm nhanh: "☀️ 0° Sáng", "🌗 90° Chuyển", "🌌 180° Bão" (khi bấm sẽ tự động xoay mượt camera đến góc tương ứng).
- Bảng cài đặt "Khám Phá & Cài Đặt":
  + Bộ chọn "Chất lượng đồ họa": 3 nút [High] [Balanced] [Performance] (điều chỉnh độ phân giải pixel, đổ bóng và số lượng hạt mưa/sóng để chạy mượt trên cả điện thoại lẫn máy tính).
  + Bộ chọn "Giao diện thẻ đọc": cho phép đổi màu nền khung đọc chữ giữa "Kem ấm (Dễ đọc)", "Trắng sáng", và "Tối (Dark mode)".
  + Menu danh sách 10 tầng ("10 Tầng Kiến Trúc Hải Đăng - Click để Zoom"): bấm vào tầng nào thì camera tự động zoom mượt mà lại gần đúng độ cao của tầng đó trên mô hình 3D.

4. THẺ ĐỌC NỘI DUNG 10 TẦNG (STORY CARD):
- Khi chọn một tầng, hiển thị một thẻ nội dung đẹp mắt, dễ đọc ở cạnh màn hình với đầy đủ thông tin:
  + Số thứ tự tầng (VD: "Tầng 1 / 10") + Tên kiến trúc tầng + Nhãn phần bài.
  + Tiêu đề luận điểm + Đoạn văn nội dung chi tiết.
- Cuối thẻ có 2 nút điều hướng: "← Tầng trước" và "Tầng tiếp →" để người xem đi lần lượt hết 10 tầng.
- Hãy điền sẵn nội dung mẫu ý nghĩa và sâu sắc cho cả 10 tầng theo chủ đề "[ĐIỀN CHỦ ĐỀ BÀI VIẾT CỦA BẠN]" (Tầng 1: Mở bài/Khởi đầu -> Tầng 2 đến Tầng 9: Các luận điểm phân tích cơ hội, thử thách, bản lĩnh, tri thức, hành động... -> Tầng 10: Kết bài/Tỏa sáng).

5. YÊU CẦU KỸ THUẬT:
- Giao diện tiếng Việt hoàn chỉnh, font chữ đẹp (dùng Google Fonts như 'Playfair Display' cho tiêu đề và 'Be Vietnam Pro' cho nội dung).
- Tương thích tốt (responsive) trên cả màn hình máy tính và điện thoại.
- Code chạy ngay không lỗi khi mở file index.html trên trình duyệt.
