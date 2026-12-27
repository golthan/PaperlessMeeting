# Hướng dẫn cài đặt và sử dụng

Giới thiệu chung về hệ thống: xem [README.md](README.md).

- [Yêu cầu](#yêu-cầu)
- [Cài đặt lần đầu](#cài-đặt-lần-đầu)
- [Chạy hệ thống](#chạy-hệ-thống)
- [Cấu hình](#cấu-hình)
- [Sử dụng](#sử-dụng)
- [App Android](#app-android)
- [Thử nhiều người trên một máy](#thử-nhiều-người-trên-một-máy)
- [Cơ sở dữ liệu](#cơ-sở-dữ-liệu)
- [Kiểm tra và kiểm thử](#kiểm-tra-và-kiểm-thử)
- [Lỗi thường gặp](#lỗi-thường-gặp)

## Yêu cầu

- Node.js 20 trở lên và Docker Desktop.
- Chrome hoặc Edge (Firefox và Safari chưa hỗ trợ phần ghi lời nói thành chữ).
- Android Studio và JDK 17 nếu muốn chạy app Android có video.

Các script `.ps1` viết cho Windows PowerShell.

## Cài đặt lần đầu

Từ thư mục gốc dự án:

```powershell
npm install
Copy-Item backend/.env.example backend/.env
docker compose up -d postgres livekit
```

Mở `backend/.env`, đổi `JWT_SECRET` và `SIGNING_KEY_SECRET` thành chuỗi ngẫu nhiên dài. Sau đó tạo dữ liệu mẫu:

```powershell
npm run seed
```

> **`npm run seed` xoá sạch dữ liệu cũ**, chỉ chạy trên database trống. Database đã có dữ liệu thì
> dùng `npm run migrate`: lệnh này chỉ cập nhật cấu trúc bảng và giữ nguyên dữ liệu.

Tài khoản mẫu, mật khẩu đều là `123456`:

| Tài khoản | Vai trò |
| --- | --- |
| `admin@example.com` | Quản trị viên |
| `organizer@example.com` | Người tổ chức |
| `participant1@example.com` | Người tham dự |
| `participant2@example.com` | Người tham dự |

## Chạy hệ thống

**Chỉ web** (mỗi lệnh một terminal):

```powershell
npm run dev:backend
```

```powershell
npm run dev:frontend
```

**Toàn bộ bằng một lệnh**, gồm Docker, backend, web, emulator và app Android:

```powershell
npm run demo
```

Dịch vụ nào đang chạy thì được bỏ qua, dữ liệu giữ nguyên.

| Địa chỉ | Nội dung |
| --- | --- |
| <http://localhost:5173> | Web |
| <http://localhost:4000/api/health> | Kiểm tra backend |
| <http://localhost:8080> | Adminer, nếu đã bật |

## Cấu hình

Các biến chính trong `backend/.env`:

| Biến | Ý nghĩa |
| --- | --- |
| `DATABASE_URL` | Chuỗi kết nối PostgreSQL |
| `JWT_SECRET` | Khoá ký phiên đăng nhập |
| `SIGNING_KEY_SECRET` | Khoá mã hoá các khoá ký số. Đặt một lần rồi giữ nguyên, đổi giá trị thì người đã có khoá không ký tiếp được |
| `MAX_FILE_SIZE_MB` | Dung lượng tối đa của một tài liệu, mặc định 20 |
| `ANTHROPIC_API_KEY` | Khoá Claude API. Để trống thì tính năng AI tắt, các phần khác vẫn chạy |
| `AI_MODEL` | Tên model, viết bằng dấu gạch ngang, ví dụ `claude-opus-5-5` |
| `LIVEKIT_WS_URL` | Địa chỉ video cho trình duyệt và app. Để trống khi chạy trên máy cá nhân |
| `LIVEKIT_HOST_URL` | Địa chỉ backend dùng để gọi LiveKit, mặc định `http://localhost:7880` |
| `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | Phải khớp với `livekit.yaml`. Đổi cả hai nơi khi triển khai thật |

Sửa `.env` xong phải khởi động lại backend.

## Sử dụng

### Quản trị viên

1. **Người dùng**: duyệt hồ sơ đăng ký, cấp quyền, khoá hoặc mở khoá tài khoản.
2. **Phòng ban**, **Phòng họp**: khai báo danh mục dùng khi lập lịch.
3. **Nhật ký truy vết**: lọc theo nhóm hành động, thời gian, từ khoá; xuất CSV.

### Tạo và chuẩn bị cuộc họp

1. Đăng nhập tài khoản Người tổ chức, vào **Cuộc họp** và mở biểu mẫu tạo cuộc họp.
2. Điền lần lượt năm bước. Mỗi cuộc họp cần đúng một chủ tọa và một thư ký.
3. Người được mời nhận thông báo, bấm **Nhận** hoặc **Từ chối**.
4. Trong trang chi tiết, đăng tài liệu trước và soạn sẵn biểu quyết nếu cần.

### Trong cuộc họp

1. Chủ tọa bấm **Bắt đầu & vào phòng**; người dự bấm **Vào phòng họp**. Vào phòng là được điểm danh, vào muộn quá 10 phút thì ghi nhận đi muộn.
2. Họp tập trung cần người dự từ xa thì chủ tọa bấm **Bật phòng trực tuyến**.
3. Ở chế độ **Điều hành lượt nói**, người dự giơ tay và chủ tọa bấm **Mời phát biểu**. Hệ thống không tự mở micro của ai.
4. Tab **Tài liệu**: chọn tài liệu, bấm **Trình chiếu cho cả phòng**, thảo luận, ghi chú, tóm tắt hoặc hỏi AI. AI đọc được PDF và văn bản thuần.
5. Tab **Biểu quyết**: chủ tọa bấm **Mở lấy ý kiến**, mọi người bỏ phiếu, rồi **Chốt kết quả**.
6. Tab **Lời nói**: người phát biểu bấm **Ghi lời nói của tôi**. Chủ tọa và thư ký sửa được đoạn máy nghe sai.

### Biên bản

Trong trang chi tiết, tab **Biên bản**:

1. **AI tổng hợp thảo luận** để có bản nháp phần diễn biến (tuỳ chọn), rà soát rồi bấm **Dùng làm ghi chú chung**.
2. **Tự sinh biên bản**, bổ sung kết luận của chủ tọa, **Lưu biên bản**.
3. **Ký số biên bản**: chủ tọa và thư ký ký được. Đã ký thì nội dung bị khoá, muốn sửa phải gỡ chữ ký.
4. Chủ tọa bấm **Ban hành** để sinh mã tra cứu, sau đó **Tải PDF**.

Người nhận bản in quét QR hoặc nhập mã tại `/verify` để kiểm tra, không cần đăng nhập. Trang tra cứu
không hiển thị nội dung biên bản.

### Nhiệm vụ

Chủ tọa hoặc thư ký giao việc ở tab **Nhiệm vụ** của cuộc họp. Người nhận theo dõi và cập nhật ở
mục **Nhiệm vụ** trên menu.

## App Android

### Emulator

Cần ít nhất một thiết bị ảo (AVD) trong Android Studio.

```powershell
npm run android:emu
```

Chưa có APK thì script tự build, lần đầu mất khoảng 10-20 phút. Sửa code mobile xong thì build lại:

```powershell
npm run android:build
```

Script tự đặt `LIVEKIT_NODE_IP`, nối micro của máy tính vào emulator và cấp quyền micro, camera.
Muốn dùng webcam thật thì tắt emulator, đặt `$env:EMU_CAMERA = "webcam0"` rồi chạy lại.

Chưa cài Android Studio thì chạy bằng Expo Go với `npm run android:expogo`, đủ chức năng trừ video trong app.

### Điện thoại thật

Điện thoại và máy tính cùng mạng Wi-Fi. Thay `192.168.1.5` bằng IP của máy tính:

```powershell
$env:ANDROID_ARCH = "arm64-v8a"
$env:ANDROID_API_URL = "http://192.168.1.5:4000/api"
$env:LIVEKIT_NODE_IP = "192.168.1.5"
docker compose up -d livekit
npm run android:build
```

Cài file `mobile/android/app/build/outputs/apk/release/app-release.apk` lên điện thoại. Tường lửa cần mở
cổng `4000`, `7880`, `7881` và UDP `50000-50019`. Chi tiết: [mobile/README.md](mobile/README.md).

## Thử nhiều người trên một máy

```powershell
npm run test:windows
```

Lệnh này mở 3 cửa sổ trình duyệt với hồ sơ riêng, mỗi cửa sổ đăng nhập một tài khoản. Các tab thường
dùng chung phiên đăng nhập nên không tách được người dùng.

Mặc định dùng micro và camera giả. Muốn dùng thiết bị thật hoặc đổi số cửa sổ:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/open-test-windows.ps1 -Count 2 -RealDevices
```

## Cơ sở dữ liệu

Mở Adminer và pgAdmin (có sơ đồ quan hệ):

```powershell
npm run db:view
```

Adminer ở <http://localhost:8080> tự đăng nhập. pgAdmin ở <http://localhost:8081> hỏi mật khẩu database
lần đầu: `paperless`. Chuột phải vào database, chọn **ERD For Database** để xem sơ đồ.

Kết nối bằng phần mềm khác: `localhost:5432`, database `paperless_meeting`, tài khoản và mật khẩu `paperless`.

Xem nhanh dữ liệu theo nghiệp vụ:

```powershell
npm run db:queries
```

Sao lưu:

```powershell
cmd /c "docker exec paperless-meeting-postgres pg_dump -U paperless -d paperless_meeting > backup.sql"
```

Khôi phục vào database trống:

```powershell
cmd /c "docker exec -i paperless-meeting-postgres psql -U paperless -d paperless_meeting < backup.sql"
```

Dừng dịch vụ, giữ nguyên dữ liệu:

```powershell
docker compose down
```

Thêm `-v` vào lệnh trên sẽ **xoá toàn bộ dữ liệu**.

## Kiểm tra và kiểm thử

| Lệnh | Việc làm |
| --- | --- |
| `npm run check` | Kiểm tra backend, build web và đóng gói bundle Android |
| `npm run test:api` | Kiểm thử API; cần backend và Docker đang chạy. Kết quả ở `scripts/kiem-thu/ket-qua/` |

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
| --- | --- |
| Đổi `.env` mà không có tác dụng | Tắt hẳn tiến trình đang giữ cổng 4000 rồi chạy lại backend |
| AI báo không tìm thấy model | Viết tên model bằng dấu gạch ngang, không dùng dấu chấm |
| Vào phòng video nhưng đen hình, không có tiếng | Đặt `LIVEKIT_NODE_IP` là IP mà thiết bị tới được, rồi chạy lại `docker compose up -d livekit` |
| Camera đang bị chiếm | Windows chỉ cho một chương trình giữ camera; đóng cửa sổ khác hoặc dùng `npm run test:windows` |
| Không thấy nút ghi lời nói | Dùng Chrome hoặc Edge, mở trang qua `localhost` hoặc HTTPS |
| Không ký được biên bản | Kiểm tra `SIGNING_KEY_SECRET` có bị đổi không |
| App báo "Incompatible React versions" | Giữ nguyên `mobile/metro.config.js` |
