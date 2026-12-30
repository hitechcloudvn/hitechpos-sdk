<p align="center"><img src="images/banner-en.png" alt="HiTechPos SDK"></p>

# HiTechPos SDK: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Products, orders, stock and reports of a HiTechPos shop through 116 methods.

Download: [PowerPoint](hitechpos-sdk-en.pptx) · [PDF](hitechpos-sdk-en.pdf)

## Keep the shop and your other systems in step

| Before | With this project |
| --- | --- |
| Online orders are typed again at the counter | Send orders straight into the shop |
| Stock on the website is a day old | stock.changed tells your site at once |
| Five kinds of response to parse | Every response has status, data and meta |

## Groups you will use most

<img src="images/features-en.png" alt="Products; Orders; Stock; Customers and promotions; Cash and debt; Marketplaces">

## Keep website stock correct

<img src="images/flow-en.png" alt="Sale at the counter → Webhook → Verify → Update">

## One folder per language

| Part | What it does |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 or newer |
| Python | sdk/python, Python 3.8 or newer |
| PHP | sdk/php, PHP 8.0 or newer |
| Go | sdk/go, Go 1.21 or newer |
| Java | sdk/java, Java 11 or newer |
| mcp, openapi.json | MCP server for AI assistants and the API specification |

## First call

1. Create an API token in HiTechPos
2. Install the SDK from this repository
3. Read the shop ID, then list its products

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

## Good to know

- **Not on public registries yet.** Install from the git tag or build from source; the README lists the command for each language
- **Everything needs a shop ID.** Paths look like /api/v1/shops/{shop_id}/...
- **Deliveries can repeat.** Use X-HitechPos-Delivery to skip events you already handled

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechpos-sdk-en.pdf)
