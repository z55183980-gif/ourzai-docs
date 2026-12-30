---
id: canvas
title: "Không gian sáng tạo"
description: "Không gian sáng tạo ZaiDrama: khung độc lập và khung dự án, tạo nội dung trên các nút, Zai trên khung, cộng tác nhiều người thời gian thực, không gian nhóm và chia sẻ."
sidebar_position: 3
update_docs: engine-b
---

# Không gian sáng tạo {#canvas}

Không gian sáng tạo là một khung vẽ vô hạn, nơi bạn có thể tự do sắp xếp ý tưởng, tài liệu tham khảo và kết quả đã tạo. Bạn có thể tạo hình ảnh, video, văn bản và giọng nói trực tiếp trên các nút, đưa một hình ảnh vào nút tiếp theo để xử lý thêm, hoặc nhờ Zai trên khung chỉnh sửa hình ảnh và làm video cho bạn. Khung này rất phù hợp để thử nghiệm phong cách, làm concept art, trau chuốt một cảnh quay đơn lẻ, hoặc làm một video ngắn không cần kịch bản đầy đủ.

## 1. Mối liên hệ giữa khung và dự án {#canvas-and-projects}

- **Hỗ trợ cả khung độc lập lẫn khung gắn với dự án**: bạn có thể tạo các khung độc lập không thuộc dự án nào để thử nghiệm phong cách hoặc làm video ngắn riêng lẻ, hoặc mở khung gắn với dự án trong tab "Canvas" của bàn làm việc dự án để cộng tác cùng tài nguyên và tài liệu của dự án.
- Khung không thay thế quy trình sản xuất theo kịch bản và lô: khung tập trung vào việc sắp xếp nút tự do để lên ý tưởng, kiểm chứng concept, trau chuốt từng cảnh quay hoặc tạo video ngắn độc lập.
- Hai nơi này kết nối qua **Thư viện Tài nguyên toàn cục**: hình ảnh trên khung có thể được gửi bằng "Lưu vào thư viện tài nguyên", và dự án có thể dùng lại chúng bằng "Từ Thư viện" trên trang Thiết lập / Thư viện Tài nguyên của dự án; tab "Tài nguyên" trong thanh bên của khung cũng có thể đặt nội dung từ Thư viện Tài nguyên lên khung.

Hãy dùng dự án khi bạn cần quay một câu chuyện hoàn chỉnh dưới dạng phim ngắn nhiều tập; hãy dùng khung khi bạn muốn thử nghiệm hình ảnh một cách tự do trước, hoặc chỉ làm một vài video độc lập.

## 2. Tạo và quản lý khung {#manage-canvases}

Nhấp vào "Khung sáng tạo" ở thanh bên để mở danh sách khung. Lần đầu bạn vào mà chưa có khung nào, một khung trống sẽ mở trực tiếp.

Danh sách được nhóm thành "Hôm nay / 7 ngày qua / Trước đó", và mỗi thẻ hiển thị nội dung trên khung. Trong danh sách bạn có thể:

- Tìm kiếm tên hoặc nội dung khung từ thanh trên cùng;
- Tạo "Khung mới", hoặc "Nhân bản" một khung hiện có;
- "Nhập" một tệp zip khung, hoặc "Xuất" khung dưới dạng zip (khi gói nhập không được nhận dạng, chỉ phần media của nó được nhập);
- "Chọn" nhiều khung để xuất hoặc xóa hàng loạt;
- Đổi tên và xóa khung.

Khung được đặt tên tự động theo nội dung: lần đầu văn bản xuất hiện trên khung, khung được đặt tên theo nút đầu tiên, và sau khi Zai tạo ra thứ gì đó trên khung, khung được đặt tên theo yêu cầu của lượt đó. Tên bạn đã tự đổi sẽ không bao giờ bị ghi đè. Một khung trống mà bạn đóng lại mà không làm gì sẽ tự động bị loại bỏ và không còn trong danh sách.

Mỗi khung mở trong một tab trình duyệt mới. Khung được lưu tự động và thanh trên cùng hiển thị "Đã lưu / Đang lưu… / Chưa lưu"; nếu cùng một khung được chỉnh sửa ở hai cửa sổ cùng lúc và các chỉnh sửa xung đột, bạn sẽ nhận được cảnh báo "Xung đột với các thay đổi trong cửa sổ khác".

## 3. Nút và kết nối {#nodes}

Thanh công cụ cung cấp:

- **Chọn / Bàn tay**: chọn nút hoặc di chuyển khung;
- **Thêm nút**: Văn bản, Hình ảnh, Video, Âm thanh; nhiều nút có thể được đặt trong một Nhóm;
- **Tải tệp lên**: PNG, JPG, WEBP, MP4, WEBM, MP3, WAV; hình ảnh tối đa 20MB, video tối đa 200MB, âm thanh tối đa 30MB;
- **Dùng tài nguyên có sẵn**: chọn từ tài liệu bạn đã tải lên hoặc tạo ra trước đây;
- **Mẫu cài sẵn**: ví dụ "Người viết kịch bản" và "Xoay chiều nhân vật", giúp bày sẵn một bộ nút thường dùng trong một lần;
- **Cài đặt khung**: tỷ lệ khung hình mặc định, độ phân giải hình ảnh mặc định, kiểu nền, và "Xóa khung".

Kết nối giữa các nút thể hiện mối quan hệ đầu vào: nối một nút hình ảnh vào một nút video, và nó trở thành khung hình đầu tiên hoặc hình tham chiếu của video.

Thanh bên có ba tab: "Khung", "Tài nguyên", và "Lệnh nhắc". "Lệnh nhắc" chứa các bộ sưu tập công khai và thư viện lệnh nhắc "Của tôi" của bạn.

## 4. Tạo nội dung trên nút {#generate}

Chọn một nút để mở bảng tạo nội dung của nút đó:

| Tạo | Cài đặt |
| --- | --- |
| Tạo hình ảnh | Mô hình, độ phân giải, số lượng hình ảnh, tỷ lệ khung hình, phong cách; khi tỷ lệ khung hình đặt là "Tự động", tỷ lệ gần nhất với hình tham chiếu đầu tiên sẽ được dùng |
| Tạo video | Hỗ trợ văn bản thành video, khung đầu, khung đầu & cuối và chế độ tham chiếu (nhiều ảnh tham chiếu, cùng video và âm thanh tham chiếu trên các mô hình hỗ trợ); một ảnh đầu vào có thể dùng làm khung mở đầu hoặc tài nguyên tham chiếu, gắn vai trò bằng `@`; tỷ lệ khung đầu tùy theo từng mô hình (đi theo khung đầu hoặc cắt theo tỷ lệ đã chọn); chỉnh độ phân giải, thời lượng và âm thanh khi mô hình hỗ trợ |
| Viết văn bản | Nội dung cần viết |
| Giọng nói | Giọng, tốc độ |

Khi quá trình tạo hoàn tất, các thao tác nhanh trên nút cho phép bạn tiếp tục với "Tạo video", "Tạo hình ảnh", "Lồng tiếng (Voiceover)", hoặc "Cảnh tiếp theo".

Các nút hình ảnh cũng cung cấp các công cụ như mô tả thành lệnh nhắc, cắt, tách, nâng cấp độ phân giải, inpaint, góc nhìn mới, lấy khung hình đầu / hiện tại / cuối của video, và lưu vào thư viện tài nguyên. Trong số đó, cắt, tách và nâng cấp chạy trong trình duyệt và miễn phí.

Các mô hình tạo có thể chọn đến từ các ứng viên mà nền tảng đã mở cho từng mục đích; xem [Mô hình và Khả năng](./models.md).

## 5. Zai trên khung {#canvas-zai}

Cửa sổ Zai ở góc dưới bên phải của khung có thể được kéo và đổi kích thước; nhấp đúp vào nó để đưa về góc dưới bên phải. Zai có thể nhìn thấy khung này và cũng có thể chỉnh sửa nó cho bạn:

- **Phạm vi**: khi có nút được chọn, Zai chỉ làm việc trên "N nút đã chọn"; nếu không, Zai làm việc trên "Toàn bộ khung";
- **Xem tài liệu**: Zai có thể xem hình ảnh, video và âm thanh trong các nút;
- **Tìm kiếm web**: Zai tìm kiếm trên web khi cần, và những gì truy xuất được chỉ dùng làm tài liệu tham khảo;
- **Ghi chú**: Zai đọc ghi chú ở đầu bảng vào mỗi lượt, và cả bạn lẫn Zai đều có thể chỉnh sửa nó; các mặc định của khung như tỷ lệ khung hình, phong cách và độ phân giải tự động được mang sang khung mới, nên không cần viết chúng vào ghi chú;
- **Hoàn tác lượt này**: chỉ với một cú nhấp, hoàn tác toàn bộ thay đổi của Zai trên khung trong lượt này.

Zai trên khung không mặc định rằng bạn đang làm phim ngắn; viết truyện, làm áp phích, tạo hình ảnh sản phẩm đều hoạt động. Mô hình trò chuyện mà Zai dùng do nền tảng cấu hình.

### 5.1 Xác nhận trước khi tạo {#approval}

Khi Zai thực hiện lượt tạo có phí cần xác nhận, nó ghim một thẻ chờ xác nhận ở phía dưới nêu chi phí ước tính (USD) và tham số; không có tác vụ nào chạy hay trừ phí cho tới khi bạn bấm Xác nhận. Khi số dư thấp, thẻ cung cấp trực tiếp nút "Nạp tiền" và tự động làm mới số dư sau khi thanh toán. Nhấp "Xem trên khung" để xem trước các nút sẽ thay đổi. Quy tắc phê duyệt được cấu hình trong "Cài đặt → Quyền thực thi":

- **Xem xét**: yêu cầu xác nhận trước mỗi lần tạo có phí và thao tác nhạy cảm.
- **Tự động (mặc định)**: khi số dư đủ, các tác vụ ảnh/âm thanh nhỏ đến $0,50 và video đơn đến $0,10 trong cửa sổ luân phiên 24 giờ sẽ tự động chạy; các tác vụ vượt hạn mức, chạy theo lô, tạo lại trong cùng lượt, ghi đè mô hình người dùng đã khóa và mô hình không giới hạn chưa được cấp phép vẫn cần bấm thẻ xác nhận.
- **Turbo**: tự động tạo ảnh, video và âm thanh trong hạn mức ngân sách luân phiên 24 giờ tùy chỉnh; các tác vụ vượt hạn mức hoặc nhạy cảm vẫn cần xác nhận.
- Các hành động không thể hoàn tác như xóa nút hoặc xóa khung luôn yêu cầu xác nhận (thao tác bấm tạo thủ công trực tiếp trên nút khung không bị ràng buộc bởi mức quyền của agent).

## 6. Lịch sử {#history}

"Lịch sử" trên thanh trên cùng cho phép bạn xem trước, đặt tên hoặc khôi phục các bản chụp của khung:

- Nền tảng tự động giữ các phiên bản định kỳ trong khi bạn chỉnh sửa; nó cũng giữ một phiên bản trước khi nội dung bị xóa, trước khi một phiên bản được khôi phục, và trước khi Zai sửa đổi khung;
- Các phiên bản bạn tạo bằng "Lưu phiên bản" và đặt tên không bị tự động dọn dẹp;
- Bạn có thể "Khôi phục phiên bản này", hoặc "Lưu thành khung mới".

## 7. Cộng tác, không gian nhóm và chia sẻ {#share}

Không gian sáng tạo hỗ trợ đồng thời **cộng tác nhiều người thời gian thực** và **chia sẻ công khai chỉ đọc** với các quyền kiểm soát tách biệt:

- **Cộng tác thời gian thực và bình luận theo khung hình**: nhiều cộng tác viên có thể cùng lúc chỉnh sửa nút và kết nối theo thời gian thực, đồng thời để lại bình luận nhận xét trên khung hình hoặc nút.
- **Không gian nhóm và Ví dùng chung của nhóm**: quản lý tập trung các khung dùng chung trong không gian nhóm, với tùy chọn **Ví dùng chung của nhóm** và **hạn mức chi tiêu** cho từng thành viên (hoặc để từng thành viên thanh toán bằng ví cá nhân). Các cuộc trò chuyện cá nhân với Zai vẫn giữ riêng tư.
- **Liên kết cộng tác theo vai trò và lời mời dùng một lần**: mời cộng tác viên bằng liên kết theo vai trò (người chỉnh sửa hoặc người xem) hoặc lời mời dùng một lần để kiểm soát truy cập chặt chẽ hơn.
- **Liên kết công khai chỉ đọc**: tạo riêng một **Liên kết chỉ đọc** từ nút "Chia sẻ" trên thanh trên cùng để bất kỳ ai có liên kết đều có thể xem khung mà không cần đăng nhập và không thể chỉnh sửa. Bạn có thể "Thu hồi liên kết" bất cứ lúc nào và liên kết sẽ hết hiệu lực ngay lập tức.
