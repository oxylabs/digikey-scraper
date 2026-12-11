# Digikey Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This repository shows how to collect public DigiKey data with Oxylabs’ [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877): the request below points the API’s Universal source at a DigiKey URL, and the API handles proxy selection, rendering and retries before returning the page. There is no dedicated DigiKey endpoint — Universal is the supported route, and the code examples below are ready to run.

- [What is the DigiKey Scraper?](#what-is-the-digikey-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the DigiKey Scraper?

DigiKey distributes electronic components, and component data is unusually structured: every part
has a manufacturer part number, a distributor part number, a datasheet, a long list of typed
specifications, and a price that depends entirely on how many you buy.

That quantity dependence is the thing to model. A part is not listed at one price but on a price
break table — one rate at 1 unit, a lower one at 100, lower again at 1,000 — alongside stock on
hand, factory lead time and minimum order quantity. Lifecycle status matters just as much: an
active part and one marked obsolete are not substitutes however similar the specifications look.
There is no dedicated DigiKey endpoint, so the example below uses Web API's Universal source.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877) instead.

## How it works

You can get Digikey results by providing your own URLs to our service. We can return the HTML for any page you like.

### Python code example

The example below illustrates how you can get HTML of Digikey page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.digikey.de/en/products/filter/industrial-automation-accessories/800'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/digikey-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en-de\" dir=\"ltr\"><head><meta charSet=\"utf-8\"/><meta name=\"viewport\" conte ... </html>",
      "created_at": "2025-02-20 12:16:45",
      "updated_at": "2025-02-20 12:16:49",
      "page": 1,
      "url": "https://www.digikey.de/en/products/filter/industrial-automation-accessories/800",
      "job_id": "7165680679466858497",
      "status_code": 200
    }
  ]
}
```
With our Digikey Scraper tool, you are empowered to seamlessly pull out public data from any Digikey pages. Gather pertinent product specs, such as circuit type, power rating, or manufacturer, to gather market insights and outmaneuver the competition. For any inquiries, reach out to our dedicated support team through live chat or email us at support@oxylabs.io

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Component cost modelling | Price break tables, to cost a bill of materials at real build volumes |
| Stock and lead time monitoring | Quantity available and factory lead time for parts you depend on |
| Lifecycle and obsolescence watch | Parts moving to end-of-life, before that affects a design |
| Cross-referencing | Manufacturer part numbers matched across distributors, to compare price and availability |
| Specification capture | Parametric attributes and datasheet links, for a parts database |
| Packaging and MOQ checks | Reel, tray or cut-tape options and their minimum quantities |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why does a part have several prices?

DigiKey quotes on price breaks — the unit cost falls as quantity rises. Capture the whole table with its quantity thresholds; one figure without its break point is not usable for costing.

### Can I collect stock and lead times?

Quantity available, minimum order quantity and factory lead time are on the public part page and are usually what you want alongside price.

### What should I use as the key?

The manufacturer part number, if you want to compare across distributors. The DigiKey part number is specific to DigiKey and will not join to anything else.

### Does it render JavaScript?

Yes. Pricing tables and stock figures load client-side, so request a rendered page. The example below uses the Universal source.

### Is scraping DigiKey legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Note that linked datasheets are the manufacturers' copyrighted documents. Take your own legal advice.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877) — the product this example calls, and its Universal source
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877) — retailers with a dedicated endpoint
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=digikey-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
