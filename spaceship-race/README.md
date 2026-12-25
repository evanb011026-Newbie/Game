# Spaceship Race

Game board đua tàu vũ trụ chạy trên trình duyệt, giao diện tiếng Việt. Đưa tàu tới Trạm Cuối trước đối thủ và né tàu Thợ Săn.

## Cách chơi

Mở `index.html` bằng Chrome, Edge hoặc Safari bản mới. Không cần cài đặt, nhưng cần có mạng để tải Three.js và phông chữ.

| Mức | Số ô | Xúc xắc | Số tàu |
|---|---|---|---|
| Dễ | 40 | 1 | 1–4 |
| Thường | 60 | 2 | 1–4 |
| Khó | 100 | 2 | 1–6 |

Mỗi tàu do người hoặc máy điều khiển, chơi chung trên một thiết bị. Luật đầy đủ nằm ngay trong game, ở mục "Luật chơi".

## Kỹ thuật

- Toàn bộ game nằm trong một file `index.html`, không có bước build.
- Đồ họa 3D dùng Three.js r128 và OrbitControls, tải từ jsDelivr. Nếu không tải được, game tự chuyển sang bàn 2D.
- Sáu phi công thú và tranh mở đầu là SVG vẽ ngay trong file. Âm thanh và nhạc nền được tạo bằng Web Audio, không cần file ngoài.
- Các tùy chọn như tốc độ, âm thanh và cảnh phim được lưu trong `localStorage` của trình duyệt.
