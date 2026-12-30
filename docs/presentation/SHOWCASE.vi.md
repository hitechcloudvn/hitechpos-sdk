<p align="center"><img src="images/banner-vi.png" alt="SDK HiTechPos"></p>

# Showcase: SDK HiTechPos

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Sản phẩm, đơn hàng, tồn kho và báo cáo của cửa hàng HiTechPos qua 116 phương thức.

Tải về: [PowerPoint](hitechpos-sdk-vi.pptx) · [PDF](hitechpos-sdk-vi.pdf)

## Cửa hàng và hệ thống khác luôn khớp nhau

| Trước đây | Với dự án này |
| --- | --- |
| Đơn online phải nhập lại ở quầy | Đẩy đơn thẳng vào cửa hàng |
| Tồn kho trên website chậm một ngày | stock.changed báo ngay cho website |
| Mỗi API trả một kiểu | Mọi phản hồi đều có status, data và meta |

## Các nhóm hay dùng nhất

<img src="images/features-vi.png" alt="Sản phẩm; Đơn hàng; Tồn kho; Khách và khuyến mãi; Quỹ và công nợ; Sàn thương mại">

## Giữ tồn kho website luôn đúng

<img src="images/flow-vi.png" alt="Bán tại quầy → Webhook → Kiểm tra → Cập nhật">

## Mỗi ngôn ngữ một thư mục

| Thành phần | Nhiệm vụ |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 trở lên |
| Python | sdk/python, Python 3.8 trở lên |
| PHP | sdk/php, PHP 8.0 trở lên |
| Go | sdk/go, Go 1.21 trở lên |
| Java | sdk/java, Java 11 trở lên |
| mcp, openapi.json | Máy chủ MCP cho trợ lý AI và đặc tả API |

## Lời gọi đầu tiên

1. Tạo API token trong HiTechPos
2. Cài SDK từ kho mã này
3. Lấy ID cửa hàng rồi liệt kê sản phẩm

```bash
git clone https://github.com/hitechcloudvn/hitechpos-sdk
cd hitechpos-sdk && pip install ./sdk/python
export HITECHPOS_API_TOKEN=...
python3 - <<'PY'
import os
from hitechpos import HiTechPos
client = HiTechPos(token=os.environ["HITECHPOS_API_TOKEN"])
shop = client.shops.list()["data"][0]["id"]
print(client.products.list(shop, params={"page_size": 20}))
PY
```

## Điều cần biết

- **Chưa có trên registry công khai.** Cài từ git tag hoặc build từ mã nguồn; README ghi lệnh cho từng ngôn ngữ
- **Mọi lời gọi cần ID cửa hàng.** Đường dẫn có dạng /api/v1/shops/{shop_id}/...
- **Webhook có thể gửi lặp.** Dùng X-HitechPos-Delivery để bỏ qua sự kiện đã xử lý

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechpos-sdk-vi.pdf)
