<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="SDK HiTechPos: Sản phẩm, đơn hàng, tồn kho và báo cáo của cửa hàng HiTechPos qua 116 phương thức"></p>

# SDK HiTechPos

[English](README.md) · **Tiếng Việt**

Bộ SDK cho API bán hàng HiTechPos bằng Node.js, Python, PHP, Go và Java. Phù hợp khi bạn cần nối website bán hàng, phần mềm kế toán hoặc kho với HiTechPos. Bạn cần API token của cửa hàng; dữ liệu luôn thuộc về một cửa hàng và tồn kho tính theo từng kho.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechpos-sdk-vi.pptx), [PDF](docs/presentation/hitechpos-sdk-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Các nhóm hay dùng nhất: Sản phẩm; Đơn hàng; Tồn kho; Khách và khuyến mãi; Quỹ và công nợ; Sàn thương mại"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Bán tại quầy → Webhook → Kiểm tra → Cập nhật"></p>

## Cơ bản về API

[![CI](https://github.com/hitechcloudvn/hitechpos-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechpos-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

- **Host:** `https://pos.hitechcloud.vn` (sandbox: `https://pos-sandbox.hitechcloud.vn`)
- **Base path:** `/api/v1`
- **Xác thực:** `Authorization: Bearer <API_TOKEN>`
- **Mô hình dữ liệu:** mọi tài nguyên nghiệp vụ đều thuộc về một cửa hàng:
  `/api/v1/shops/{shop_id}/...`. Một cửa hàng có một hoặc nhiều kho; tồn kho được
  theo dõi theo từng kho.
- **Envelope:** mọi phản hồi có dạng `{ "status", "data", "meta" }`.
- **Phân trang:** `page_number` / `page_size`; `meta.pagination.has_more` cho biết còn trang kế tiếp.

```json
{
  "status": "success",
  "data": [],
  "meta": {
    "pagination": { "total": 240, "page_size": 20, "page_number": 1, "total_pages": 12, "has_more": true }
  }
}
```

## Cài đặt

Các gói chưa có trên npm, PyPI, Packagist hay Maven Central nên các lệnh cài ngắn trong tài liệu cũ chưa chạy được. Hãy cài từ kho mã này:

| Ngôn ngữ | Cách cài |
|---|---|
| Python 3.8+ | `pip install "hitechpos @ git+https://github.com/hitechcloudvn/hitechpos-sdk@v1.0.1#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechpos-sdk/sdk/go@v1.0.1` |
| Node.js 18+ | clone kho mã, chạy `cd sdk/nodejs && npm install && npm run build`, rồi `npm install /đường/dẫn/sdk/nodejs` trong dự án của bạn (`@hitechcloudvn/hitechpos-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/hitechpos-sdk:*@dev"` |
| Java 11+ | `mvn install` trong `sdk/java`, rồi dùng `vn.hitechcloud:hitechpos-sdk:1.0.0` |

## Bắt đầu nhanh

```python
from hitechpos import HiTechPos

client = HiTechPos(token="YOUR_API_TOKEN")
shop_id = client.shops.list()["data"][0]["id"]
products = client.products.list(shop_id, params={"page_size": 20})
```

Xem README của từng SDK để biết cách dùng tương đương với Node, PHP, Go và Java, và
[`examples/`](examples) để xem các mẫu chạy được.

## Nhóm tài nguyên

| Tài nguyên | Phương thức | Mô tả |
|----------|---------|-------------|
| `shops` | 3 | Cửa hàng và cấu hình webhook |
| `products` | 15 | Sản phẩm, biến thể, danh mục phụ, combo, nhãn |
| `variations` | 3 | Cập nhật số lượng / sản phẩm biến thể tổng hợp |
| `categories` | 2 | Danh mục sản phẩm |
| `inventory` | 3 | Tồn kho, lịch sử tồn, lô |
| `warehouses` | 3 | Kho / chi nhánh |
| `orders` | 22 | Đơn hàng, trạng thái, vận chuyển, nhãn, nguồn đơn, trả hàng, hẹn gọi lại |
| `purchases` | 5 | Phiếu nhập hàng |
| `exports` | 4 | Phiếu xuất / xuất hủy |
| `transfers` | 5 | Chuyển kho giữa các kho |
| `stocktakings` | 4 | Kiểm kho |
| `suppliers` | 2 | Nhà cung cấp |
| `customers` | 8 | Khách hàng, cấp độ, điểm, ghi chú |
| `promotions` | 9 | Khuyến mãi, khuyến mãi nâng cao, voucher |
| `transactions` | 7 | Sổ quỹ, công nợ, đối soát, chi phí quảng cáo |
| `analytics` | 7 | Báo cáo bán hàng, tồn kho và khách hàng |
| `ads` | 4 | Trình quản lý quảng cáo |
| `marketplace` | 5 | Shopee / Lazada / TikTok + livestream |
| `einvoices` | 1 | Hóa đơn điện tử |
| `users` | 1 | Nhân viên cửa hàng |
| `geo` | 3 | Tỉnh / huyện / xã |

## Tuỳ chọn client và lỗi

- Hàm khởi tạo client: `token`, `base_url`, `timeout`, `max_retries`.
- Lỗi có kiểu: xác thực (401), phân quyền (403), không tìm thấy (404),
  kiểm tra dữ liệu (422), giới hạn tần suất (429), máy chủ (5xx).
- Tự động thử lại `429` và `5xx` với thời gian chờ tăng dần.
- Hàm hỗ trợ phân trang.
- Kiểm chứng chữ ký webhook HMAC-SHA256 (`X-HitechPos-Signature`).

## Webhook

HiTechPos đẩy sự kiện từ `https://pos.hitechcloud.vn/webhook`. Mỗi lần gửi kèm
`X-HitechPos-Signature` (HMAC-SHA256 của nội dung thô, khóa bằng webhook secret của bạn),
`X-HitechPos-Event` và `X-HitechPos-Delivery` (khóa idempotency). Các sự kiện:
`order.created`, `order.updated`, `order.cancelled`, `stock.changed`, `stock.low`,
`product.created`, `product.updated`, `customer.created`. Hãy kiểm chứng mọi chữ ký
trước khi xử lý.

## Tài liệu

- [Bắt đầu nhanh](docs/getting-started.vi.md)
- [Xác thực](docs/authentication.vi.md)
- [Tham chiếu API](docs/api-reference.vi.md)
- [Xử lý lỗi](docs/error-handling.vi.md)
- [Phân trang và giới hạn tần suất](docs/rate-limiting.vi.md)
- [Đặc tả OpenAPI](openapi.json)

## Máy chủ MCP

[`mcp/`](mcp/README.vi.md) là máy chủ Node.js cung cấp cho trợ lý AI một số công cụ gọi API này. Máy chủ chạy trên máy bạn, bằng thông tin xác thực của bạn.

## Phát triển

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI còn kiểm tra `openapi.json` và các SDK PHP, Java.

## Giấy phép

MIT, xem [LICENSE](LICENSE). © HiTechCloud Vietnam

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.vi.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
