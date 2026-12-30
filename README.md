# Mình đi đâu?

Tạo hoạt ảnh bản đồ ngay trong trình duyệt. Tải [index.html](https://github.com/adminvsrm/minhdidau/raw/refs/heads/main/index.html) và mở bằng Chrome, Edge hoặc Firefox phiên bản mới. Không cần cài đặt hay khóa API. Có thể đưa chính tệp này lên máy chủ web tĩnh.

1. Chọn A và B bằng cách nhấn bản đồ, kéo ghim hoặc nhập địa danh rồi nhấn Enter và chọn kết quả. Tọa độ có dạng `10.243, 106.375`.
2. Chọn phương tiện và kiểu đường. Ô tô, SUV, xe đạp và đi bộ hỗ trợ định tuyến qua OSRM. Các biểu tượng khác dùng đường thẳng, đường cong hoặc tuyến tự vẽ. Không dùng để dẫn đường.
3. Trong chế độ tự vẽ, nhấn bản đồ theo thứ tự để thêm điểm giữa A và B. Kéo điểm để chỉnh, hoặc xóa điểm vừa thêm.
4. Nhấn ▶ để phát, kéo thanh thời gian để tua. Thời lượng hoạt ảnh ở tốc độ 1× là 12 giây và độc lập với thời gian di chuyển ước tính.

## Dữ liệu và kết nối

Leaflet được nhúng trong HTML, kèm giấy phép BSD. Bản đồ nền [CARTO](https://carto.com/attributions) sử dụng dữ liệu [OpenStreetMap](https://www.openstreetmap.org/copyright). Khi tải bản đồ, dịch vụ nhận vùng hiển thị. Truy vấn địa danh ngoài danh sách có sẵn được gửi đến Photon (Komoot). Chế độ bám đường gửi tọa độ hai đầu tới routing.openstreetmap.de. Các dịch vụ công cộng cần Internet và có thể giới hạn lượt truy cập. Sơ đồ dự phòng chỉ minh họa một phần Việt Nam. Không có máy chủ riêng lưu chuyến đi.
