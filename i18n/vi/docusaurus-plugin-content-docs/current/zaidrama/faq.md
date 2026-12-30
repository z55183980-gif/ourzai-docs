---
id: faq
title: Câu hỏi thường gặp về ZaiDrama
description: "Các câu hỏi thường gặp về tài khoản, quy trình sản xuất ClipOrder, quay lại cục bộ, Không gian sáng tạo, âm thanh và xuất tệp trong ZaiDrama."
sidebar_position: 5
update_docs: engine-b
---

# Câu hỏi thường gặp về ZaiDrama {#faq}

Giải đáp các câu hỏi phổ biến nhất về tài khoản, sản xuất, Không gian sáng tạo, âm thanh và xuất tệp trong ZaiDrama. Nếu bạn mới sử dụng, hãy bắt đầu với [Hướng dẫn bắt đầu với ZaiDrama](./getting-started.md). Để biết chi tiết về tài khoản hợp nhất và số dư, xem [Tài khoản, Số dư & Hỗ trợ](../platform/account.md).

## Tôi nên biết những giới hạn nào trước khi dùng ZaiDrama? {#capability-boundaries}

- Việc tạo phương tiện được định tuyến qua các mô hình do nền tảng quản lý; tốc độ, tính khả dụng và chính sách nội dung phụ thuộc vào trạng thái mô hình tại thời điểm chạy.
- Zai tự động hóa hầu hết khâu phân tích và soạn thảo, đồng thời để bạn nắm quyền quyết định sáng tạo, phê duyệt tài nguyên và xác nhận chi tiêu.
- Các mô hình video khác nhau về giới hạn số lượng ảnh tham chiếu, hỗ trợ khung hình cuối, thời lượng, bản âm thanh và độ phân giải.
- Chỉ cần đăng nhập trên web hoặc ứng dụng gốc — không cần khóa API của bên thứ ba.

## Tài khoản, đăng nhập và ứng dụng {#install-deploy-update}

### Tôi bắt đầu như thế nào? {#how-to-install}

Nhấp **Start Creating** trên trang đích, đăng nhập bằng tài khoản hợp nhất của bạn, rồi nhập mục tiêu hoặc đính kèm tiểu thuyết, kịch bản hay ảnh tham chiếu ngay trên trang chủ. Tin nhắn đầu tiên sẽ tạo dự án và mở không gian làm việc. Tạo dự án hoàn toàn miễn phí; trò chuyện và tạo phương tiện dùng chung một số dư USD trả phí theo mức dùng.

Ứng dụng gốc hiện có mặt trên **macOS (Universal DMG)**, **Windows (64-bit / Microsoft Store)**, **iOS (App Store)** và **Android (APK)** song song với ứng dụng web.

### Làm sao để đăng nhập hoặc đặt lại mật khẩu? {#default-login}

- Đăng nhập bằng email/tên người dùng và mật khẩu, hoặc OAuth bên thứ ba.
- Dùng **Forgot password?** trong hộp thoại đăng nhập để đặt lại qua mã xác minh email.
- Đổi mật khẩu khi đã đăng nhập tại mục **Hồ sơ (Profile)** trong menu tài khoản.
- Truy cập từ **Creative Studio** trên ourzai.com sẽ tự động dùng lại phiên đăng nhập hiện có của bạn.

Tuyệt đối không chia sẻ mật khẩu hoặc mã xác minh trong cuộc trò chuyện.

### Làm sao để xem các thiết bị đang hoạt động hoặc xóa tài khoản? {#account-security}

Mở **Profile → Devices** để kiểm tra và đăng xuất từng thiết bị riêng lẻ; tùy chọn xóa tài khoản cũng nằm trong mục **Profile**.

### Nếu trang không tải được hoặc yêu cầu thất bại thì sao? {#page-request-failure}

Kiểm tra kết nối mạng và tải lại trang. Nếu chỉ một tác vụ bị lỗi, hãy xem biên nhận lỗi trong khung trò chuyện hoặc trên dòng thời gian clip. Với các sự cố kéo dài, hãy liên hệ hỗ trợ qua **Trợ giúp & Phản hồi (Help & Feedback)** kèm mốc thời gian và ảnh chụp màn hình.

### Nền tảng cập nhật như thế nào? Tôi có bị mất công việc đang làm không? {#platform-updates}

Bản web và gói web trên ứng dụng máy tính được cập nhật tự động. Các tác vụ video đã gửi sẽ tự động khôi phục sau khi khởi động lại, và các kết quả đã hoàn thành không bao giờ bị ghi đè âm thầm.

### Dự án được lưu ở đâu và làm sao để sao lưu? {#where-is-data}

Dự án, tài nguyên và tệp xuất ra đều được lưu trên đám mây. Hãy tải xuống mọi thứ bạn muốn lưu giữ lâu dài: xuất tệp lưu trữ ZIP toàn bộ dự án từ **Cài đặt dự án (Project Settings)**, hoặc xuất tệp MP4, phụ đề và gói dự án Jianying có thể chỉnh sửa từ bất kỳ `Cut` nào.

### Nếu bộ nhớ của tôi bị đầy thì sao? {#storage-full}

Mở **Bộ nhớ (Storage)** trong menu tài khoản để kiểm tra dung lượng từng dự án và dùng **Dọn lịch sử (Clean History)** để xóa các phiên bản cũ không dùng đến trong khi vẫn giữ nguyên các phiên bản đang chọn.

## Làm việc với Zai {#setup-and-assistant}

### Tôi có cần cấu hình thông tin xác thực trước khi bắt đầu không? {#required-credentials}

Không. Bạn chỉ cần một tài khoản nền tảng hợp nhất — mọi khả năng trò chuyện, hình ảnh, video và âm thanh đều do nền tảng cung cấp.

### Làm sao để yêu cầu Zai bắt đầu hoặc tiếp tục sản xuất? {#start-or-resume-assistant}

Hãy nhắn trực tiếp cho Zai trong khung trò chuyện của dự án (ví dụ: "bắt đầu sản xuất" hoặc "tiếp tục với các clip còn lại"). Zai sẽ kiểm tra trạng thái hiện tại của dự án và làm tiếp từ phần còn thiếu, đồng thời hiển thị thẻ câu hỏi hoặc thẻ xác nhận khi cần.

### Zai có tự ý tiêu tiền mà không hỏi tôi không? {#assistant-spending}

Không vượt quá phạm vi bạn đã phê duyệt:

- Các lượt chạy sản xuất và quay lại cục bộ luôn hiển thị báo giá USD trực tiếp trước và chỉ tạm giữ chi phí sau khi bạn phê duyệt;
- Các thao tác vượt quá mức đã phê duyệt hoặc kích hoạt tạo hàng loạt/quy mô lớn sẽ hỏi xác nhận lại;
- Các bước phân tích nguồn, sắp xếp tài nguyên và soạn `ClipOrder` ban đầu chạy trực tiếp mà không hiện thẻ xác nhận tạo phương tiện;
- Ghi đè lên nội dung bạn đã tự chỉnh sửa luôn hỏi trước.

### Tôi có thể chỉ quay trước một phần dự án không? {#partial-production}

Có. Hãy bảo Zai "chỉ tạo bảng nhân vật thôi", "quay tập 1 trước" hoặc "chỉ quay hai clip đầu tiên". Báo giá và quá trình thực thi sẽ tuân thủ nghiêm ngặt trong phạm vi đó.

### Zai có biết khi tôi chỉnh sửa trong bàn làm việc không? {#workbench-edits}

Có. Mọi chỉnh sửa tài nguyên, thay đổi `ClipOrder` và chuyển đổi phiên bản take đều được ghi nhận vào trạng thái dự án để Zai làm việc dựa trên bản mới nhất của bạn và luôn hỏi trước khi ghi đè các trường bạn đã chỉnh sửa thủ công.

### Nếu Zai ngừng phản hồi hoặc hết thời gian chờ thì sao? {#assistant-startup-failure}

Hãy tải lại trang; kết nối sẽ tự động khôi phục mà không làm mất lượt đang chạy. Nếu tình trạng vẫn tiếp diễn, hãy ghi lại thời điểm và liên hệ **Trợ giúp & Phản hồi (Help & Feedback)**.

## Mô hình và nhà cung cấp {#providers-models-api}

### ZaiDrama hỗ trợ những mô hình nào và tôi có thể tự chọn không? {#supported-providers}

Nền tảng điều phối mô hình theo mục đích sử dụng (văn bản thành hình ảnh, hình ảnh thành hình ảnh, video dẫn hướng khung hình và đa tham chiếu, lời dẫn, nhạc nền BGM, SFX/foley, v.v.). Bạn có thể chọn từ danh sách ứng viên đang mở trong **Cài đặt dự án (Project Settings)** và bảng điều khiển nút trên canvas; mô hình trò chuyện của Zai do nền tảng quản lý. Xem [Mô hình và Khả năng](./models.md).

### Tôi có thể kết nối nhà cung cấp mô hình của riêng mình không? {#custom-provider-setup}

Không. ZaiDrama quản lý định tuyến mô hình tập trung và không hỗ trợ nhà cung cấp tùy chỉnh.

- Để gọi các mô hình của nền tảng từ mã nguồn của bạn, hãy tạo khóa API trong bảng điều khiển nhà phát triển (`https://api.ourzai.com/v1`) — xem [Bắt đầu nhanh với API](../api/quickstart.md).
- Mã truy cập cá nhân (`zdr-...`) tạo tại **Settings → Access Tokens** dành cho các công cụ bên ngoài hoặc máy khách MCP kết nối trực tiếp vào ZaiDrama.

### Tôi nên làm gì nếu một lượt tạo thất bại? {#auth-rate-limit-timeout}

Kiểm tra lý do lỗi trong biên nhận trò chuyện hoặc dòng thời gian clip. Các lỗi tạm thời từ dịch vụ nguồn sẽ được tự động thử lại; nếu clip vẫn thất bại, hãy chạy quay lại cục bộ chỉ cho clip đó thay vì gửi lại toàn bộ lô.

## Quy trình và sản xuất {#project-workflow-and-tasks}

### Tôi có cần chọn trước chế độ kể chuyện, phim ngắn hay quảng cáo không? {#choose-mode-and-route}

Không. Mọi tác phẩm video và phim nhiều tập đều dùng `ClipOrder` thống nhất, trong đó mỗi clip tự suy luận hoặc khai báo tuyến thực thi riêng (`frames`, `references` hoặc `t2v`) và có thể kết hợp tự do trong cùng một tập. Xem [Quy trình sáng tạo](./workflows.md).

### Những định dạng tệp nguồn nào được hỗ trợ? {#supported-source-formats}

- Tài liệu: `.txt`, `.md`, `.docx`, `.epub`, `.pdf` (≤ 50 MB mỗi tệp, tối đa 5 tệp mỗi tin nhắn);
- Hình ảnh: PNG, JPG, WebP (≤ 5 MB mỗi ảnh, tối đa 5 ảnh mỗi tin nhắn);
- Văn bản dài được dán sẽ tự thu gọn thành thẻ nguồn và được lưu thành tệp nguồn của dự án.

Tệp PDF dạng quét ảnh cần chạy OCR trước; các tệp `.doc` cũ nên chuyển đổi sang `.docx`.

### Tôi có thể theo dõi tiến độ sản xuất ở đâu? {#production-progress}

Theo dõi các clip đang xếp hàng, đang chạy, sẵn sàng và bị lỗi theo thời gian thực ngay từ các biên nhận trong khung trò chuyện và dòng thời gian clip trong bàn làm việc.

### Tại sao quá trình sản xuất bị dừng lại? {#stage-blocked}

Các nguyên nhân phổ biến:

- Một thẻ xác nhận báo giá hoặc thẻ câu hỏi đang chờ bạn phản hồi phía trên ô nhập trò chuyện;
- Một clip không đạt kiểm tra mức `Blocker` hoặc kiểm tra đặc tả và cần điều chỉnh;
- Phạm vi lượt chạy đã phê duyệt đã hoàn tất và Zai đang chờ bạn ra lệnh bắt đầu nhóm clip tiếp theo.

### Làm sao để tạm dừng, tiếp tục hoặc hủy một lượt chạy? {#task-states}

Nhắn cho Zai trong khung trò chuyện để tạm dừng, tiếp tục hoặc hủy. Việc tiếp tục sẽ chạy nốt các tác vụ chưa hoàn thành mà không tính phí hai lần; việc hủy chỉ dừng các tác vụ chưa gửi đi và giải phóng khoản tạm giữ trong khi vẫn giữ nguyên các kết quả đã hoàn thành.

### Làm sao để quay lại chỉ một clip? {#reshoot-segment}

Cho Zai biết bạn muốn đổi clip nào và đổi ra sao, hoặc nhấp **Quay lại (Retake)** trên clip đó. Sau khi xác nhận báo giá, chỉ riêng clip đó được tạo lại thành một phiên bản take mới.

### Làm sao để giữ một phiên bản tôi thích không bị thay thế? {#pin-version}

Chọn phiên bản take bạn ưng ý trong trình chuyển phiên bản. Phiên bản đang chọn được bảo vệ bằng bộ đếm thứ tự đơn điệu để các tác vụ cũ đang chạy không bao giờ ghi đè lựa chọn của bạn, trong khi các take trước đó vẫn luôn sẵn sàng để quay lại.

## Hình ảnh, video và âm thanh {#visuals-video-audio}

### Làm sao để cải thiện độ nhất quán của nhân vật? {#character-consistency}

Hãy xác nhận bảng tham chiếu nhân vật chính trước khi chạy tạo video, và tái sử dụng tài nguyên xuyên dự án thông qua thư viện tài nguyên toàn cục. Khi cập nhật bảng tham chiếu, các clip bị ảnh hưởng sẽ được đánh dấu lỗi thời theo mã băm nội dung mà không bao giờ bị ghi đè âm thầm.

### Làm sao để xử lý thay đổi trang phục của nhân vật? {#character-looks}

Đăng ký từng bộ trang phục thành một tài nguyên nhân vật riêng thuộc cùng `group` với tạo hình chính, và tham chiếu tường minh mã `@[key]` của nó trong câu lệnh `ClipOrder` để giữ gương mặt nhất quán giữa các bộ trang phục.

### Làm sao để giữ các clip liền kề liên tục về mặt hình ảnh? {#shot-continuity}

Tái sử dụng chung các tài nguyên nhân vật, bối cảnh và đạo cụ với ánh sáng và trang phục nhất quán; để chuyển cảnh mượt mà, hãy đưa khung hình cuối của clip trước làm khung hình đầu cho clip tiếp theo.

### Khung hình đầu và khung hình cuối hoạt động như thế nào? {#first-and-last-frame}

Cả `ClipOrder` (tuyến `frames`) lẫn các nút video trên Không gian sáng tạo đều hỗ trợ khung hình đầu và tùy chọn khung hình cuối bất cứ khi nào mô hình được chọn hỗ trợ đầu vào khung hình cuối.

### Tại sao lại có người xuất hiện trong ảnh bối cảnh? {#people-in-scene-images}

Đôi khi mô hình hình ảnh bỏ qua chỉ dẫn không có người. Hãy tạo lại tài nguyên bối cảnh hoặc dùng công cụ chỉnh sửa vùng chọn (mask-edit) trên canvas để xóa các nhân vật không mong muốn.

### Những tính năng âm thanh và lồng tiếng nào được hỗ trợ? {#voice-over-support}

- **Lời thoại**: Được tạo trực tiếp bởi các mô hình video hỗ trợ âm thanh.
- **Lời dẫn**: Chọn lồng tiếng hậu kỳ hoặc giọng lồng tiếng TTS tích hợp (có tùy chỉnh giọng đọc và tốc độ) trong **Cài đặt dự án (Project Settings)**.
- **BGM / SFX / Foley / Bài hát**: Tạo nhạc nền, hiệu ứng âm thanh, âm thanh động tác và bài hát có lời trực tiếp trong khung trò chuyện hoặc trên canvas, sau đó trộn âm với chế độ tự động giảm âm lượng nền (auto-ducking) trên dòng thời gian đa rãnh của `Cut`.

### Tôi có thể tùy chỉnh phụ đề và căn chỉnh thời gian không? {#subtitle-style}

Có. Cấu hình phông chữ, kích thước, màu sắc và vị trí tại **Cài đặt dự án → Kiểu phụ đề (Project Settings → Subtitle Style)**, với tính năng căn chỉnh mốc thời gian phụ đề dựa trên ASR được áp dụng cho cả tệp xuất MP4 và gói Jianying.

## Không gian sáng tạo {#creative-canvas}

### Không gian sáng tạo liên quan gì đến dự án? {#canvas-vs-project}

Không gian sáng tạo được tích hợp trực tiếp vào tab **Canvas** của mọi dự án, dùng chung tệp nguồn, tài nguyên và cuộc trò chuyện Zai thống nhất. Hãy dùng nó để thử nghiệm tự do hình ảnh/video/âm thanh, cộng tác nhóm hoặc xây dựng trực tiếp thành bản dựng hoàn chỉnh. Xem [Không gian sáng tạo](./canvas.md).

### Zai trên canvas có tự động tiêu tiền không? {#canvas-approval}

Zai luôn tuân thủ chế độ bạn chọn tại **Cài đặt → Quyền thực thi (Settings → Execution Permissions)**:

- **Luôn hỏi (Always ask)**: Xác nhận trước mọi lượt tạo có tính phí hoặc thao tác nhạy cảm;
- **Tự động (mặc định)**: Khi số dư đủ, tự động chạy các lượt tạo hình ảnh/âm thanh nhỏ tối đa $0.50 và video đơn tối đa $0.10 trong cửa sổ luân phiên 24 giờ, đồng thời hỏi lại với tác vụ lớn hơn hoặc chạy hàng loạt;
- **Tốc độ tối đa (Full speed)**: Tự động chạy trong hạn mức ngân sách 24 giờ do bạn tùy chỉnh.

Các hành động không thể hoàn tác (xóa nút, xóa toàn bộ canvas) luôn yêu cầu xác nhận; việc bạn tự nhấp nút tạo thủ công trên nút không bị giới hạn bởi các mức quyền của trợ lý.

### Tôi có thể chia sẻ hoặc sao lưu canvas không? {#canvas-share-export}

- Hỗ trợ cộng tác nhiều người trực tiếp, bình luận theo khung hình, Ví dùng chung của nhóm (Team Shared Wallets) và liên kết mời theo vai trò hoặc dùng một lần;
- **Chia sẻ (Share)** tạo liên kết công khai chỉ đọc không cần đăng nhập và có thể thu hồi bất cứ lúc nào;
- Xuất/nhập tệp ZIP canvas và khôi phục các bản chụp nhanh đã đặt tên qua **Lịch sử phiên bản (Version History)**.

## Thanh toán, dữ liệu và xuất tệp {#cost-data-export}

### Tôi có thể kiểm tra số dư và chi tiêu ở đâu? {#view-and-control-cost}

Mở **Thanh toán & Số dư (Billing & Balance)** từ menu tài khoản ở góc dưới bên trái trên mọi trang để xem số dư khả dụng, khoản đang tạm giữ, chi tiết từng khoản phí và các tùy chọn nạp tiền. Phần thưởng điểm danh hằng ngày và giới thiệu nằm trong mục **Phần thưởng (Rewards)**.

### Tôi có thể xuất những gì? {#project-zip-vs-full-backup}

- **Tệp MP4 hoàn chỉnh**: Xuất một tập phim hoặc toàn bộ video từ bất kỳ `Cut` nào (kèm âm thanh đa rãnh, chuyển cảnh và phụ đề);
- **Gói dự án Jianying**: Gói có thể chỉnh sửa chứa các clip video, âm thanh đa rãnh và phụ đề đã căn chỉnh;
- **Tệp lưu trữ dự án (ZIP)**: Xuất toàn bộ dự án (tài nguyên, canvas và tệp nguồn) từ **Cài đặt dự án (Project Settings)**;
- **Tệp phương tiện riêng lẻ**: Tải trực tiếp các tệp ảnh, video và âm thanh gốc.

### Nếu có clip bị thiếu khi tôi xuất Cut thì sao? {#project-export-missing-clips}

Tính năng xuất `Cut` không bao giờ âm thầm bỏ qua clip — hệ thống sẽ liệt kê rõ từng clip đang thiếu để bạn tạo bổ sung trước hoặc xác nhận rõ ràng việc chỉ xuất các clip đã hoàn thành.

### Có ứng dụng gốc cho máy tính và di động không? {#mobile-app-support}

Có. Song song với bản Web, ZaiDrama cung cấp ứng dụng gốc cho **macOS (Universal DMG)**, **Windows (64-bit / Microsoft Store)**, **iOS (App Store)** và **Android (APK)**.

### Tôi có thể dùng tác phẩm xuất ra cho mục đích thương mại không? ZaiDrama có phải mã nguồn mở không? {#commercial-use}

Quyền sử dụng đối với các tác phẩm bạn tạo và xuất hợp pháp trong ZaiDrama tuân theo Điều khoản Dịch vụ của nền tảng. Bản thân nền tảng ZaiDrama là phần mềm độc quyền mã nguồn đóng. Với nhu cầu doanh nghiệp, hãy liên hệ hỗ trợ qua **Trợ giúp & Phản hồi (Help & Feedback)**, hoặc tích hợp qua [MCP](./mcp.md) và [Developer API](../api/quickstart.md).

## Thực hành tốt nhất về chất lượng và chi phí {#quality-and-cost-best-practices}

1. Kiểm chứng phong cách trên vài clip hoặc bảng tài nguyên trước khi sản xuất video hàng loạt.
2. Đăng ký các biến thể trang phục nhân vật dưới cùng một `group` và tham chiếu qua `@[key]`.
3. Chỉ truyền những tài nguyên thực sự cần thiết cho từng clip để tránh làm loãng các ràng buộc hình ảnh.
4. Dùng quay lại cục bộ để chỉnh sửa từng clip thay vì chạy lại cả tập.
5. Theo dõi **Thanh toán & Số dư (Billing & Balance)** và các báo giá trả trước để luôn kiểm soát tốt ngân sách.
