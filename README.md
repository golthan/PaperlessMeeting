# Paperless Meeting System

Hệ thống phòng họp không giấy tờ: quản lý trọn vòng đời một cuộc họp trên web và điện thoại Android,
từ lúc lập lịch, gửi tài liệu, họp trực tiếp hoặc trực tuyến, biểu quyết, cho tới khi biên bản được
ký số và nhiệm vụ được giao.

> Cài đặt và sử dụng: xem [HUONG_DAN.md](HUONG_DAN.md).

## Chức năng

**Trước cuộc họp**

- Tạo cuộc họp theo từng bước: thông tin chung, thời gian và địa điểm, thành phần, chương trình nghị sự.
- Hai hình thức: họp tập trung và họp trực tuyến. Cuộc họp tập trung có thể bật thêm phòng video bất cứ lúc nào để người ở xa tham gia.
- Kiểm tra trùng lịch phòng, gửi lời mời, nhắc lịch trước 15 phút.
- Chỉ định chủ tọa và thư ký riêng cho từng cuộc họp.

**Trong cuộc họp**

- Phòng họp thời gian thực: video, chia sẻ màn hình, trò chuyện, giơ tay, mời phát biểu, ghi chú chung và ghi chú cá nhân.
- Tài liệu số: đăng, duyệt, trình chiếu cho cả phòng, thảo luận và ghi chú theo từng tài liệu.
- Điểm danh tự động khi vào phòng, tự bấm, hoặc do thư ký ghi nhận.
- Biểu quyết công khai hoặc kín, tổng hợp kết quả ngay khi chốt.
- Ghi lời nói tiếng Việt thành chữ, kèm tên người nói và thời điểm.

**Sau cuộc họp**

- Biên bản tự sinh từ dữ liệu cuộc họp, ký số RSA-2048, xuất PDF tiếng Việt.
- Trang tra cứu công khai bằng mã hoặc QR để kiểm tra biên bản có bị sửa sau khi ký hay không.
- Giao và theo dõi nhiệm vụ, tự đánh dấu nhiệm vụ quá hạn.
- Hồ sơ cuộc họp (tài liệu, ý kiến, biểu quyết, biên bản) xem lại được sau khi họp xong.

**Xuyên suốt**

- Trợ lý AI: tóm tắt tài liệu, hỏi đáp có trích dẫn số trang, tổng hợp thảo luận thành bản nháp cho biên bản.
- Thông báo tức thời trên web và điện thoại.
- Nhật ký truy vết các thao tác quan trọng, lọc và xuất CSV.
- Quản trị người dùng, phòng ban, phòng họp; xét duyệt tài khoản đăng ký mới.

## Vai trò

| Cấp | Vai trò | Quyền chính |
| --- | --- | --- |
| Hệ thống | Quản trị viên | Quản lý người dùng, phòng ban, phòng họp, xem nhật ký truy vết |
| Hệ thống | Người tổ chức | Tạo và lập lịch cuộc họp |
| Hệ thống | Người tham dự | Dự họp, nhận và cập nhật nhiệm vụ |
| Cuộc họp | Chủ tọa | Điều hành: phát biểu, chương trình, tài liệu, biểu quyết, ban hành biên bản |
| Cuộc họp | Thư ký | Điểm danh, ghi chú chung, soạn và ký biên bản, giao nhiệm vụ |
| Cuộc họp | Thành viên | Trao đổi, gửi tài liệu, biểu quyết, tự điểm danh |

Quyền điều hành gắn với vai trò trong từng cuộc họp, không gắn cứng với tài khoản.

## Kiến trúc

```mermaid
flowchart LR
  Web["Web (React)"] -->|REST + Socket.IO| API["Backend (Express)"]
  App["Android (Expo)"] -->|REST + Socket.IO| API
  Web -->|WebRTC| LK["LiveKit"]
  App -->|WebRTC| LK
  API --> DB[("PostgreSQL")]
  API --> LK
  API --> AI["Claude API"]
```

| Thành phần | Công nghệ |
| --- | --- |
| Backend | Node.js, Express, Socket.IO, JWT, PDFKit |
| Web | React 19, Vite, React Router |
| Mobile | React Native, Expo (Android) |
| Cơ sở dữ liệu | PostgreSQL 16 |
| Video | LiveKit tự vận hành |
| AI | Claude API (tuỳ chọn, không có khoá thì các phần khác vẫn chạy) |
| Hạ tầng | Docker Compose |

## Cấu trúc thư mục

```text
backend/    API, socket, nghiệp vụ và lược đồ cơ sở dữ liệu
frontend/   Ứng dụng web
mobile/     Ứng dụng Android
scripts/    Script khởi chạy, build và kiểm thử
```

## Bắt đầu nhanh

```powershell
npm install
Copy-Item backend/.env.example backend/.env
docker compose up -d postgres livekit
npm run seed            # chỉ chạy trên database trống
npm run dev:backend     # terminal 1
npm run dev:frontend    # terminal 2
```

Mở <http://localhost:5173>. Hướng dẫn đầy đủ, gồm cả app Android, ở [HUONG_DAN.md](HUONG_DAN.md).
