# Amazon BR Scraper - Price, Coupons, Cheapest Seller, Cart Saver

Amazon BR (amazon.com.br) without login: keyword or photo search, product price, coupons and promo codes, every other seller, the same product for less, the live coupon list with eligible products, and a cart saver for wish lists or several links.

**[Run it on Apify](https://apify.com/pomlabs/amazon-br-scraper?utm_source=github&utm_medium=readme&utm_campaign=amazon-br-scraper)**: no install, free credit on a new Apify account.

Get data from **Amazon BR** (amazon.com.br) **without login or cookies**: search by **keyword or photo**, any **product page** with price, list price, seller, **clip coupons and promo codes** and **every other seller** of the same item, the **same product for less**, the **live coupon list** with the products each coupon covers, and a **cart saver** that takes a wish list or several links and returns the cheapest option of each item, the best seller, the best rated, the coupons, the totals and **one add-to-cart link**.

## Why this one

- **One field for everything:** keywords, product links (`amazon.com.br/dp/...`, `amzn.to/...`), ASINs and wish list links in the same list; auto mode picks the right action for each.
- **Coupons where they are:** the clip coupon of each product (percent or amount, with its promotion id), the promo codes Amazon shows on the page (code and condition) and the price you pay with the coupon.
- **Live coupon list:** every clip coupon running now, with its name, dates, percent and the eligible products with prices.
- **Same product for less:** other sellers of the same ASIN, plus other listings of the same product checked title by title (brand, model, size, voltage, quantity), with saving in R$ and %.
- **Cart saver:** a public wish list or up to 30 links; for each item the cheapest option, the 3 best sellers (bought last month), the best rated, the coupons, and for the whole cart the current total, the best total, the coupon saving and a link that adds every chosen item to the Amazon cart.
- **Full product sheet:** bullet points, description, breadcrumbs, high resolution images, variants (with the price of each one on request), star breakdown, best seller ranks, technical details, product overview, delivery date, return policy and store link.
- **Delivery to any CEP:** pass a ZIP code and delivery dates follow that address, no login.
- **Category and search links:** paste an `amazon.com.br/s?...` or `/b?node=...` link and get its products.
- **Photo search:** send a product photo and get the matching products.
- Clean fields in English, prices as numbers in R$. Failed lookups are free.

## Input

| Field | What it does |
|---|---|
| `queries` | Keywords, product links, ASINs or a wish list link, one per line. Add ` x2` after a cart item for a quantity. |
| `mode` | `auto` (default), `search`, `image`, `product`, `cheaper`, `cart`, `coupons`. |
| `imageUrl` | Photo mode: a public image link or a `data:image/...;base64` string. |
| `maxResults` | Products per keyword, listings in cheaper, coupons in coupons mode. |
| `keyword` | Coupons mode: only coupons with a product whose title has this word. |
| `includeOffers` | Product mode: also list every other seller (default on). |
| `includeVariants` | Product mode: price, stock and coupon of each color or size variant (up to 10). |
| `zipCode` | Delivery CEP (8 digits). Delivery date and `deliveryLocation` follow this address. |
| `ai` | Cheaper and cart: check the matches with AI (default on). |

## Output

Search row:

```json
{"type": "product", "asin": "B0BZJDLT6Z", "title": "MONDIAL Fritadeira Air Fryer Forno Oven 12L, Preto/Inox, 2000W, 110V", "price": 474.9, "listPrice": 599.0, "rating": 4.7, "reviewsCount": 10469, "boughtPastMonth": 3000, "url": "https://www.amazon.com.br/dp/B0BZJDLT6Z"}
```

Product row (part):

```json
{"type": "product", "asin": "B0GR1W4GCP", "title": "Heinz, Ketchup Zero Açúcar, 530 g", "price": 14.0, "listPrice": 17.89, "seller": "Amazon.com.br", "coupons": [{"type": "clip", "text": "Aplicar Cupom de 15%", "promotionId": "A1KFJHICCNYYOV", "percent": 15.0}], "promoCodes": [{"code": "10OFFAMAZON", "condition": "Economize R$10 em pedidos R$30+", "amount": 10.0}], "offers": [{"price": 14.0, "seller": "Amazon.com.br"}]}
```

Cart row (part): `items[]` with `product`, `cheapest`, `choice`, `mostSold`, `bestRated`, `options` and `couponSaving`, then `currentTotal`, `newTotal`, `couponSaving`, `totalWithCoupons`, `saving` and `addToCartUrl`.

Coupon row: `promotionId`, `name`, `schedule`, `percent` or `amount`, `url`, `itemCount` and `items[]` with price and price with coupon.

## Pricing

Pay per event: each product, comparison, cart, coupon or photo row is one event. Failed lookups are not charged.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~amazon-br-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["air fryer mondial"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/amazon-br-scraper").call(run_input={"queries": ["air fryer mondial"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add amazon-br-scraper "https://mcp.apify.com?tools=pomlabs/amazon-br-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=amazon-br-scraper)
