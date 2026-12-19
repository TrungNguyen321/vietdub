# VietDub

Dịch trực tiếp video nước ngoài (YouTube, Douyin, phim...) sang tiếng Việt: hiện phụ đề và đọc bằng giọng Việt ngay khi video đang chạy. Chạy trên Windows 10/11.

## Tải về

**[Tải VietDub-Setup.exe (bản mới nhất)](https://github.com/TrungNguyen321/vietdub/releases/latest/download/VietDub-stable-Setup.exe)**

Chạy tệp là cài xong, có lối tắt ngoài Desktop. Lần mở đầu app tự tải các mô hình nghe và giọng đọc (khoảng 800 MB) và hỏi chọn cách dịch (mô hình trên máy hoặc khoá API).

## Cập nhật

Cài đặt > Hệ thống > **Kiểm tra cập nhật**. Bản mới chỉ tải phần thay đổi; cài đặt và mô hình được giữ nguyên.

## Tính năng

- Nghe âm thanh của mọi app trên máy (trừ chính VietDub), nhận dạng tiếng Trung, Anh, Nhật, Hàn, Quảng Đông
- Dịch nhanh từng cụm khi người nói chưa dứt câu (tiếng Trung, Anh nghe từng chữ)
- Giọng đọc tiếng Việt VieNeu: 11 giọng nam nữ, Bắc Nam; mặc định giọng nam Minh Quân
- Tự hạ tiếng video khi đang đọc, tự bỏ câu cũ khi video dừng
- Khung phụ đề nổi: chữ to nhỏ theo khung, chọn chỉ hiện bản dịch hoặc chỉ câu gốc

## Nguồn gốc

VietDub dựa trên [LiveTranslate](https://github.com/TheDeathDragon/LiveTranslate) của TheDeathDragon (giấy phép MIT). Giọng đọc dùng [VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) (Apache-2.0); nhận dạng giọng nói dùng [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache-2.0).
