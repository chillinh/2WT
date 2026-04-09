# 2WT

**2WT** là viết tắt của **Two-Way Translation**.

2WT là một sản phẩm dịch hội thoại realtime đa ngôn ngữ, hướng tới trải nghiệm giao tiếp nhanh, gọn và thực tế.

Bản public hiện tại là **Android**.
Phiên bản **iOS sẽ được bổ sung sau**.

English version: xem [README.md](./README.md)

## 2WT làm được gì

- Dịch hội thoại realtime cho các tình huống giao tiếp hằng ngày
- Hỗ trợ đa ngôn ngữ đầu vào và đa ngôn ngữ đầu ra
- Chọn linh hoạt ngôn ngữ nguồn và ngôn ngữ đích
- Trên Android hiện tại có bong bóng nổi để truy cập nhanh
- Chuyển nhanh giữa các provider dịch
- Có quick settings cho hiển thị và hành vi dịch

## Nhấn mạnh về đa ngôn ngữ

2WT không bị giới hạn ở một cặp ngôn ngữ cố định.

- Đầu vào có thể là nhiều ngôn ngữ khác nhau tùy cuộc hội thoại
- Đầu ra cũng có thể chọn linh hoạt theo nhu cầu
- Vì vậy app phù hợp cho nhiều hướng dịch khác nhau, không chỉ một cặp ngôn ngữ

Nói ngắn gọn: **đa ngôn ngữ đầu vào, đa ngôn ngữ đầu ra**.

## Nền tảng

- **Android**: đã có bản public
- **iOS**: sẽ bổ sung trong các bản sau

## Provider hiện có

- **Gemini Live**: phù hợp hơn cho ngữ cảnh dài và xử lý turn thông minh
- **Soniox**: phù hợp hơn cho phản hồi realtime độ trễ thấp

## Ảnh chụp màn hình

![Demo 1](<SCREENSHOT&VIDEO/2WT_IMAGE_DEMO (1).jpg>)
![Demo 2](<SCREENSHOT&VIDEO/2WT_IMAGE_DEMO (2).jpg>)
![Demo 3](<SCREENSHOT&VIDEO/2WT_IMAGE_DEMO (3).jpg>)
![Demo 4](<SCREENSHOT&VIDEO/2WT_IMAGE_DEMO (4).jpg>)

Bạn có thể bổ sung thêm GIF/video demo sau vào thư mục [`SCREENSHOT&VIDEO/`](./SCREENSHOT&VIDEO/).

## APK

File APK sẽ không được lưu trực tiếp trong repository này.

Các bản Android sẽ được upload sau qua **GitHub Releases**.
Xem [`RELEASE_UPLOAD_GUIDE.md`](./RELEASE_UPLOAD_GUIDE.md).

## Trọng tâm hiện tại

Bản Android hiện tại đã có:

- giao diện overlay nổi
- dịch realtime từ micro
- chuyển provider
- quick settings cho ngôn ngữ và hiển thị

Bước tiếp theo đang tập trung vào:

- playback capture
- trải nghiệm hai chiều mượt hơn
- tối ưu cách chia đoạn realtime
- mở rộng sang iOS trong tương lai

## Ghi chú ngắn để lấy API Soniox

Nếu muốn dùng **Soniox**:

1. Tạo tài khoản hoặc đăng nhập Soniox.
2. Tạo API key trong dashboard của Soniox.
3. Trong app, chọn provider là **Soniox**.
4. Dán key vào phần **API Configuration**.
5. Bấm **Test** rồi **Save**.

## Mô tả repo gợi ý

`Công cụ dịch hội thoại realtime đa ngôn ngữ, hiện bắt đầu trên Android và sẽ có thêm iOS sau.`
