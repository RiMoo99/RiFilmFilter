# RiFilmFilter

App Windows để khớp màu video theo ảnh mẫu và dựng video đơn giản trên timeline.

![Khớp màu theo ảnh mẫu, xem trước và sau](hinh/khop-mau.png)

## Cài lần đầu (Windows 10/11, 64-bit)
1. Tải [RiFilmFilter-may-moi.zip](https://github.com/RiMoo99/RiFilmFilter/releases/latest/download/RiFilmFilter-may-moi.zip).
2. Chuột phải vào file, chọn **Extract All…** để giải nén vào chỗ bạn muốn để app.
3. Mở thư mục **RiFilmFilter** vừa giải nén, chạy **RiFilmFilter.exe**.
   Nếu Windows báo "Windows protected your PC": bấm **More info**, rồi **Run anyway**.
4. App báo máy chưa có FFmpeg, bấm **Tải về** (khoảng 81 MB, chỉ tải một lần) là dùng được. Lỡ tắt thông báo thì vào **Cài đặt**, mục **Thành phần đi kèm**.

**Máy đã cài app** thì không cần tải gì ở đây. App tự tải bản mới, bạn bấm **Khởi động lại ngay** là xong.

## Khớp màu
- Thả ảnh mẫu và video vào, app tự đưa màu của video về gần ảnh mẫu.
- Ba kiểu màu: Tự nhiên, Nhẹ nhàng, Đơn sắc. Chỉnh được độ mạnh và tinh chỉnh thêm.
- Xem trước và sau cạnh nhau. Lưu được LUT để dùng ở phần mềm khác.
- Mở được clip HEVC và Insta360.

## Dựng video
![Timeline nhiều kênh với chữ, video và nhạc](hinh/dung-video.png)

- Cắt, ghép, xếp nhiều kênh hình và tiếng, thêm chuyển cảnh.
- Chữ: bấm **T** để thêm, bấm đúp để sửa. Có chữ chạy, chữ nằm sau nhân vật, và nhận file phụ đề .srt.
- Tốc độ: nhanh, chậm, chạy ngược, đứng hình.
- Âm thanh: cân độ to, giảm ồn, tự nhỏ nhạc khi có tiếng nói, bỏ khoảng lặng, đánh vạch theo nhịp nhạc.

![Đặt một khung hình nhỏ lên trên, bo góc và kéo tự do](hinh/khung-hinh.png)

- Kéo, phóng to, xoay, cắt mép và bo góc ngay trên màn hình xem.
- Chọn tỉ lệ khung ngang, dọc hay vuông.

## Hiệu ứng
![Chất phim: quầng sáng, tối góc, hạt phim](hinh/chat-phim.png)

- Chất phim: quầng sáng, tối góc, rung khung, hạt phim, có mẫu 35, 16 và 8 mm.
- Phông xanh, hoà trộn khối, chống rung, lọc đốm trắng.
- Gắn dòng Metadata và Timecode lên hình.
- Bản đồ độ sâu (Depth), cần tải thêm gói trong app.

Hình minh hoạ dùng cảnh tự vẽ.
