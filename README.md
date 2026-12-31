# Mình đi đâu? 3D · Việt Nam

Phát triển bởi **Long Ngo** · [MIT](LICENSE)

**[Mở ứng dụng trên GitHub Pages](https://adminvsrm.github.io/minhdidau/)** · Không cần đăng nhập

## Điều khiển bằng giọng nói tiếng Việt

Bấm nút micro nổi, cho phép dùng micro và đợi **Đang nghe**. Nói một câu, sau đó ngừng khoảng 1,5 giây hoặc nhấn lại micro. Mỗi lượt tối đa khoảng 16 giây. Trình duyệt nhận dạng, chọn điểm đi và điểm đến, tính đường và tự phát trên bản đồ. Mỗi lệnh thành công thay hành trình hiện tại bằng một chặng. Chọn **Hoàn tác** để khôi phục hành trình ngay trước lệnh đó.

- “Đi từ Bến Tre đến Vĩnh Long bằng ô tô.”
- “Từ Sài Gòn tới Cần Thơ bằng xe máy.”
- “Bay từ Hà Nội đến Đà Nẵng.”

Mặc định đi bằng ô tô. Máy bay, tàu hỏa và thuyền dùng tuyến mô phỏng. Nếu có nhiều kết quả, chọn địa danh phù hợp. Bấm **Giọng nói** để nhập hoặc sửa câu rồi chọn **Thực hiện**. Kéo nút mic bằng chuột hoặc chạm giữ rồi kéo. Có thể dùng các phím mũi tên khi nút được chọn. Vị trí được lưu trong trình duyệt.

Ứng dụng dùng [TinyASR](https://github.com/dkaraush/tinyasr) qua WebAssembly. Tệp nhận dạng, Silero VAD và mô hình tiếng Việt (khoảng 35 MB nén riêng mô hình) được tải từ máy chủ GitHub Pages của TinyASR khi bắt đầu dùng mic. Cần trình duyệt hiện đại hỗ trợ WebAssembly, Web Audio và micro qua HTTPS. Ứng dụng xử lý âm thanh cục bộ, không gửi bản ghi lên máy chủ. Tên địa điểm ngoài danh sách cục bộ và tọa độ định tuyến có thể được gửi cho dịch vụ bản đồ nêu bên dưới. Không có chế độ nghe liên tục.

## Dựng hành trình nhiều chặng

1. Bấm **Mẫu 3 chặng** để thử TP.HCM → Đà Lạt → Nha Trang → Đà Nẵng. Nút mẫu thay thế hành trình hiện tại. Chặng ô tô Đà Lạt – Nha Trang dùng mạng đường thực tế. Máy bay và tàu hỏa đi theo đường mô phỏng.
2. Chọn **+ Thêm điểm dừng** để nối điểm cuối hoặc chèn vào chặng đang chọn. Nhập tên, tọa độ hoặc chạm bản đồ. Điểm mới được dùng chung giữa hai chặng kề nhau.
3. Chọn từng chặng trong danh sách để đổi phương tiện, màu và kiểu đường. A và B là hai đầu chặng đang sửa. Đảo chiều sẽ giữ phương tiện của từng chặng và đảo thứ tự các điểm tự vẽ.
4. Nhấn **Xem phim hành trình** để xem từ đầu. Tắt **Camera bám theo** để giữ toàn cảnh. Dùng **Chỉnh tuyến** để trở lại bản đồ. Thanh phát trong chế độ chỉnh sửa dùng bản đồ 2D.
5. Bật **Địa hình 3D** để dựng bề mặt từ dữ liệu độ cao. Phim dùng phối cảnh và phóng đại địa hình để dễ quan sát. Bản đồ chỉnh sửa vẫn ở chế độ 2D.

## Camera 360°

- Chọn từng chặng và bật **Chuyển góc điện ảnh**. Ở chế độ tự động, các chặng lần lượt dùng góc theo sau, song song, bay vòng và toàn cảnh. Có thể chọn riêng kiểu quay cho từng chặng. Camera chuyển dần qua điểm dừng. Các thanh chỉnh trong chế độ này áp dụng cho cả phim.
- Khi xem phim, kéo ngang để xoay quanh mục tiêu, kéo dọc để nghiêng, cuộn hoặc chụm hai ngón để đổi độ cao. Thao tác này chuyển camera sang chế độ tự do. Bạn cũng có thể chọn khung phim rồi dùng phím mũi tên và phím cộng, trừ.
- Góc xoay 0–360°, góc nghiêng 0–68° tính từ hướng nhìn thẳng xuống, độ cao tương đối 35–245% theo tỷ lệ cảnh. Tắt **Camera bám theo** để xoay quanh tâm hành trình. Khi nhìn từ xa có thể thấy mép vùng bản đồ đã tải.
- Video dùng chế độ đang chọn khi bấm xuất. Chế độ tự do giữ góc đã chọn trong suốt phim. Các động tác kéo bằng tay không được ghi thành chuỗi chuyển động.

## Bám đường thực tế

Bấm **Bám đường thực tế** ở chặng đang chọn. Nếu đang dùng máy bay, thuyền hoặc tàu hỏa, nút này sẽ chuyển chặng sang ô tô. Chọn **Thêm điểm qua**, nhấn bản đồ theo thứ tự mong muốn rồi nhấn **Xong**. Kéo ghim để tính lại đường, hoàn tác hoặc xóa các điểm qua. **Thêm điểm dừng** tạo chặng riêng để đổi phương tiện.

OSRM tính đường cho ô tô, SUV, xe đạp và đi bộ. Valhalla tính đường xe máy và xe buýt. Chế độ xe buýt mô phỏng đường xe có thể chạy, không cung cấp tuyến công cộng hoặc lịch chạy. Ghim được ghép lên mạng đường, độ lệch lớn hơn 500 m sẽ được báo lỗi. Khi dịch vụ lỗi, ứng dụng không tự thay đường thực tế bằng đường thẳng. Không có dữ liệu ùn tắc trực tiếp. Chỉ dùng để làm phim, không dùng để dẫn đường.

## Xuất video

Chọn 720p, 1080p hoặc **4K UHD (3840 × 2160)** rồi nhấn **Xuất MP4**. Xem lại và bấm **Tải MP4**. Video ngang 16:9, 24 hình/giây, không âm thanh. Tổng thời lượng 6, 12 hoặc 24 giây được chia cho các chặng theo khoảng cách, với khoảng dừng ngắn trước khi đổi phương tiện. Tốc độ 2× biến 12 giây thành 6 giây.

Dùng Chrome hoặc Edge hiện đại qua HTTPS. WebCodecs ưu tiên H.264, dự phòng VP9 trong MP4 nếu thiết bị hỗ trợ. Một số trình phát cũ không đọc được VP9. Kết xuất 4K phụ thuộc bộ mã hóa, RAM và kết nối mạng. Bản đồ có thể kém sắc nét khi phóng to. Nếu máy thiếu tài nguyên, chọn 1080p hoặc 720p. Video được tạo trên máy người dùng, không tải lên máy chủ.

## Chọn hành trình

Chọn **Việt Nam** để xem toàn quốc hoặc **Vừa tuyến** để căn lại hành trình. Dùng nút **Tối** và **Sáng** để đổi nền. Tải [index.html](https://github.com/adminvsrm/minhdidau/raw/refs/heads/main/index.html) và mở bằng Chrome, Edge hoặc Firefox phiên bản mới. Không cần cài đặt hay khóa API. Có thể đưa chính tệp này lên máy chủ web tĩnh.

1. Chọn A và B bằng cách nhấn bản đồ, kéo ghim hoặc nhập địa danh rồi nhấn Enter và chọn kết quả. Tọa độ có dạng `10.243, 106.375`.
2. Chọn phương tiện và kiểu đường cho mỗi chặng.
3. Trong chế độ tự vẽ, nhấn bản đồ theo thứ tự để thêm điểm giữa A và B. Kéo điểm để chỉnh, hoặc xóa điểm vừa thêm.
4. Nhấn ▶ để phát, kéo thanh thời gian để tua. Thời lượng mặc định ở tốc độ 1× là 12 giây và độc lập với thời gian di chuyển ước tính.

## Bản đồ và phạm vi

- Dữ liệu độ cao [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) do Mapzen tổng hợp, phân phối qua AWS, mã hóa Terrarium. [Nguồn dữ liệu và ghi công](https://github.com/tilezen/joerd/blob/master/docs/attribution.md). Trình duyệt tải các ô địa hình theo vùng hành trình khi bật chế độ 3D.

- [Vietflex OpenMap](https://vietflexmap.github.io/openmap/) cung cấp bộ hiển thị MapLibre với nhãn tiếng Việt, nền sáng và tối của OpenFreeMap, OpenMapTiles và [OpenStreetMap](https://www.openstreetmap.org/copyright). Khi WebGL 2 không khả dụng hoặc nền vector gặp lỗi, ứng dụng dùng lớp Vietflex TEDP từ [tedp.vn](https://tedp.vn/) cho bản đồ và MP4.
- Tìm kiếm lọc theo Việt Nam. Bộ lọc tọa độ sử dụng đường bao [Natural Earth 1:50m](https://www.naturalearthdata.com/) thuộc phạm vi công cộng, có vùng đệm và các vùng đảo gần đúng. Đây là bộ lọc giao diện. Có thể có sai lệch gần biên giới, bờ biển và đảo nhỏ. Khung nhìn vẫn có thể hiện một phần các nước lân cận. Đường thẳng và đường cong minh họa có thể vượt ngoài vùng chọn.
- Google Fonts cung cấp [Be Vietnam Pro](https://fonts.google.com/specimen/Be+Vietnam+Pro). Nếu không tải được, trình duyệt dùng phông hệ thống. Bố cục tự chuyển theo chiều rộng và hướng màn hình.
- Bản đồ cần kết nối Internet. Khi tải bản đồ, dịch vụ nhận vùng hiển thị. Truy vấn ngoài danh sách địa danh có sẵn được gửi tới Photon (Komoot). Chế độ bám đường gửi tọa độ các điểm tới routing.openstreetmap.de hoặc valhalla1.openstreetmap.de. Dịch vụ công cộng có thể giới hạn lượt truy cập.

## Giấy phép

© 2026 Long Ngo. [MIT](LICENSE) áp dụng cho mã ứng dụng do Long Ngo phát triển. Leaflet giữ giấy phép BSD được nhúng trong HTML. TinyASR và mô hình sử dụng [Apache 2.0](https://github.com/dkaraush/tinyasr/blob/main/LICENSE), Silero VAD sử dụng MIT. Phông chữ, thư viện, hình ảnh và dữ liệu bản đồ của bên thứ ba tuân theo giấy phép và điều khoản của từng nhà cung cấp.
