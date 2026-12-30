---
id: getting-started
title: Hướng dẫn bắt đầu với ZaiDrama
description: "Đi từ một câu lệnh hoặc kịch bản đến video hoàn chỉnh trong ZaiDrama: bản tóm tắt sáng tạo, tài nguyên dùng chung, ClipOrder, báo giá trước, quay lại cục bộ và xuất Cut."
sidebar_position: 1
update_docs: engine-a
---

# Hướng dẫn bắt đầu với ZaiDrama {#getting-started}

Hướng dẫn này đưa bạn qua toàn bộ quá trình tạo video đầu tiên trong ZaiDrama (<https://zaidrama.com>): bắt đầu từ một câu lệnh, ảnh tham chiếu hoặc tiểu thuyết/kịch bản, định hình kế hoạch cùng Zai, phê duyệt báo giá USD thực tế và xuất ra tệp MP4 hoàn chỉnh hoặc gói dự án Jianying có thể chỉnh sửa. Đăng nhập ngay trên web hoặc ứng dụng gốc — không cần khóa API bên thứ ba.

## Những gì bạn sẽ thực hiện {#what-you-will-build}

1. Đăng nhập bằng tài khoản nền tảng hợp nhất của bạn;
2. Bắt đầu dự án từ một câu lệnh, ảnh tham chiếu hoặc tệp tiểu thuyết/kịch bản;
3. Tổ chức bản tóm tắt sáng tạo, tài nguyên dùng chung và các `ClipOrder` cùng Zai — hoặc sáng tạo trực tiếp trên canvas tích hợp sẵn trong dự án;
4. Xem lại báo giá USD trực tiếp và khởi chạy sản xuất;
5. Theo dõi tiến độ, so sánh các phiên bản take và chạy quay lại cục bộ;
6. Xuất tệp MP4, phụ đề hoặc gói dự án Jianying có thể chỉnh sửa từ danh sách dựng `Cut`.

## Thời gian và chi phí {#time-and-cost}

- Trò chuyện với Zai và tạo hình ảnh, video, âm thanh đều trừ chung từ một số dư USD trả phí theo mức dùng (tạo dự án miễn phí). Các bước lập kế hoạch và phân tích nguồn chạy trực tiếp; mọi lượt tạo phương tiện có tính phí đều hiển thị báo giá trước khi trừ tiền.
- Thời gian tạo phụ thuộc vào số lượng clip, mô hình bạn chọn và tải hàng đợi.
- Kiểm tra số dư khả dụng, khoản đang tạm giữ và chi tiết từng khoản phí trong mục **Thanh toán & Số dư (Billing & Balance)** ở menu tài khoản.
- Với lần chạy đầu tiên, hãy bắt đầu ở quy mô nhỏ (ví dụ: "quay hai clip đầu tiên" hoặc "tạo bảng nhân vật trước") trước khi mở rộng.

## 1. Đăng ký và đăng nhập {#create-account}

### 1.1 Đăng nhập hoặc tạo tài khoản {#sign-in}

Nhấp **Start Creating** hoặc **Sign in / Sign up** trên trang đích:

- **Đăng nhập**: Dùng email/tên người dùng và mật khẩu, hoặc OAuth bên thứ ba.
- **Đăng ký**: Xác minh email trên trang tạo tài khoản (mật khẩu phải dài ít nhất 6 ký tự, gồm cả chữ cái và số).
- **Quên mật khẩu**: Đặt lại bằng mã xác minh email ngay trong hộp thoại đăng nhập.
- **Từ ourzai.com**: Nhấp **Creative Studio** để vào thẳng khi bạn đã đăng nhập sẵn.

ZaiDrama dùng chung một tài khoản duy nhất với nền tảng ZAI. Xem [Tài khoản, Số dư & Hỗ trợ](../platform/account.md).

### 1.2 Menu tài khoản {#account-services}

Menu tài khoản ở góc dưới bên trái thanh bên cung cấp:

| Mục | Mục đích |
| --- | --- |
| Thanh toán & Số dư (Billing & Balance) | Xem số dư USD khả dụng, khoản tạm giữ, lịch sử giao dịch và nạp tiền |
| Phần thưởng (Rewards) | Điểm danh hằng ngày và phần thưởng giới thiệu |
| Giao diện Sáng / Tối | Chuyển đổi chế độ hiển thị |
| Ngôn ngữ (Language) | Chuyển ngôn ngữ giao diện (8 ngôn ngữ tích hợp sẵn) |
| Cài đặt (Settings) | Hồ sơ, quản lý bộ nhớ, tùy chọn chung & cập nhật ứng dụng máy tính, quyền thực thi, mã truy cập cá nhân (cho MCP) và hướng dẫn bắt đầu |

Bạn có thể nạp tiền từ menu tài khoản ở bất kỳ trang nào, hoặc bấm trực tiếp từ thẻ xác nhận khi số dư thấp. Khi cần hỗ trợ, hãy dùng **Trợ giúp & Phản hồi (Help & Feedback)** để liên hệ đội ngũ hỗ trợ.

## 2. Bắt đầu từ trang chủ {#start-conversation}

### 2.1 Mô tả điều bạn muốn làm {#creative-intent}

Nhập mục tiêu trực tiếp vào ô nhập trên trang chủ, hoặc chọn một gợi ý nhanh:

- Một ý tưởng câu chuyện hoặc yêu cầu quảng cáo;
- Một đoạn trích tiểu thuyết, kịch bản, dàn ý hoặc thông tin sản phẩm;
- Tùy chọn về phong cách, thời lượng, tỷ lệ khung hình, khán giả hoặc âm thanh.

### 2.2 Đính kèm tư liệu nguồn {#source-intake}

Đính kèm tệp qua nút đính kèm, kéo thả hoặc dán trực tiếp:

- **Hình ảnh**: PNG, JPG, WebP (tối đa 5 MB mỗi ảnh, tối đa 5 ảnh mỗi tin nhắn) để tham chiếu nhân vật, bối cảnh hoặc sản phẩm.
- **Tệp tiểu thuyết / kịch bản**: `.txt`, `.md`, `.docx`, `.epub`, `.pdf` (tối đa 50 MB mỗi tệp, tối đa 5 tệp mỗi tin nhắn), được lưu làm tệp nguồn của dự án.
- **Văn bản dán dài**: Dán đoạn văn dài (khoảng 800+ ký tự hoặc 16+ dòng) sẽ tự thu gọn thành thẻ văn bản nguồn; nhấp **Chỉnh sửa trực tiếp (Edit inline)** nếu bạn muốn sửa ngay trong khung tin nhắn.

Mỗi tin nhắn hỗ trợ tối đa 20.000 ký tự; với bản thảo dài hơn, hãy đính kèm dưới dạng tệp. Tệp PDF quét ảnh cần chạy OCR trước, và tệp `.doc` cũ nên chuyển sang `.docx`.

### 2.3 Tin nhắn đầu tiên tạo ra dự án {#create-project}

Gửi tin nhắn đầu tiên sẽ lập tức tạo dự án và mở không gian làm việc của dự án đó. Một cuộc trò chuyện Zai xuyên suốt sẽ đồng hành cùng dự án từ khâu lập kế hoạch đến khi xuất tệp, và Zai sẽ tự động đặt tên dự án sau khi đọc nội dung đầu vào của bạn.

## 3. Bên trong không gian làm việc của dự án {#project-workspace}

Trang dự án gồm hai khung phối hợp nhịp nhàng:

- **Bên trái: Cuộc trò chuyện với Zai** — nơi bạn đưa chỉ đạo, trả lời thẻ câu hỏi, duyệt báo giá và yêu cầu quay lại. Mọi thao tác và biên nhận đều được lưu trong luồng này.
- **Bên phải: Bàn làm việc (Workbench)** — có thể kéo chỉnh kích thước và thu gọn, cho phép truy cập trực tiếp canvas tích hợp của dự án, tệp nguồn, tài nguyên dùng chung, dòng thời gian clip, cài đặt dự án cùng các tài liệu và thiết kế tương tác do Zai tạo ra.

## 4. Định hình kế hoạch với Zai {#confirm-project}

### 4.1 Rà soát nguồn và thẻ câu hỏi {#script-review}

Khi bạn đính kèm tiểu thuyết hoặc kịch bản, Zai sẽ hệ thống hóa nhân vật, trang phục, bối cảnh, đạo cụ và nhịp độ từng tập, đồng thời chỉ ra các lỗ hổng mạch truyện hoặc mâu thuẫn rõ rệt. Bất cứ khi nào cần quyết định sáng tạo từ bạn, một thẻ câu hỏi sẽ xuất hiện phía trên ô nhập trò chuyện — bạn có thể nhấp chọn một phương án, nhấn phím số hoặc tự gõ câu trả lời.

### 4.2 Bản tóm tắt sáng tạo, tài nguyên dùng chung và ClipOrder {#choose-content-mode}

Zai cấu trúc dự án của bạn thành bốn lớp có thể chỉnh sửa:

- **Bản tóm tắt sáng tạo (`CreativeBrief`)**: Mục đích, khán giả, nền tảng, thời lượng, giọng điệu và các ràng buộc;
- **Tài nguyên dùng chung (`ClipAsset`)**: Nhân vật (kèm nhiều tạo hình trang phục liên kết bằng `group`), bối cảnh, đạo cụ và âm thanh tham chiếu;
- **Lệnh tạo clip (`ClipOrder`)**: Một câu lệnh dòng thời gian cho mỗi clip tham chiếu tài nguyên qua `@[key]`, một tuyến thực thi (`frames`, `references` hoặc `t2v`), lời thoại/lời dẫn tùy chọn và đoạn ánh xạ văn bản nguồn;
- **Danh sách dựng (`Cut`)**: Thứ tự clip, điểm cắt gọt, các rãnh âm thanh và đích xuất tệp.

Chọn phong cách hình ảnh (ví dụ: Chân thực, Chính kịch 3D, Chính kịch 2D) và tỷ lệ khung hình trong **Cài đặt dự án (Project Settings)**. Việc phân tích văn bản nguồn, sắp xếp tài nguyên và soạn các `ClipOrder` ban đầu chạy trực tiếp; mọi lượt tạo có tính phí hoặc ghi đè công việc bạn đã chỉnh sửa thủ công luôn hiển thị lời nhắc xác nhận. Xem [Quy trình sáng tạo](./workflows.md).

### 4.3 Báo giá trực tiếp và xác nhận sản xuất {#proposal-gate}

Khi các `ClipOrder` đã sẵn sàng, thẻ xác nhận sẽ hiển thị báo giá USD trực tiếp — số lượng clip, số giây video, số bảng tài nguyên/khung hình, tổng chi phí chính xác và số dư còn lại. Nhấp phê duyệt sẽ khởi chạy một `ClipRun` có tính giao dịch trên hàng đợi phụ thuộc.

Bạn có thể giới hạn phạm vi từng lượt chạy linh hoạt ("chỉ tạo bảng nhân vật", "quay tập 1 trước" hoặc "chỉ quay hai clip đầu tiên"). Nếu bạn gửi tin nhắn mới trong khi thẻ xác nhận đang mở, thẻ cũ sẽ bị hủy hiệu lực và hệ thống tính toán lại.

## 5. Xem lại nguồn, tài nguyên và ClipOrder {#review-script-assets}

### 5.1 So sánh với văn bản nguồn {#script-documents}

Kiểm tra bản thảo đã tải lên song song với các `ClipOrder` đã soạn (hiển thị độ phủ văn bản nguồn và các dòng chưa chuyển thể), tải thêm tệp nguồn hoặc chỉnh sửa trực tiếp đặc tả của từng clip. Các trường bạn đã tự chỉnh sửa được bảo vệ khỏi bị ghi đè âm thầm.

### 5.2 Tài nguyên dùng chung và tạo hình {#asset-review}

Tài nguyên được sắp xếp theo nhân vật, bối cảnh, đạo cụ và âm thanh, đồng thời có thể tái sử dụng giữa các dự án qua thư viện tài nguyên toàn cục:

- **Nhân vật & tạo hình**: Bảng tham chiếu của tạo hình chính làm mỏ neo nhận diện, còn các trang phục biến thể dùng chung một `group` để giữ gương mặt nhất quán;
- **Đánh dấu lỗi thời theo mã băm nội dung**: Khi bạn cập nhật bảng tham chiếu hoặc câu lệnh, chỉ những clip bị ảnh hưởng mới bị đánh dấu lỗi thời — không bao giờ tự ý ghi đè hay tự động trừ tiền quay lại.

## 6. Theo dõi sản xuất và quay lại cục bộ {#run-production}

### 6.1 Tiến độ trên dòng thời gian {#production-gates}

Dòng thời gian clip và các biên nhận trong khung trò chuyện hiển thị theo thời gian thực trạng thái đang xếp hàng, đang chạy, sẵn sàng và thất bại của từng clip.

### 6.2 Tạm dừng, tiếp tục và hủy {#task-status}

Nhắn với Zai trong khung trò chuyện để tạm dừng, tiếp tục hoặc hủy một `ClipRun` đang chạy. Tiếp tục sẽ chạy nốt các tác vụ chưa xong mà không tính phí hai lần; hủy chỉ dừng các tác vụ chưa gửi đi và giải phóng khoản tạm giữ. Các tác vụ video đã gửi sẽ tự động khôi phục sau mỗi đợt cập nhật nền tảng.

### 6.3 Quay lại cục bộ và phiên bản take {#rerun-and-versions}

Yêu cầu Zai chỉnh sửa bất kỳ clip nào hoặc nhấp **Quay lại (Retake)**. Sau khi xác nhận báo giá, chỉ clip đó được tạo lại thành một phiên bản take mới và bạn có thể so sánh hoặc chuyển đổi phiên bản bất cứ lúc nào trên dòng thời gian.

Mọi tạo phẩm phương tiện khi được ghi ra đều trải qua các kiểm tra khách quan tự động (tính toàn vẹn tệp chứa, khung hình đen, khoảng lặng, neo khung hình đầu); các lỗi gây chặn được gắn cờ rõ ràng thay vì coi là kết quả dùng được.

## 7. Hoàn thiện và xuất tệp {#preview-and-export}

Trong giao diện `Cut`, bạn có thể:

- Xem trước toàn bộ tập phim hoặc video với âm thanh đa rãnh (lời thoại, lời dẫn, BGM, SFX/foley), chuyển cảnh và phụ đề;
- Tinh chỉnh điểm cắt gọt, chuyển cảnh, hòa âm (kèm tự động giảm âm lượng nền auto-ducking) và kiểu/căn chỉnh phụ đề;
- **Xuất MP4**: Kết xuất `Cut` thành tệp MP4; các clip bị thiếu được liệt kê rõ ràng để bạn xác nhận thay vì tự động bỏ qua;
- **Xuất gói Jianying**: Tải gói dự án có thể chỉnh sửa gồm video, âm thanh đa rãnh và phụ đề;
- **Xuất lưu trữ dự án**: Tải tệp ZIP toàn bộ dự án (tài nguyên, canvas và tệp nguồn) từ **Cài đặt dự án (Project Settings)** để sao lưu.

## 8. Mô hình và cài đặt {#provider-boundary}

Chọn từ các mô hình hình ảnh, video và âm thanh đang mở của nền tảng trong **Cài đặt dự án (Project Settings)** và bảng tạo trên canvas, cùng với độ phân giải, tỷ lệ khung hình, giọng đọc lời dẫn và kiểu phụ đề. Mô hình trò chuyện của Zai do nền tảng quản lý. Xem [Mô hình và Khả năng](./models.md).

Nếu tác vụ gặp lỗi hoặc bạn có thắc mắc về thanh toán, hãy xem biên nhận lỗi trong khung trò chuyện hoặc liên hệ hỗ trợ qua **Trợ giúp & Phản hồi (Help & Feedback)**.

## 9. Các bước tiếp theo {#next-steps}

- Đọc [Quy trình sáng tạo](./workflows.md) để hiểu rõ các tuyến `ClipOrder`, cơ chế kiểm tra và điểm xác nhận;
- Đọc [Không gian sáng tạo](./canvas.md) để tìm hiểu sáng tạo đa phương thức theo nút và cộng tác thời gian thực;
- Đọc [Mô hình và Khả năng](./models.md) để nắm mục đích sử dụng mô hình và chính sách mô hình không giới hạn;
- Đọc [MCP cho Claude Code & Codex](./mcp.md) để điều khiển ZaiDrama từ các tác tử lập trình AI;
- Xem [Câu hỏi thường gặp](./faq.md) để xử lý sự cố và tra cứu nhanh.
