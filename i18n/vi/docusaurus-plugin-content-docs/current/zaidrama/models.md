---
id: models
title: Mô hình và Khả năng trong ZaiDrama
description: "Cách ZaiDrama định tuyến mô hình theo mục đích sử dụng cho hình ảnh, video, âm thanh và văn bản, cùng ranh giới khả năng, mô hình không giới hạn tùy chọn và xử lý sự cố."
sidebar_position: 4
update_docs: engine-b
---

# Mô hình và Khả năng trong ZaiDrama {#providers}

Trang này giải thích cách ZaiDrama chọn mô hình theo mục đích sử dụng, cơ chế ranh giới khả năng và cách xử lý khi gặp sự cố trong quá trình tạo nội dung. Để gọi trực tiếp các mô hình của nền tảng từ mã nguồn của bạn, xem [Bắt đầu nhanh với API](../api/quickstart.md).

Bạn không cần khóa API của bên thứ ba để sáng tạo trong ZaiDrama. Nền tảng định tuyến mọi lệnh gọi theo **mục đích sử dụng** và cho phép bạn chọn từ các ứng viên đang mở trong cài đặt dự án và bảng tạo trên canvas.

## 1. Mục đích sử dụng mô hình {#model-usages}

Mỗi lệnh gọi mô hình đều thuộc một mục đích sử dụng xác định:

| Danh mục | Mục đích sử dụng | Tác vụ điển hình |
| --- | --- | --- |
| Văn bản | Đơn giản / Phức tạp (`text.simple` / `text.complex`) | Phân tích nguồn, ghi chú sản xuất, soạn thảo theo tập, viết trên canvas |
| Văn bản | Trợ lý dự án & canvas (`text.project_agent`) | Hội thoại Zai thống nhất và điều phối công cụ xuyên suốt dự án và canvas |
| Văn bản | Kiểm tra & Đánh giá đa phương thức (`text.canvas_view` / `text.vision_review`) | Quan sát các nút hình ảnh, video, âm thanh hoặc rà soát kết quả đầu ra |
| Văn bản | Tìm kiếm web & hình ảnh (`text.web_search` / `text.image_search`) | Thu thập tư liệu tham khảo thời gian thực |
| Hình ảnh | Văn bản thành hình ảnh (`image.t2i`) | Bảng tham chiếu nhân vật, bối cảnh, đạo cụ, khung hình đầu từ văn bản |
| Hình ảnh | Hình ảnh thành hình ảnh (`image.i2i`) | Tạo theo tham chiếu, biến thể trang phục, đa góc nhìn, chỉnh sửa vùng chọn (inpainting) |
| Video | Video dẫn hướng khung hình (`video.i2v`) | Video tạo từ khung hình đầu (hoặc khung hình đầu/cuối) |
| Video | Video đa tham chiếu (`video.r2v`) | Video tạo từ ảnh tham chiếu nhân vật, bối cảnh và đạo cụ/sản phẩm |
| Âm thanh | Lời dẫn (`audio.narration`) | Tổng hợp giọng lồng tiếng TTS và mẫu giọng nhân vật |
| Âm thanh | Nhạc nền / SFX / Foley (`audio.bgm` / `audio.sfx` / `audio.foley`) | Nhạc nền, bài hát có lời, hiệu ứng âm thanh môi trường và âm thanh động tác (foley) |

Khi bật mặc định, nền tảng tự động chọn một mô hình khả dụng đáp ứng đủ các ràng buộc của yêu cầu.

## 2. Nơi bạn có thể chọn mô hình {#user-model-selection}

| Vị trí | Tùy chọn có thể cấu hình |
| --- | --- |
| Cài đặt dự án → Mô hình & Tham số (Project Settings → Models & Parameters) | Mô hình mặc định cho hình ảnh, video và lời dẫn, độ phân giải, tỷ lệ khung hình, giọng đọc và tốc độ |
| Không gian sáng tạo → Bảng tạo nút (Creative Canvas → Node Generation Panel) | Mô hình và tham số cụ thể cho lượt tạo hình ảnh, video hoặc âm thanh hiện tại |
| Tùy chọn tạo mặc định của tài khoản (Account Generation Preferences) | Mô hình phương tiện mặc định và quyền thực thi cho các dự án và canvas mới |

- Danh sách thả xuống chỉ hiển thị các mô hình hiện đang khả dụng cho mục đích sử dụng tương ứng.
- Nếu mô hình bạn chọn tạm thời không khả dụng, giao diện sẽ thông báo rõ ràng để bạn chuyển về tuyến mặc định hoặc chọn một ứng viên khác.
- Mô hình trò chuyện và các mô hình phân tích nội bộ của Zai do nền tảng quản lý.

## 3. Ranh giới khả năng {#capability-boundaries}

Khả năng được khai báo theo từng mô hình cụ thể thay vì suy đoán theo nhà cung cấp. Các điều khiển hiển thị trên bảng tạo luôn phản ánh đúng khả năng thực tế của mô hình đó:

- **Hình ảnh**: Văn bản thành hình ảnh, hình ảnh thành hình ảnh (tham chiếu & inpainting), độ phân giải hỗ trợ, tỷ lệ khung hình và nền trong suốt;
- **Video**: Văn bản thành video, khung hình đầu, khung hình cuối, nhiều ảnh tham chiếu (giới hạn tùy từng mô hình), video/âm thanh tham chiếu, thời lượng, độ phân giải và tỷ lệ khung hình hỗ trợ;
- **Bản âm thanh video**: Một số mô hình cho bật/tắt âm thanh, một số luôn tạo âm thanh và một số chỉ tạo video không tiếng;
- **Âm thanh**: Giọng lồng tiếng TTS (giọng đọc và tốc độ), BGM, SFX, foley và bài hát có lời.

Các yêu cầu vượt quá khả năng đã khai báo của mô hình (chẳng hạn truyền khung hình cuối cho mô hình không hỗ trợ khung hình cuối, hoặc vượt quá giới hạn câu lệnh) sẽ báo lỗi ngay trước khi tính phí — không bao giờ âm thầm hạ cấp hay cắt xén.

## 4. Mô hình không giới hạn tùy chọn và chính sách nội dung {#uncensored-models}

Các mô hình tiêu chuẩn được dùng theo mặc định. Tài khoản người lớn từ 18 tuổi trở lên đã xác minh và đủ điều kiện có thể liên hệ hỗ trợ trực tuyến để kích hoạt **Mô hình hình ảnh và video không giới hạn (Uncensored)**, sau đó chọn chính sách riêng cho từng dự án hoặc từng canvas:

| Chính sách | Nhãn giao diện | Hành vi |
| --- | --- | --- |
| `off` | Tiêu chuẩn (Standard) | Chỉ sử dụng các mô hình tiêu chuẩn (mặc định) |
| `on_demand` | Theo nhu cầu (On demand) | Dùng mô hình tiêu chuẩn trước; chỉ chuyển sang mô hình không giới hạn khi cần thiết |
| `prefer_uncensored` | Luôn ưu tiên (Always) | Ưu tiên các mô hình hình ảnh và video không giới hạn |

Mọi lượt tạo có tính phí ở bất kỳ chính sách nào vẫn luôn hiển thị báo giá trước và lời nhắc xác nhận trước khi thực thi.

## 5. Số dư và thanh toán {#credits-and-usage}

Số dư khả dụng và sổ chi tiết giao dịch nằm trong mục **Thanh toán & Số dư (Billing & Balance)** ở menu tài khoản. Mỗi lượt tạo được tính bằng USD theo công thức `đơn giá × mức sử dụng` chính xác đến $0.0001 (tối thiểu $0.0001).

Nếu gặp vấn đề về số dư thấp hoặc thắc mắc thanh toán, hãy ghi lại tên dự án và mốc thời gian rồi liên hệ hỗ trợ qua **Trợ giúp & Phản hồi (Help & Feedback)** thay vì bấm thử lại liên tục.

## 6. Xử lý sự cố {#troubleshooting}

### Phía người dùng {#user-troubleshooting}

- **Thiếu mô hình trong danh sách thả xuống**: Mô hình không được mở cho mục đích sử dụng đó hoặc đang tạm thời không khả dụng;
- **Mô hình đã chọn không khả dụng**: Chuyển lại về tuyến mặc định của nền tảng hoặc chọn một mô hình khả dụng khác;
- **Tạo nội dung thất bại**: Kiểm tra lý do lỗi trong biên nhận trò chuyện hoặc dòng thời gian clip và chỉ quay lại riêng clip bị ảnh hưởng;
- **Hàng đợi chờ lâu**: Tác vụ được lập lịch bất đồng bộ — tránh gửi trùng lặp;
- **Số dư không đủ**: Nạp thêm tại **Thanh toán & Số dư (Billing & Balance)** hoặc trực tiếp từ thẻ xác nhận.
