---
id: canvas
title: Không gian sáng tạo
description: "Không gian sáng tạo tích hợp sẵn trong dự án ZaiDrama: tạo hình ảnh, video, âm thanh và văn bản theo nút, Project Zai thống nhất, lịch sử phiên bản, cộng tác thời gian thực và chia sẻ chỉ đọc."
sidebar_position: 3
update_docs: engine-b
---

# Không gian sáng tạo {#canvas}

Không gian sáng tạo (Creative Canvas) là một bảng vẽ vô hạn dựa trên nút được tích hợp sẵn trong mọi dự án ZaiDrama. Bạn có thể sắp xếp tư liệu tham chiếu, tạo hình ảnh, video, âm thanh và văn bản trực tiếp trên các nút, nối kết quả đầu ra vào các nút phía sau, hoặc cộng tác cùng Zai ngay trên canvas — dù bạn đang thử nghiệm phong cách hình ảnh, trau chuốt từng cảnh quay độc lập hay xây dựng tài nguyên cho một tác phẩm hoàn chỉnh.

## 1. Canvas và dự án {#canvas-and-projects}

- **Tích hợp sẵn trong mọi dự án**: Mọi dự án đều mở kèm tab **Canvas** ngay trong bàn làm việc, dùng chung tệp nguồn, tài nguyên và ngữ cảnh dự án — không cần xoay xở thêm một canvas độc lập tách rời.
- **Luồng Zai thống nhất**: Bảng Zai trên canvas là cùng một cuộc trò chuyện và phiên chạy Project Zai, giữ trọn ngữ cảnh khi bạn chuyển đổi giữa khung trò chuyện, canvas và dòng thời gian.
- **Quy trình video và tài nguyên thống nhất**: Các nút video trên canvas chạy qua cùng quy trình sản xuất `ClipOrder` như clip trong phim nhiều tập, và mọi hình ảnh hay âm thanh trên canvas đều có thể lưu vào thư viện tài nguyên toàn cục để tái sử dụng giữa các dự án.

## 2. Quản lý, nhập và xuất {#manage-canvases}

Tìm kiếm, chuyển đổi và sắp xếp mọi canvas ngay từ danh sách dự án. Từ thanh trên cùng của canvas, bạn có thể:

- Nhập hoặc xuất gói ZIP của canvas (các tệp ZIP không nhận dạng được định dạng vẫn nhập phần tệp đa phương tiện);
- Theo dõi trạng thái tự động lưu ("Đã lưu / Đang lưu… / Chưa lưu") kèm phát hiện xung đột khi mở nhiều cửa sổ cùng lúc;
- Mở **Lịch sử phiên bản (Version History)** để xem trước, đặt tên, khôi phục hoặc tách nhánh bản chụp nhanh.

## 3. Các nút và kết nối {#nodes}

Thanh công cụ bao gồm:

- **Chọn / Bàn tay (Select / Hand)**: Chọn nút hoặc di chuyển vùng nhìn trên canvas;
- **Thêm nút**: Nút văn bản, hình ảnh, video và âm thanh, có hỗ trợ gom nhóm;
- **Tải tệp lên**: PNG, JPG, WEBP, MP4, WEBM, MP3, WAV (hình ảnh ≤ 20 MB, video ≤ 200 MB, âm thanh ≤ 30 MB);
- **Dùng phương tiện có sẵn**: Chọn từ tệp phương tiện trong dự án hoặc thư viện tài nguyên toàn cục;
- **Mẫu cài sẵn (Presets)**: Bộ nút dựng sẵn chỉ với một cú nhấp như trình viết kịch bản hoặc bảng xoay chiều nhân vật;
- **Cài đặt canvas**: Tỷ lệ khung hình mặc định, độ phân giải, kiểu nền và Xóa canvas (Clear Canvas).

Các đường nối xác định đầu vào từ nút trước sang nút sau: nối một nút hình ảnh vào nút video sẽ đưa hình ảnh đó làm khung hình đầu hoặc tài nguyên tham chiếu. Thanh bên trái cung cấp các tab **Canvas**, **Thư viện tài nguyên (Asset Library)** và **Câu lệnh (Prompts)**.

## 4. Tạo nội dung trên nút {#generate}

Chọn bất kỳ nút nào để mở bảng điều khiển tạo nội dung của nút đó:

| Loại | Điều khiển & Khả năng |
| --- | --- |
| Hình ảnh | Mô hình, độ phân giải, số lượng, tỷ lệ khung hình ("Tự động" khớp với ảnh tham chiếu đầu tiên) và phong cách |
| Video | Văn bản thành video, khung hình đầu, khung hình đầu/cuối và đa tham chiếu (nhiều ảnh tham chiếu, cùng video/âm thanh tham chiếu trên các mô hình hỗ trợ); dùng `@` để gán vai trò tài nguyên; chỉnh độ phân giải, thời lượng và bật/tắt âm thanh theo khả năng của từng mô hình |
| Âm thanh | Tạo thống nhất cho giọng lồng tiếng (TTS), nhạc nền (BGM), hiệu ứng âm thanh (SFX), âm thanh động tác (foley) và bài hát có lời — kèm phát trực tiếp trên nút và chế độ xem lời bài hát toàn màn hình (Audio Lightbox) |
| Văn bản | Hướng dẫn viết tham chiếu đến các nút văn bản hoặc hình ảnh được kết nối |

Sau khi tạo xong, các thao tác nổi trên nút cho phép bạn tiếp tục ngay với **Tạo video (Generate Video)**, **Tạo hình ảnh (Generate Image)**, **Lồng tiếng (Voiceover)** hoặc **Tiếp tục cảnh kế tiếp (Continue Next Shot)**.

Các nút hình ảnh và video cũng tích hợp sẵn công cụ dịch ngược câu lệnh, cắt, tách, nâng cấp độ phân giải, chỉnh sửa vùng chọn (inpainting / mask edit), tạo đa góc nhìn, chụp khung hình video (khung đầu / hiện tại / cuối) và lưu vào thư viện. Các thao tác cắt, tách và nâng cấp độ phân giải chạy cục bộ hoàn toàn miễn phí.

Danh sách mô hình khả dụng phụ thuộc vào danh mục đang mở của nền tảng — xem [Mô hình và Khả năng](./models.md).

## 5. Zai trên canvas {#canvas-zai}

Bảng Zai nổi trên canvas luôn đồng bộ với luồng trò chuyện của dự án:

- **Phạm vi**: Thao tác trên các nút đang chọn nếu có vùng chọn, hoặc trên toàn bộ canvas nếu không chọn nút nào;
- **Nhận thức đa phương thức**: Quan sát được các nút hình ảnh, video, âm thanh cũng như tài liệu của dự án;
- **Tìm kiếm web**: Tìm thông tin thời gian thực khi cần và trích dẫn nguồn tham khảo;
- **Ghi chú (Memo)**: Một ghi chú cố định ở đầu bảng được đọc trong mỗi lượt, cả bạn và Zai đều có thể chỉnh sửa;
- **Hoàn tác lượt (Undo turn)**: Đảo ngược toàn bộ thay đổi cấu trúc canvas mà Zai thực hiện trong một lượt chỉ với một cú nhấp.

### 5.1 Xác nhận tạo nội dung {#approval}

Bất cứ khi nào Zai kích hoạt lượt tạo có tính phí cần phê duyệt, một thẻ xác nhận sẽ hiển thị chi phí USD ước tính và các tham số trước khi trừ tiền (kèm nút **Nạp tiền (Top Up)** trực tiếp nếu số dư thấp). Bạn có thể quản lý ngưỡng phê duyệt tại **Cài đặt → Quyền thực thi (Settings → Execution Permissions)**:

- **Luôn hỏi (Always ask)**: Yêu cầu xác nhận trước mọi thao tác có tính phí hoặc nhạy cảm.
- **Tự động (mặc định)**: Khi số dư đủ, các lượt tạo hình ảnh/âm thanh nhỏ tối đa $0.50 và video đơn tối đa $0.10 trong cửa sổ luân phiên 24 giờ sẽ tự động chạy; các tác vụ lớn hơn, chạy hàng loạt, thử lại, ghi đè mô hình đã khóa và mô hình không giới hạn chưa được phê duyệt vẫn hỏi trước.
- **Tốc độ tối đa (Full speed)**: Tự động chạy tạo hình ảnh, video và âm thanh trong hạn mức ngân sách luân phiên 24 giờ do bạn tùy chỉnh; các tác vụ vượt hạn mức hoặc thao tác nhạy cảm vẫn yêu cầu xác nhận.
- Các hành động không thể hoàn tác (xóa nút, xóa toàn bộ canvas) luôn yêu cầu xác nhận. Việc bạn tự nhấp nút tạo thủ công trên từng nút không bị giới hạn bởi các mức quyền của trợ lý.

## 6. Lịch sử phiên bản {#history}

Mở **Lịch sử phiên bản (Version History)** trên thanh trên cùng để xem trước, đặt tên hoặc khôi phục các bản chụp nhanh:

- Bản chụp nhanh được lưu tự động trong quá trình chỉnh sửa và trước khi xóa, khôi phục hoặc khi Zai chỉnh sửa;
- Các bản chụp nhanh đã đặt tên được lưu giữ vĩnh viễn;
- Có thể khôi phục trực tiếp tại chỗ hoặc lưu thành một bản sao canvas mới.

## 7. Cộng tác, không gian nhóm và chia sẻ {#share}

Không gian sáng tạo hỗ trợ cả **cộng tác nhiều người thời gian thực** lẫn **chia sẻ công khai chỉ đọc** với phân quyền tách biệt:

- **Cộng tác trực tiếp & bình luận theo khung hình**: Nhiều cộng tác viên cùng chỉnh sửa nút và đường nối theo thời gian thực và để lại bình luận ghim hoặc bình luận chuẩn đến từng khung hình; mỗi cộng tác viên vẫn giữ ngữ cảnh trò chuyện Zai cá nhân tách biệt.
- **Không gian nhóm & ví dùng chung**: Tổ chức các canvas của nhóm trong Không gian nhóm (Team Workspace) với tùy chọn **Ví dùng chung của nhóm (Team Shared Wallet)** và hạn mức chi tiêu cho từng thành viên (hoặc thanh toán từ ví cá nhân).
- **Lời mời theo vai trò & dùng một lần**: Tạo liên kết mời người chỉnh sửa/người xem hoặc liên kết mời chỉ dùng một lần.
- **Liên kết công khai chỉ đọc**: Tạo liên kết chỉ xem trong mục **Chia sẻ (Share)** không yêu cầu đăng nhập và có thể thu hồi bất cứ lúc nào.
