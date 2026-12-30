# Mình đi đâu? 3D · Việt Nam

Phát triển bởi **Long Ngo** · [MIT](LICENSE)

**[Mở ứng dụng trên GitHub Pages](https://adminvsrm.github.io/minhdidau/)** · Không cần đăng nhập

## Tạo video hành trình

Chọn một trong chín mô hình 3D và màu yêu thích. Ứng dụng chiếu các khối 3D lên bản đồ 2D, xoay phương tiện theo hướng tuyến. Chọn thời lượng gốc 6, 12 hoặc 24 giây. Tốc độ phát cũng áp dụng cho video, ví dụ 12 giây ở 2× cho tệp dài 6 giây.

Chọn HD 720p hoặc Full HD 1080p rồi nhấn **Xuất MP4**. Xem lại và nhấn **Tải MP4**. Video ngang 16:9, 24 hình/giây, không âm thanh. Hình xuất tự căn toàn tuyến. Hãy dùng Chrome hoặc Edge phiên bản mới qua HTTPS. Bộ mã hóa WebCodecs ưu tiên H.264 và có thể dùng VP9 trong MP4 nếu thiết bị hỗ trợ. Một số trình phát cũ không đọc được VP9. Nếu thiếu tài nguyên, chọn 720p hoặc giảm thời lượng.

Video được tạo trên máy người dùng. Không tải video lên máy chủ. Cần Internet để tải bản đồ nền.

## Chọn hành trình

Chọn **Việt Nam** để xem toàn quốc hoặc **Vừa tuyến** để căn lại hành trình. Dùng nút **Tối** và **Sáng** để đổi nền. Tải [index.html](https://github.com/adminvsrm/minhdidau/raw/refs/heads/main/index.html) và mở bằng Chrome, Edge hoặc Firefox phiên bản mới. Không cần cài đặt hay khóa API. Có thể đưa chính tệp này lên máy chủ web tĩnh.

1. Chọn A và B bằng cách nhấn bản đồ, kéo ghim hoặc nhập địa danh rồi nhấn Enter và chọn kết quả. Tọa độ có dạng `10.243, 106.375`.
2. Chọn phương tiện và kiểu đường. Ô tô, SUV, xe đạp và đi bộ hỗ trợ định tuyến qua OSRM. Các biểu tượng khác dùng đường thẳng, đường cong hoặc tuyến tự vẽ. Không dùng để dẫn đường.
3. Trong chế độ tự vẽ, nhấn bản đồ theo thứ tự để thêm điểm giữa A và B. Kéo điểm để chỉnh, hoặc xóa điểm vừa thêm.
4. Nhấn ▶ để phát, kéo thanh thời gian để tua. Thời lượng mặc định ở tốc độ 1× là 12 giây và độc lập với thời gian di chuyển ước tính.

## Bản đồ và phạm vi

- [Vietflex OpenMap](https://vietflexmap.github.io/openmap/) cung cấp bộ hiển thị MapLibre với nhãn tiếng Việt, nền sáng và tối của OpenFreeMap, OpenMapTiles và [OpenStreetMap](https://www.openstreetmap.org/copyright). Khi WebGL 2 không khả dụng hoặc nền vector gặp lỗi, ứng dụng dùng lớp Vietflex TEDP từ [tedp.vn](https://tedp.vn/) cho bản đồ và MP4.
- Tìm kiếm lọc theo Việt Nam. Bộ lọc tọa độ sử dụng đường bao [Natural Earth 1:50m](https://www.naturalearthdata.com/) thuộc phạm vi công cộng, có vùng đệm và các vùng đảo gần đúng. Đây là bộ lọc giao diện. Có thể có sai lệch gần biên giới, bờ biển và đảo nhỏ. Khung nhìn vẫn có thể hiện một phần các nước lân cận. Đường thẳng và đường cong minh họa có thể vượt ngoài vùng chọn.
- Google Fonts cung cấp [Be Vietnam Pro](https://fonts.google.com/specimen/Be+Vietnam+Pro). Nếu không tải được, trình duyệt dùng phông hệ thống. Bố cục tự chuyển theo chiều rộng và hướng màn hình.
- Bản đồ cần kết nối Internet. Khi tải bản đồ, dịch vụ nhận vùng hiển thị. Truy vấn ngoài danh sách địa danh có sẵn được gửi tới Photon (Komoot). Chế độ bám đường gửi tọa độ hai đầu tới routing.openstreetmap.de. Dịch vụ công cộng có thể giới hạn lượt truy cập.

## Giấy phép

© 2026 Long Ngo. [MIT](LICENSE) áp dụng cho mã ứng dụng do Long Ngo phát triển. Leaflet giữ giấy phép BSD được nhúng trong HTML. Phông chữ, thư viện, hình ảnh và dữ liệu bản đồ của bên thứ ba tuân theo giấy phép và điều khoản của từng nhà cung cấp.
