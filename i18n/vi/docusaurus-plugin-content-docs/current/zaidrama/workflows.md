---
id: workflows
title: Quy trình sáng tạo
description: "Cách ZaiDrama đi từ một yêu cầu đến bản dựng hoàn chỉnh: bản tóm tắt sáng tạo, tài nguyên dùng chung và ClipOrder thống nhất, lượt chạy sản xuất có tính giao dịch, kiểm tra tự động và các điểm xác nhận."
sidebar_position: 2
update_docs: engine-b
---

# Quy trình sáng tạo {#workflows}

Bạn mô tả kết quả mong muốn trong vai trò đạo diễn. Zai giúp chuyển hóa yêu cầu thành bản tóm tắt sáng tạo, tài nguyên dùng chung và các `ClipOrder`, sau đó tạo, kiểm tra và quay lại có chọn lọc từng clip sau khi bạn duyệt báo giá, rồi bàn giao video hoàn chỉnh từ danh sách dựng `Cut`. Trang này giải thích toàn bộ quy trình, các quyết định cần bạn phê duyệt và cách giữ tác phẩm luôn nhất quán.

## 1. Tổng quan {#overview}

```mermaid
flowchart TD
    A["Ý tưởng / tiểu thuyết / kịch bản / tóm tắt sản phẩm"] --> B["Bản tóm tắt sáng tạo (CreativeBrief)"]
    B --> C["Tài nguyên dùng chung (nhân vật & tạo hình, bối cảnh, đạo cụ, âm thanh)"]
    C --> D["ProductionNotes (cho nội dung dài khi cần) & ClipOrder"]
    D --> E["Báo giá USD thực tế & xác nhận sản xuất"]
    E --> F["ClipRun giao dịch: bảng tài nguyên → khung đầu/cuối (khi cần) → video clip"]
    F --> G["Kiểm tra tự động & cảnh báo rà soát"]
    G -->|Cần điều chỉnh| H["Quay lại cục bộ & chuyển phiên bản"]
    H --> G
    G --> I["Lắp ráp, xuất Cut & bàn giao"]
```

- Mỗi dự án chỉ có một cuộc trò chuyện Zai duy nhất xuyên suốt từ lúc thảo luận kế hoạch đến khi hoàn thiện bản dựng cuối. Không có sự tách biệt giữa trợ lý "giai đoạn sáng tạo" và "giai đoạn sản xuất".
- Video độc lập, video trên canvas, phim quảng cáo và phim ngắn nhiều tập đều chạy trên cùng một quy trình `ClipOrder` thống nhất; các tạo phẩm đã dùng được sẽ không bị tạo lại.
- Toàn bộ quá trình đều minh bạch với bạn: từng bước đã làm gì, tốn bao nhiêu chi phí và tạo ra gì đều được ghi nhận trong cuộc trò chuyện và không gian làm việc.

## 2. Từ cuộc trò chuyện đến dự án {#conversation-to-project}

Khi bạn gửi tin nhắn đầu tiên trên trang chủ (tùy chọn kèm ảnh và tệp tiểu thuyết/kịch bản), nền tảng sẽ tạo dự án và mở trang dự án. Tạo dự án không mất phí riêng; trò chuyện với Zai để lập kế hoạch và tạo hình ảnh, video, âm thanh đều trừ từ cùng một số dư USD theo mức dùng thực tế, trong khi các bước phân tích văn bản nguồn và thảo luận kế hoạch chạy trực tiếp mà không hiện thẻ xác nhận tạo phương tiện.

Nếu bạn cung cấp tiểu thuyết hoặc kịch bản, Zai sẽ trích xuất nhân vật, bối cảnh, đạo cụ và nhịp độ từng tập, đồng thời chỉ ra các lỗ hổng hoặc mâu thuẫn rõ rệt có thể làm người xem khó hiểu để bạn quyết định chỉnh sửa hay quay nguyên văn; những trau chuốt nhỏ không làm gián đoạn tiến độ.

Sau khi nhập tiểu thuyết hoặc kịch bản, Zai cũng gợi ý phong cách dự án phù hợp với câu chuyện — Chân thực (Photorealistic), Chính kịch 3D hoặc Chính kịch 2D. Mặc định là Chân thực; bạn có thể thay đổi trong cài đặt dự án.

## 3. Nguồn nội dung {#content-sources}

### 3.1 Tiểu thuyết {#source-novel}

Phù hợp cho chuyển thể tiểu thuyết, video tóm tắt truyện mạng và các dự án cần AI hỗ trợ chia tập. Văn bản nguồn dài trước tiên được chuyển thành `ProductionNotes` có cấu trúc — nhận diện nhân vật và biệt danh, các tạo hình trang phục, bối cảnh và đạo cụ trọng yếu, chi tiết gieo gợi và ranh giới tập — được lưu bộ nhớ đệm theo mã SHA-256 của nguồn kèm khả năng tiếp tục theo từng phân đoạn.

Khuyến nghị:

- Đừng khởi chạy sản xuất toàn bộ một cuốn tiểu thuyết dài ngay lần đầu; hãy kiểm chứng phong cách bằng một tập hoặc vài clip trước;
- Chỉ mở rộng phạm vi sản xuất sau khi các bảng tài nguyên nhân vật đã được xác nhận.

### 3.2 Kịch bản hoàn chỉnh {#source-screenplay}

Phù hợp cho các dự án đã có sẵn lời thoại, lời dẫn và mô tả cảnh, muốn giữ nguyên bản thảo gốc nhiều nhất có thể. Các nguyên tắc áp dụng gồm:

- Giữ lời thoại và lồng tiếng sát nguyên văn nhất có thể (có tùy chọn xác minh câu chữ chính xác `must_exact`);
- Xây dựng nhân vật dựa trên danh sách diễn viên và kịch bản của tác giả;
- Nhân vật phụ và diễn viên quần chúng có lời thoại (ví dụ "Khách A"), cũng như những người không tên xuất hiện lặp lại qua nhiều clip, sẽ được đăng ký thành tài nguyên nhân vật; đám đông chỉ xuất hiện một lần không có lời thoại chỉ viết trong câu lệnh hình ảnh chứ không biến thành tài nguyên nhân vật thừa;
- Trọng tâm là chuyển kịch bản thành các `ClipOrder` có thể thực thi, không phải viết lại câu chuyện.

### 3.3 Tư liệu sản phẩm {#source-product-material}

Phù hợp cho video ngắn quảng bá sản phẩm, giới thiệu cách dùng và video thương hiệu ngắn. Hãy chuẩn bị:

- Ảnh mặt trước, mặt bên, chi tiết cận cảnh và ảnh đang sử dụng của sản phẩm;
- Điểm bán hàng cốt lõi, đối tượng mục tiêu và những tuyên bố không được phép xuất hiện;
- Yêu cầu hình ảnh thương hiệu, thời lượng mục tiêu và nền tảng phát hành.

Ảnh tham chiếu sản phẩm được lưu làm tài nguyên `prop` dùng chung trong dự án. Hãy thiết lập bộ ảnh tham chiếu sản phẩm ổn định trước, rồi mới tạo các clip theo tình huống qua `ClipOrder`.

## 4. Bản tóm tắt sáng tạo và ClipOrder thống nhất {#creative-plan}

Zai sắp xếp yêu cầu của bạn thành bản tóm tắt sáng tạo, tài nguyên dùng chung, các `ClipOrder` và danh sách dựng `Cut`, và bạn có thể yêu cầu chỉnh sửa bất cứ lúc nào:

| Lớp | Nội dung |
| --- | --- |
| Bản tóm tắt sáng tạo (`CreativeBrief`) | Ý định, mục tiêu, khán giả, nền tảng, thời lượng, giọng điệu, tư liệu nguồn, yêu cầu thương hiệu, lời kêu gọi hành động và các ràng buộc cứng. Nhiều ý định có thể cùng tồn tại thay vì là các chế độ loại trừ lẫn nhau |
| Tài nguyên dùng chung (`ClipAsset`) | Bốn loại cố định: `character`, `location`, `prop` (bao gồm sản phẩm) và `audio`, đi kèm ghi chú phong cách hình ảnh toàn dự án (tùy chọn) |
| Lệnh tạo clip (`ClipOrder`) | Nguồn chân lý duy nhất để tạo video: một `prompt` dòng thời gian tham chiếu tài nguyên dùng chung qua trình giữ chỗ `@[key]`, một tuyến thực thi `route`, trường `lines` tùy chọn và `source_spans` |
| Danh sách dựng (`Cut`) | Thứ tự clip, điểm cắt gọt và các rãnh âm thanh tùy chọn; mọi thao tác xuất MP4, phụ đề và gói chỉnh sửa đều nhắm vào một `cut_id` |

### 4.1 Nhân vật và tạo hình {#characters-and-looks}

Một nhân vật có thể có một hoặc nhiều **tạo hình (looks)**. Nhiều bộ trang phục của cùng một nhân vật được đăng ký thành các tài nguyên `character` riêng biệt nhưng liên kết với nhau bằng cùng một `group`:

- Bảng tài nguyên của tạo hình chính đóng vai trò mỏ neo nhận diện cho nhân vật; các tạo hình biến thể dùng chung `group` để giữ nhất quán gương mặt và vóc dáng;
- Mỗi `ClipOrder` tham chiếu tường minh đúng tài nguyên tạo hình qua `@[key]` trong câu lệnh để trang phục không bị sai lệch;
- Khi cập nhật bảng tài nguyên của tạo hình chính, các bảng biến thể phụ thuộc và các clip đang tham chiếu sẽ bị đánh dấu lỗi thời theo mã băm nội dung, đồng thời hiển thị phạm vi ảnh hưởng trước.

### 4.2 Từ văn bản nguồn đến câu lệnh và soạn thảo nội dung dài {#segment-grammar}

Dự án không có chế độ chọn trước như "chế độ kể chuyện", "chế độ phim ngắn" hay "chế độ quảng cáo". Một tập phim hay video duy nhất có thể tự do kết hợp clip diễn xuất có thoại, lời dẫn, trưng bày sản phẩm và dựng cảnh nhanh (montage):

- **Một `prompt` dòng thời gian duy nhất**: Mỗi `ClipOrder` chứa đúng một nội dung câu lệnh. Khi tất cả tài nguyên tham chiếu đã sẵn sàng, trình biên dịch ánh xạ tất định các trình giữ chỗ `@[key]` sang cú pháp khe cắm gốc của mô hình đích — **không có bước LLM tự viết lại mặc định** và **không cắt xén âm thầm** (câu lệnh vượt giới hạn sẽ báo lỗi ngay ở bước biên dịch/báo giá). Câu lệnh được đóng băng trên thẻ xác nhận của bạn chính là câu lệnh gửi nguyên vẹn tới mô hình video;
- **`lines` và `source_spans`**: `lines` chỉ dùng cho việc xuất phụ đề, ước lượng thời lượng lời nói và xác minh rà soát — không bao giờ bị nối ghép vào câu lệnh của mô hình video. `source_spans` ghi nhận vị trí ký tự trong văn bản nguồn để khi bạn chỉnh sửa kịch bản, hệ thống chỉ cập nhật các clip bị ảnh hưởng mà vẫn bảo toàn các trường bạn đã sửa thủ công;
- **Soạn thảo theo từng tập**: Kịch bản dài được soạn theo từng tập trực tiếp từ toàn văn nguồn của tập đó, trải qua bước kiểm tra tất định có giới hạn và một lần kiểm tra ngữ nghĩa độc lập duy nhất trước khi lưu.

## 5. Các tuyến thực thi clip {#video-production-routes}

Mỗi `ClipOrder` tự suy luận `route` thực thi tự động (`auto`) dựa trên các khe đầu vào của nó hoặc chỉ định tường minh một tuyến. Đây không bao giờ là công tắc cấp dự án, có thể đổi bất cứ lúc nào và các tuyến khác nhau có thể phối hợp trong cùng một tập.

### 5.1 Dẫn hướng khung hình đầu/cuối (`frames`) {#storyboard-image-route}

Tạo hoặc sử dụng trước một khung hình mở đầu (và tùy chọn khung hình kết thúc), sau đó dẫn hướng mô hình video từ các khung hình đó.

- Bố cục và tính liên tục của khung hình mở đầu dễ kiểm soát nhất, đồng thời việc xem trước khung đầu giúp phát hiện vấn đề sớm;
- Phù hợp cho cảnh đối thoại, khung hình sản phẩm chủ đạo, kiểm soát khung mở đầu của cú máy dài và các clip đòi hỏi dàn dựng chính xác.

### 5.2 Dẫn hướng đa tham chiếu (`references`) {#reference-video-route}

Truyền trực tiếp các hình ảnh `ClipAsset` dùng chung (bảng nhân vật, ảnh bối cảnh, ảnh đạo cụ hoặc sản phẩm) vào mô hình video đa tham chiếu mà không cần tạo khung hình mở đầu kiểu bảng phân cảnh.

- Ít bước hơn và neo trực tiếp hơn vào nhận diện nhân vật hoặc sản phẩm;
- Bố cục ít kiểm soát hơn so với dẫn hướng khung hình;
- Phụ thuộc vào hỗ trợ đa tham chiếu của mô hình; số lượng và loại ảnh cho phép thay đổi theo từng mô hình.

Phù hợp cho các clip trưng bày sản phẩm và những cảnh ưu tiên độ nhất quán nhận diện hơn là yêu cầu bố cục phức tạp.

### 5.3 Văn bản thành video (`t2v`) {#text-to-video-route}

Tạo video trực tiếp từ `prompt` của clip mà không dùng khe hình ảnh — phù hợp cho cảnh thiết lập không khí, cảnh chuyển tiếp hoặc các khung hình không cần ngoại hình nhân vật/sản phẩm cố định.

## 6. Âm thanh và hoàn thiện Cut {#voice-and-audio}

- **Lời thoại**: Giọng nói được tạo trực tiếp bởi các mô hình video hỗ trợ âm thanh.
- **Lời dẫn**: Chọn lồng tiếng hậu kỳ (mặc định) hoặc giọng lồng tiếng TTS tích hợp (có tùy chọn mô hình, giọng đọc và tốc độ) trong **Cài đặt dự án (Project Settings)**.
- **BGM / SFX / Foley / Bài hát**: Tạo nhạc nền, hiệu ứng âm thanh môi trường, âm thanh động tác và bài hát có lời trực tiếp trong khung trò chuyện hoặc trên canvas.
- **Hoàn thiện Cut**: Danh sách dựng `Cut` hỗ trợ cắt gọt, chuyển cảnh, hòa âm đa rãnh (kèm tự động giảm âm lượng nền auto-ducking theo giọng nói) và căn chỉnh phụ đề dựa trên ASR, áp dụng xuyên suốt khi xuất cả MP4 lẫn gói dự án Jianying.

## 7. Bắt đầu và vận hành sản xuất {#production-stages}

### 7.1 Báo giá USD thực tế và xác nhận sản xuất {#production-start}

Khi kế hoạch và các `ClipOrder` đã sẵn sàng, Zai lấy giá trực tiếp và trình bày báo giá USD thực tế gồm số lượng clip, thời lượng video, số bảng tài nguyên/khung hình, tổng chi phí USD chính xác và số dư hiện tại. Sau khi bạn phê duyệt, một giao dịch cơ sở dữ liệu duy nhất sẽ ghi nhận phê duyệt của bạn, tạo một `ClipRun`, đưa các tác vụ vào hàng đợi theo đồ thị phụ thuộc DAG và tạm giữ chi phí theo từng tác vụ trước khi quá trình sản xuất tự động diễn ra.

Bạn có thể bắt đầu chỉ với một phần công việc — ví dụ "quay tập 1 trước", "chỉ quay hai clip đầu tiên" hoặc "tạo bảng tài nguyên trước". Báo giá chỉ tính cho phạm vi đó, và khi xong bạn có thể bảo Zai tiếp tục phần còn lại.

### 7.2 Lượt chạy sản xuất, clip và Cut {#batches-and-episodes}

- **Lượt chạy sản xuất (`ClipRun`)** là đơn vị thực thi và điều khiển: mỗi lần phê duyệt khởi chạy sẽ tạo một `ClipRun` trong đó các bảng tài nguyên và khung hình tiên quyết được điều phối bằng hàng đợi DAG. Bạn có thể tạm dừng, tiếp tục hoặc hủy bất cứ lúc nào — tiếp tục sẽ chạy nốt các tác vụ còn lại mà không tính phí hai lần, còn hủy chỉ dừng các tác vụ chưa gửi và giải phóng khoản tạm giữ của chúng.
- **Lệnh tạo clip (`ClipOrder`)** là đơn vị nhỏ nhất của sản xuất và quay lại.
- **Danh sách dựng (`Cut`)** là đơn vị lắp ráp và bàn giao: các tập phim hoặc video hoàn chỉnh được sắp xếp trong một `Cut`. Mọi thao tác xuất MP4, phụ đề và gói chỉnh sửa luôn nhắm vào một `cut_id`; nếu thiếu bất kỳ clip nào, nền tảng sẽ liệt kê rõ các clip bị thiếu và hỏi xác nhận thay vì tự động bỏ sót phân đoạn.

Trong không gian làm việc, bạn có thể theo dõi tiến độ xuyên suốt kịch bản (bao gồm so sánh văn bản nguồn), tài nguyên và dòng thời gian clip, chuyển đổi phiên bản take và xuất video theo tập.

## 8. Trạng thái tạo phẩm {#artifact-currency}

Nền tảng xác định độ mới của tạo phẩm hoàn toàn dựa trên **mã băm yêu cầu (`spec_hash`)** và **mã băm nội dung tư liệu (`materials`, gồm mã băm SHA-256 của ảnh tham chiếu và khung hình cuối từ clip trước — không bao giờ dựa vào thời gian sửa đổi tệp)**:

- **Sẵn sàng (hiện hành)**: khớp với đặc tả clip hiện tại, tư liệu tham chiếu và phiên bản take đang chọn;
- **Lỗi thời (Stale)**: tạo phẩm vẫn xem trước và xuất được, nhưng câu lệnh hoặc tài nguyên tham chiếu liên quan đã thay đổi kể từ lúc tạo;
- **Thiếu (Missing)**: chưa có tạo phẩm dùng được và cần được tạo;
- **Bị chặn (Blocked)**: kiểm tra tự động không đạt hoặc có lỗi chặn chưa xử lý khiến không thể sử dụng; nền tảng sẽ không coi là thiếu để tự động trừ tiền tạo lại.

Mặc định, khi bắt đầu sản xuất, hệ thống chỉ bù vào các mục còn thiếu; các kết quả hiện hành và lỗi thời đều được giữ lại. Sau khi bạn chỉnh sửa câu lệnh, bảng nhân vật hoặc kịch bản, giao diện sẽ gắn cờ các clip bị ảnh hưởng là lỗi thời; để làm mới một clip, hãy nhờ Zai quay lại trong cuộc trò chuyện — nền tảng không bao giờ tự động trừ tiền quay lại. Mọi kết quả có lỗi kiểm tra mức `Blocker` đều không bao giờ được coi là dùng được.

## 9. Kiểm tra tự động và quay lại cục bộ {#checks-and-repair}

Mỗi khi một tạo phẩm phương tiện được ghi ra, nền tảng chạy các kiểm tra khách quan không dùng mô hình AI. Mỗi kết luận mang giá trị **đạt**, **không đạt** hoặc **bỏ qua** (ví dụ khi không khai báo ảnh neo); trạng thái bỏ qua không bao giờ bị tính thành đạt:

| Kiểm tra | Mức độ | Mô tả |
| --- | --- | --- |
| Tính toàn vẹn phương tiện | Blocker | Các rãnh trong tệp chứa hoặc thời lượng không khớp với yêu cầu |
| Khung hình đen | Blocker | Các khung hình đen hoàn toàn chiếm tỷ lệ quá lớn |
| Neo khung hình mở đầu | Blocker | Khung hình đầu tiên của video về cơ bản không liên quan đến khung mở đầu đã đưa cho nhà cung cấp |
| Im lặng | Warning | Phần lớn âm thanh bị im lặng |

Chỉ những lỗi xác định ở mức Blocker mới khiến tạo phẩm không thể sử dụng. Đánh giá hình ảnh bất đồng bộ chạy tách biệt dưới dạng cảnh báo nhẹ, không chiếm khe video hay tự động kích hoạt quay lại có tính phí.

Để điều chỉnh bất kỳ clip nào chưa ưng ý, hãy nói với Zai clip nào cần đổi và đổi ra sao, hoặc bấm quay lại cục bộ (**Retake**). Mỗi lần quay lại đều hiển thị báo giá và tóm tắt rõ ràng trước, sau đó tạo ra một phiên bản take mới để bạn so sánh và chuyển đổi trên dòng thời gian clip. Phiên bản bạn đang chọn được bảo vệ bằng bộ đếm thứ tự đơn điệu để các tác vụ cũ đang chạy không bao giờ ghi đè lựa chọn của bạn.

## 10. Các điểm xác nhận {#review-gates}

Zai tự động tiến tới theo mặc định và chỉ dừng lại xin xác nhận của bạn trong hai nhóm tình huống:

| Tình huống | Ví dụ |
| --- | --- |
| Tiêu tiền hoặc tiêu thụ tài nguyên không thể đảo ngược | Báo giá sản xuất, báo giá quay lại cục bộ, các bước vượt quá mức đã phê duyệt, hủy sản xuất |
| Ghi đè công việc bạn đã làm | Ghi đè tệp nguồn sẵn có, viết lại bản tóm tắt hoặc `ClipOrder` bạn đã tự tay chỉnh sửa, thay thế phong cách hình ảnh hoặc định nghĩa tài nguyên hiện có |

Các thao tác như phân tích văn bản nguồn, sắp xếp tài nguyên dùng chung, soạn thảo `ClipOrder` ban đầu và cập nhật tiêu đề cùng tóm tắt chạy trực tiếp, sau đó Zai sẽ báo lại khi hoàn tất. Việc xác nhận diễn ra ngay phía trên ô nhập trò chuyện và mọi xác nhận có tiêu tiền luôn hiển thị chính xác số tiền USD; nếu bạn gửi tin nhắn mới trong khi thẻ xác nhận đang mở, thẻ cũ bị hủy hiệu lực và Zai bắt đầu lại theo yêu cầu mới.

## 11. Thực hành giữ tính nhất quán {#consistency-practices}

### Nhân vật {#consistency-characters}

- Giữ cố định mô tả về độ tuổi, kiểu tóc, vóc dáng và trang phục cốt lõi;
- Tạo đặc điểm nhận diện phân biệt rõ ràng giữa các nhân vật chính;
- Khi câu chuyện cần đổi trang phục, hãy đăng ký một tài nguyên tạo hình biến thể trong cùng `group` và tham chiếu tường minh `@[key]` của nó trong câu lệnh `ClipOrder` thay vì mô tả đổi đồ ngẫu hứng.

### Bối cảnh {#consistency-scenes}

- Tạo tài nguyên `location` dùng chung cho các bối cảnh quan trọng, cố định bố cục không gian và nội thất chính;
- Trong cùng một mạch truyện, tránh thay đổi ánh sáng và thời điểm trong ngày quá thường xuyên khi không cần thiết.

### Đạo cụ và sản phẩm {#consistency-props}

- Tạo tài nguyên `prop` dùng chung cho các vật phẩm quan trọng với câu chuyện;
- Với sản phẩm, ưu tiên ảnh chụp thật từ nhiều góc độ;
- Không để mô hình tự điền chữ, logo hoặc chi tiết cấu trúc quan trọng;
- Khi phát hiện chi tiết bị lệch, hãy chạy quay lại cục bộ cho clip bị ảnh hưởng thay vì cố che lấp ở các clip sau.

## 12. Kiểm soát việc làm lại {#cost-control-practices}

- Quay trước vài clip để kiểm chứng phong cách, rồi mới mở rộng phạm vi;
- Tạo bảng tài nguyên trước (`images_only`) để xác nhận diện mạo nhân vật và bối cảnh trước khi khởi chạy sản xuất video hàng loạt;
- Nếu chỉ một clip gặp lỗi, chỉ quay lại riêng clip đó thay vì chạy lại cả tập;
- Chọn phiên bản take ưng ý ngay trên dòng thời gian để tránh nhầm lẫn khi xuất tệp.

## 13. Định nghĩa hoàn thành {#definition-of-done}

Một tập phim hoặc video ngắn chỉ được tính là hoàn thành khi đáp ứng tối thiểu các điều kiện sau:

- Bản tóm tắt sáng tạo, so sánh văn bản nguồn và các `ClipOrder` đã được xác nhận;
- Bảng tài nguyên và các tạo hình của nhân vật chính đã được xác nhận;
- Không có clip nào gặp lỗi kiểm tra ở mức Blocker;
- Nhân vật và sản phẩm không bị lệch nhận diện rõ rệt, và các clip chuyển tiếp tự nhiên sang nhau;
- Lời dẫn và phụ đề đã được hiệu đính;
- Video hoàn chỉnh xuất từ `Cut` phát và tải xuống bình thường.
