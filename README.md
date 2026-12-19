# ScanPocket

Ứng dụng web cài đặt được (PWA) để quét QR và barcode bằng camera hoặc ảnh. Thư viện ZXing được đóng gói sẵn. Ảnh và kết quả được xử lý trên thiết bị. Lịch sử tối đa 50 mã được lưu trong trình duyệt.

## Cài trên điện thoại

1. Đưa toàn bộ thư mục này lên dịch vụ lưu trữ web tĩnh có HTTPS. Giữ nguyên cấu trúc các tệp.
2. Mở địa chỉ HTTPS trên điện thoại. Cho phép camera khi bấm **Bật camera**.
3. Trong Chrome, dùng **Cài ứng dụng** hoặc menu trình duyệt. Trên iPhone, mở bằng Safari rồi chọn **Chia sẻ → Thêm vào Màn hình chính**.
4. Firefox có thể mở và quét trên web nếu hỗ trợ camera. Khả năng cài vào màn hình chính tùy phiên bản và hệ điều hành. Firefox máy tính có thể không hỗ trợ cài PWA.

Sau lần mở trực tuyến đầu tiên và khi bộ nhớ đệm đã hoàn tất, ứng dụng có thể hoạt động ngoại tuyến. Trình duyệt có thể xóa bộ nhớ đệm khi thiếu dung lượng.

## Chạy thử trên máy tính

Cài Node.js, mở terminal trong thư mục và chạy:

    node server.cjs

Mở http://localhost:8080. Địa chỉ HTTP qua IP mạng nội bộ thường không được phép dùng camera hoặc service worker. Để thử trên điện thoại, hãy dùng địa chỉ HTTPS đã triển khai.

## Sử dụng

Bật camera và đưa mã vào khung. Có thể đổi camera hoặc bật đèn nếu thiết bị hỗ trợ. Chọn ảnh để đọc mã từ thư viện. Kết quả có thể sao chép, mở nếu là liên kết HTTP/HTTPS, hoặc xem lại trong lịch sử.

## Tệp và giấy phép

- index.html, style.css, app.js: giao diện và chức năng.
- manifest.webmanifest, sw.js, icon-*.png: cài đặt và bộ nhớ đệm ngoại tuyến.
- zxing.min.js: @zxing/library 0.21.3, Apache License 2.0. Xem ZXING-LICENSE.txt.
- server.cjs: máy chủ thử nghiệm cục bộ, không cần cài thêm gói.
