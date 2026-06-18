[Fdic Bank Scraper](https://apify.com/fortuitous_pirate/fdic-bank-scraper?fpr=data)

# FDIC Bank Data Scraper

## Overview

Scrape FDIC bank data including institutions, financials, failures, branch locations, and summary of deposits. Search by state, bank name, or certificate number. Access detailed financial metrics like assets, deposits, ROA, ROE, and net income for all FDIC-insured institutions.

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Includes location and address data
- Control output volume with configurable result limits
- Built-in proxy support for reliable data collection

## Use Cases

- **Track** - Track federal government data releases and updates
- **Build** - Build datasets for policy research and analysis
- **Monitor** - Monitor regulatory changes and compliance requirements
- **Aggregate** - Aggregate public government data for transparency projects

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `dataset` | string | Which FDIC dataset to query. | `institutions` |
| `state` | string | Two-letter state code to filter results (e.g., CA, NY, TX). Leave empty for a... |  |
| `bankName` | string | Search by bank name. Partial matches supported. |  |
| `certNumber` | integer | FDIC certificate number for a specific institution. |  |
| `activeOnly` | boolean | If true, only return currently active institutions. Applies to the institutio... | true |
| `startDate` | string | Start date filter (YYYY-MM-DD). For failures, filters by failure date. |  |
| `endDate` | string | End date filter (YYYY-MM-DD). For failures, filters by failure date. |  |
| `maxItems` | integer | Maximum number of records to return. | `100` |
| `proxyConfiguration` | object | Proxy settings. Usually not needed for this public API. | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "CERT": "Sample CERT",
  "NAME": "FDIC Bank Data Sample Item",
  "CITY": "San Francisco",
  "STNAME": "FDIC Bank Data Sample Item",
  "ASSET": "Sample ASSET",
  "DEP": "Sample DEP",
  "ROA": "Sample ROA",
  "ROE": "Sample ROE"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [FDIC Bank Data Scraper](https://apify.com/fortuitous_pirate/fdic-bank-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~fdic-bank-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/fdic-bank-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect FDIC Bank Data Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration