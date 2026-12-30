---
id: mcp
title: MCP cho Claude Code & Codex
description: Kết nối Claude Code, Codex và các tác tử lập trình AI tương thích với ZaiDrama qua Streamable HTTP MCP để tạo ảnh, tạo video và sản xuất phim trả phí theo mức dùng.
sidebar_position: 6
update_docs: engine-b
---

# MCP cho Claude Code & Codex {#mcp}

ZaiDrama ([zaidrama.com](https://zaidrama.com/)) cung cấp điểm cuối **Streamable HTTP MCP** gốc (`https://zaidrama.com/mcp/`) giúp **Claude Code**, **Codex** và các máy khách MCP khác trực tiếp gọi tính năng tạo ảnh AI, tạo video AI trả phí theo mức dùng, tải ảnh tham chiếu và chạy quy trình sản xuất phim ngắn hoặc quảng cáo có cấu trúc. Xem [skill.md](https://zaidrama.com/skill.md) để lấy lược đồ công cụ trực tiếp và [llms.txt](https://zaidrama.com/llms.txt) để xem tổng quan sản phẩm cùng bảng giá theo mức dùng.

## 1. Bạn có thể làm gì {#overview}

Với ZaiDrama MCP dùng chung một số dư USD và không cần gói đăng ký hằng tháng, trợ lý AI của bạn có thể:

- **Tạo ảnh và video độc lập**: ước tính chi phí (`zai_media_quote`), tạo ảnh hoặc đoạn video bằng các mô hình hàng đầu (`zai_media_generate`), chờ hoàn tất và lấy liên kết xem trước/tải xuống;
- **Tạo nội dung theo ảnh tham chiếu**: tải ảnh tham chiếu cục bộ cho tác vụ ảnh-sang-ảnh, ảnh-sang-video hoặc video đa tham chiếu;
- **Chạy quy trình sản xuất phim ngắn & quảng cáo (ClipOrder)**: tạo dự án, ghi văn bản nguồn tiểu thuyết/kịch bản/tóm tắt, quản lý tài nguyên dùng chung `ClipAsset` (`zai_clip_asset_upsert`) và `ClipOrder` (`zai_clip_edit`), lấy báo giá thực tế rồi bắt đầu sản xuất sau khi xác nhận (`zai_clip_start`), sau đó ghép và xuất `Cut` (`zai_cut_edit` / `zai_cut_export`).

## 2. Mã truy cập cá nhân và phạm vi quyền {#access-tokens}

Tạo mã truy cập cá nhân trong ZaiDrama tại **Settings -> Access Tokens** (định dạng `zdr-...`; chuỗi đầy đủ chỉ hiển thị một lần khi tạo hoặc xoay vòng) và gửi trong tiêu đề `Authorization`:

```http
Authorization: Bearer zdr-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Phạm vi quyền được khóa theo nguyên tắc tối thiểu ngay khi tạo (xoay vòng hoặc đổi tên không bao giờ mở rộng quyền):

| Scope | Mô tả | Tính phí |
| --- | --- | --- |
| `account:read` | Kiểm tra kết nối và tóm tắt lược đồ (`zai_connection`), xem số dư USD và mô hình khả dụng (`zai_account`) | Không |
| `projects:read` | Liệt kê dự án, đọc văn bản nguồn, bản tóm tắt sáng tạo, `ClipAsset` dùng chung, `ClipOrder`, `Cut` và trạng thái chạy (`zai_clip_read`) | Không |
| `projects:write` | Tạo dự án, ghi nguồn, cập nhật bản tóm tắt, quản lý `ClipAsset` (`zai_clip_asset_upsert`), chỉnh sửa `ClipOrder` (`zai_clip_edit`) và chỉnh sửa/xuất danh sách `Cut` (`zai_cut_edit`, `zai_cut_export`) | Không |
| `media:read` | Ước tính giá tạo ảnh/video (`zai_media_quote`), chờ tác vụ và lấy liên kết xem trước | Không |
| `media:upload` | Tải ảnh tham chiếu cục bộ lên `POST https://zaidrama.com/api/v1/creative-canvases/media` | Không |
| `media:generate` | Tạo ảnh hoặc video độc lập (`zai_media_generate`) và hủy tác vụ đang chờ | Có |
| `projects:produce` | Báo giá, bắt đầu, quay lại, tạm dừng, tiếp tục hoặc hủy lượt chạy `ClipOrder` (`zai_clip_start`) sau khi người dùng duyệt báo giá | Có |

## 3. Kết nối từ Claude Code {#claude-code}

Chạy lệnh sau để đăng ký ZaiDrama làm máy chủ HTTP MCP cấp người dùng trong Claude Code:

```bash
claude mcp add --transport http --scope user zaidrama "https://zaidrama.com/mcp/" \
  --header "Authorization: Bearer <YOUR_TOKEN>"
```

## 4. Kết nối từ Codex {#codex}

Đặt biến môi trường `ZAIDRAMA_MCP_API_KEY` bằng mã `zdr-...` của bạn, sau đó thêm ZaiDrama vào `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` trên Windows):

```toml
[mcp_servers.zaidrama]
url = "https://zaidrama.com/mcp/"
bearer_token_env_var = "ZAIDRAMA_MCP_API_KEY"
tool_timeout_sec = 600
```

Hoặc tải gói plugin cấu hình sẵn từ **Settings -> Access Tokens**, hay cấu hình thủ công trong `.mcp.json`:

```json
{
  "mcpServers": {
    "zaidrama": {
      "url": "https://zaidrama.com/mcp/",
      "bearer_token_env_var": "ZAIDRAMA_MCP_API_KEY",
      "tool_timeout_sec": 600
    }
  }
}
```

## 5. Các công cụ MCP cốt lõi và quy trình làm việc {#tools}

Mọi lệnh ghi và lệnh có tính phí đều yêu cầu khóa chống trùng lặp `client_request_id` do bên gọi tạo ra; hãy dùng lại cùng khóa đó khi thử lại để tránh tính phí hai lần:

1. **Kiểm tra tài khoản và mô hình**: gọi `zai_connection` và `zai_account` để xác nhận phạm vi quyền, số dư USD và các mô hình ảnh/video đang mở.
2. **Tạo ảnh hoặc video độc lập**: gọi `zai_media_quote` để ước tính chi phí, sau đó gọi `zai_media_generate`, rồi `zai_media_wait` và `zai_media_preview` để nhận tệp hoàn chỉnh.
3. **Sản xuất phim ngắn hoặc quảng cáo đầy đủ (ClipOrder)**: thực hiện lần lượt `zai_project_create` → `zai_source_write` → `zai_clip_asset_upsert` / `zai_clip_edit` → `zai_clip_start` (`quote_only=true` để lấy báo giá USD thực tế và `quote_id`); sau khi người dùng xác nhận rõ ràng, gọi lại `zai_clip_start` kèm `quote_id` và `client_request_id` mới, theo dõi bằng `zai_clip_read`, rồi ghép và xuất bằng `zai_cut_edit` và `zai_cut_export`.

## 6. Thanh toán, cộng tác nhóm và ranh giới mô hình {#billing-and-models}

- **Trả phí theo mức dùng**: mọi lượt tạo ảnh, tạo video và chạy sản xuất `ClipOrder` qua MCP đều trừ trực tiếp từ số dư USD theo thực tế sử dụng, không bắt buộc đăng ký hằng tháng. Xem [Mô hình và Khả năng](./models.md).
- **Mô hình không giới hạn tùy chọn**: mặc định dùng các mô hình tiêu chuẩn. Tài khoản người lớn đủ điều kiện (18+) có thể liên hệ hỗ trợ trực tuyến để kích hoạt mô hình ảnh và video không giới hạn (Uncensored), sau khi được bật có thể chọn chính sách cho từng dự án hoặc từng canvas (`off`, `on_demand` hoặc `prefer_uncensored`), luôn kèm báo giá trước và lời nhắc xác nhận.
- **Cộng tác nhóm & không gian làm việc**: trên ứng dụng web và máy tính, ZaiDrama còn cung cấp [Không gian sáng tạo](./canvas.md) cộng tác nhiều người thời gian thực (liên kết mời nhóm theo vai trò, ví dùng chung của nhóm và hạn mức thành viên) cùng đầy đủ [Quy trình sáng tạo](./workflows.md).
