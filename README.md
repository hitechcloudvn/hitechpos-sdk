<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechPos SDK: Products, orders, stock and reports of a HiTechPos shop through 116 methods"></p>

# HiTechPos SDK

**English** · [Tiếng Việt](README.vi.md)

SDKs for the HiTechPos sales and point-of-sale API in Node.js, Python, PHP, Go and Java. They suit anyone who connects a web shop, an accounting tool or a warehouse to HiTechPos. You need an API token of the shop; data always belongs to one shop, and stock is counted per warehouse.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechpos-sdk-en.pptx), [PDF](docs/presentation/hitechpos-sdk-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="Groups you will use most: Products; Orders; Stock; Customers and promotions; Cash and debt; Marketplaces"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Sale at the counter → Webhook → Verify → Update"></p>

## API basics

[![CI](https://github.com/hitechcloudvn/hitechpos-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechpos-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

- **Host:** `https://pos.hitechcloud.vn` (sandbox: `https://pos-sandbox.hitechcloud.vn`)
- **Base path:** `/api/v1`
- **Auth:** `Authorization: Bearer <API_TOKEN>`
- **Data model:** every business resource lives under a shop:
  `/api/v1/shops/{shop_id}/...`. A shop has one or more warehouses; inventory is
  tracked per warehouse.
- **Envelope:** every response is `{ "status", "data", "meta" }`.
- **Pagination:** `page_number` / `page_size`; `meta.pagination.has_more` signals more pages.

```json
{
  "status": "success",
  "data": [],
  "meta": {
    "pagination": { "total": 240, "page_size": 20, "page_number": 1, "total_pages": 12, "has_more": true }
  }
}
```

## Install

The packages are not on npm, PyPI, Packagist or Maven Central yet, so the short commands you may find in older pages do not work. Install from this repository:

| Language | How |
|---|---|
| Python 3.8+ | `pip install "hitechpos @ git+https://github.com/hitechcloudvn/hitechpos-sdk@v1.0.1#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechpos-sdk/sdk/go@v1.0.1` |
| Node.js 18+ | clone, then `cd sdk/nodejs && npm install && npm run build`, and `npm install /path/to/sdk/nodejs` in your project (`@hitechcloudvn/hitechpos-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/hitechpos-sdk:*@dev"` |
| Java 11+ | `mvn install` in `sdk/java`, then use `vn.hitechcloud:hitechpos-sdk:1.0.0` |

## Quick start

```python
from hitechpos import HiTechPos

client = HiTechPos(token="YOUR_API_TOKEN")
shop_id = client.shops.list()["data"][0]["id"]
products = client.products.list(shop_id, params={"page_size": 20})
```

See each SDK's README for the equivalent in Node, PHP, Go and Java, and
[`examples/`](examples) for runnable samples.

## Resource groups

| Resource | Methods | Description |
|----------|---------|-------------|
| `shops` | 3 | Shops and webhook config |
| `products` | 15 | Products, variations, sub-categories, combos, tags |
| `variations` | 3 | Variation quantity / composite updates |
| `categories` | 2 | Product categories |
| `inventory` | 3 | Stock, stock history, lots |
| `warehouses` | 3 | Warehouses / branches |
| `orders` | 22 | Orders, status, shipment, tags, sources, returns, call-backs |
| `purchases` | 5 | Purchase (goods-in) slips |
| `exports` | 4 | Export / write-off slips |
| `transfers` | 5 | Stock transfers between warehouses |
| `stocktakings` | 4 | Stocktakes |
| `suppliers` | 2 | Suppliers |
| `customers` | 8 | Customers, levels, points, notes |
| `promotions` | 9 | Promotions, advanced promotions, vouchers |
| `transactions` | 7 | Cash book, debt, reconciliation, ad costs |
| `analytics` | 7 | Sales, inventory and customer reports |
| `ads` | 4 | Ads manager |
| `marketplace` | 5 | Shopee / Lazada / TikTok + livestream |
| `einvoices` | 1 | E-invoices |
| `users` | 1 | Shop staff |
| `geo` | 3 | Provinces / districts / communes |

## Client options and errors

- Client constructor: `token`, `base_url`, `timeout`, `max_retries`.
- Typed errors: authentication (401), authorization (403), not-found (404),
  validation (422), rate-limit (429), server (5xx).
- Automatic retry for `429` and `5xx` with exponential backoff.
- Pagination helpers.
- Webhook HMAC-SHA256 signature verification (`X-HitechPos-Signature`).

## Webhooks

HiTechPos pushes events from `https://pos.hitechcloud.vn/webhook`. Each delivery
carries `X-HitechPos-Signature` (HMAC-SHA256 of the raw body, keyed by your webhook
secret), `X-HitechPos-Event`, and `X-HitechPos-Delivery` (idempotency key). Events:
`order.created`, `order.updated`, `order.cancelled`, `stock.changed`, `stock.low`,
`product.created`, `product.updated`, `customer.created`. Verify every signature
before processing.

## Documentation

- [Getting started](docs/getting-started.md)
- [Authentication](docs/authentication.md)
- [API reference](docs/api-reference.md)
- [Error handling](docs/error-handling.md)
- [Pagination and rate limits](docs/rate-limiting.md)
- [OpenAPI specification](openapi.json)

## MCP server

[`mcp/`](mcp/README.md) holds a Node.js server that gives an AI assistant a small set of tools for this API. It runs on your machine with your own credentials.

## Development

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI also validates `openapi.json` and checks the PHP and Java SDKs.

## License

MIT, see [LICENSE](LICENSE). © HiTechCloud Vietnam

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
