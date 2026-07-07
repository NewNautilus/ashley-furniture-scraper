[Ashley Furniture Scraper](https://apify.com/fortuitous_pirate/ashley-furniture-scraper?fpr=data)

## Overview

Scrape AshleyFurniture. com products. Get prices, availability, dimensions, colors, reviews, and delivery info.

## Features

- Search by keywords to find specific results
- Export data in JSON, CSV, or Excel formats
- Includes ratings and review data
- Captures pricing information
- Supports direct URL input for targeted scraping
- Control output volume with configurable result limits

## Use Cases

- **Monitor** - Monitor competitor pricing and product availability
- **Track** - Track MAP (Minimum Advertised Price) compliance
- **Build** - Build product catalogs for comparison shopping
- **Analyze** - Analyze product assortment and inventory trends

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `urls` | array **(required)** | Direct product page URLs to scrape |  |
| `maxItems` | integer | Maximum total items to return | `100` |

## Output Example

Each result contains structured data like this:

```
{
  "name": "Ashley Furniture Sample Item",
  "price": 29.99,
  "originalPrice": 29.99,
  "brand": "Brand Name",
  "sku": "SKU-12345",
  "rating": 4.5,
  "reviewCount": 127,
  "availability": "In Stock",
  "url": "https://example.com/item/12345",
  "image": "https://example.com/images/sample.jpg"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [Ashley Furniture Scraper](https://apify.com/fortuitous_pirate/ashley-furniture-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~ashley-furniture-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/ashley-furniture-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect Ashley Furniture Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration