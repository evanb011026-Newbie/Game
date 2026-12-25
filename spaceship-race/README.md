# Spaceship Race

Game board đua tàu vũ trụ chạy trên trình duyệt, giao diện tiếng Việt. Đưa tàu tới Trạm Cuối trước đối thủ và né tàu Thợ Săn.

## Cách chơi

Mở `index.html` bằng Chrome, Edge hoặc Safari bản mới. Không cần cài đặt, nhưng cần có mạng để tải Three.js và phông chữ.

| Mức | Số ô | Xúc xắc | Số tàu |
|---|---|---|---|
| Dễ | 40 | 1 | 1–4 |
| Thường | 60 | 2 | 1–4 |
| Khó | 100 | 2 | 1–6 |

Mỗi tàu do người hoặc máy điều khiển. Có thể chơi chung một máy, hoặc mỗi người một máy: chọn "Nhiều máy", tạo phòng rồi gửi mã hay link mời. Luật đầy đủ nằm ngay trong game, ở mục "Luật chơi".

## Kỹ thuật

- Toàn bộ game nằm trong một file `index.html`, không có bước build.
- Đồ họa 3D dùng Three.js r128 và OrbitControls, tải từ jsDelivr. Nếu không tải được, game tự chuyển sang bàn 2D.
- Chơi nhiều máy dùng WebRTC qua PeerJS 1.5.4 và máy chủ tìm phòng công cộng của PeerJS. Mọi máy chạy cùng một ván với cùng hạt giống ngẫu nhiên, chỉ gửi cho nhau lựa chọn của người chơi. Máy tạo phòng phải giữ trang mở. Mạng chặn WebRTC thì không vào phòng được.
- Tám phi công lấy từ bộ mẫu 3D "Tám bạn thú tròn", đã rút gọn và nhúng ngay trong file cùng ảnh chân dung. Tranh mở đầu là SVG. Âm thanh và nhạc nền được tạo bằng Web Audio, không cần file ngoài.
- Các tùy chọn như tốc độ, âm thanh và cảnh phim được lưu trong `localStorage` của trình duyệt.
