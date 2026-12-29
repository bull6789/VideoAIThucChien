# Quy trình dựng Reel: AI Thực Chiến Bán Hàng

Muse: chọn đề, viết và chấm kịch bản, đọc audio, làm bìa, gửi gói, kiểm tra video, đăng Reel, đo số liệu.
Claude: quét kho mỗi 3 tiếng, dựng video, đẩy lại kho. Claude không đăng bài, không làm bìa, không xóa file.

## Muse gửi gói
Đặt ở gốc kho, nhánh main: `<MA>_GoiGuiClaude.zip`, ví dụ `AI01_TraLoiKhach_GoiGuiClaude.zip`.
`<MA>` không dấu, không khoảng trắng, mỗi Reel một mã, không dùng lại mã cũ.

Trong zip:
| File | Nội dung |
|---|---|
| `01_KICH_BAN.txt` | Đúng từng chữ audio đọc, mỗi dòng một câu. Ghi chú để trong [ngoặc vuông] |
| `02_AM_THANH.mp3` | Giọng đọc, không nhạc nền |
| `BRIEF.md` | Ý chính, từ khóa cần tô vàng, con số được hiện trên hình, câu hỏi bình luận cuối |
| `anh/` | Không bắt buộc: ảnh chụp màn hình hoặc ảnh minh họa, đã che thông tin riêng |
| `SAN_SANG_DUNG.txt` | Bắt buộc, có file này Claude mới dựng |

Nên dài 25–60 giây, câu đầu là hook, câu cuối là câu hỏi.

## Claude trả lại
- `<MA>/video/<MA>.mp4`: dọc 1080x1920, 30 fps, H.264, phụ đề cứng, dưới 95MB.
- `<MA>/XONG.txt`: đẩy SAU CÙNG. Có file này là video đã đủ, Muse tải về được.
- `<MA>/DANG_DUNG.txt`: Claude đang dựng, chưa lấy.
- `<MA>/LOI_DUNG.txt`: gói thiếu hoặc sai, có ghi lý do. Muse sửa rồi gửi lại với mã mới, thêm đuôi `_v2`.

Claude quét lúc 0:12, 3:12, 6:12, 9:12, 12:12, 15:12, 18:12, 21:12 (giờ Việt Nam), mỗi lượt một video, gói gửi trước dựng trước.

## Lưu ý
Kho này công khai: không đưa mật khẩu, khóa API, tên, số điện thoại hay tin nhắn của khách thật lên đây.

## Định hướng và số liệu
Cả hai bên đọc `DINH_HUONG_KENH.md` trước khi làm. Claude đọc thêm `SO_LIEU.csv` (nếu có) trước khi dựng để chọn kiểu hình, nhịp cảnh hợp với những Reel đang chạy tốt.
