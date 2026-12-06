# Thư mục phát hành

Claude đặt vào đây file cập nhật của mỗi bản mới:

- `RiFilmFilter-update.zip` — file cập nhật (app tự tải về).
- `version.txt` — số phiên bản, ví dụ `1.2.5`.
- `notes.md` — mô tả thay đổi.

Khi `version.txt` đổi, GitHub Actions tự tạo **bản nháp** release `v<số phiên bản>` gắn sẵn file và mô tả.
Bạn vào **Releases**, mở bản nháp, bấm **Publish release** là xong.

- Bản đã Publish không bao giờ bị ghi đè (quy trình báo lỗi nếu trùng số).
- Bản đầy đủ `RiFilmFilter-win-x64.zip` (~200 MB) vượt giới hạn file của repo, nên khi cần vẫn tự thả vào bản nháp trước khi Publish.
- Số phiên bản bắt đầu bằng `0.0.0` là bản thử: tạo nháp rồi tự xoá.
