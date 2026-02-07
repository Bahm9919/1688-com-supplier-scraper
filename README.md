# 1688.com Supplier Scraper

[![Apify Actor](https://img.shields.io/badge/Apify-1688.com%20Supplier%20Scraper-blue?style=flat-square&logo=apify)](https://apify.com/devcake/1688-com-supplier-scraper)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/Bahm9919/1688-com-supplier-scraper?style=flat-square)](https://github.com/Bahm9919/1688-com-supplier-scraper/stargazers)

> **Fast 1688.com supplier scraper.** Get verified factory profiles, quality scores, and product offers. Source directly from gold-certified manufacturers for E-commerce.

## What This Is

**1688.com** is China's largest B2B marketplace (Alibaba Group), offering factory-direct prices typically 30-60% lower than Alibaba international. This scraper helps you find verified manufacturers and suppliers for dropshipping and Amazon FBA sourcing.

## Features

- 🏭 **Factory Verification** - Identify certified manufacturers vs traders
- 📊 **Trust Scores** - Quality metrics including composite scores and repeat rates
- 🔧 **Manufacturing Capabilities** - OEM/ODM services, private labeling support
- 📦 **Product Offers** - Extract supplier product catalogs with pricing
- 💰 **USD Conversion** - Automatic currency conversion for easy comparison
- 📍 **Location Data** - Province, city, and address information

## Use Cases

- 🚀 **Dropshippers** verifying suppliers before first orders
- 📦 **Amazon FBA Sellers** finding certified factories for private labeling
- 🏷️ **Brand Builders** locating OEM/ODM manufacturers
- 🔍 **Product Researchers** validating capabilities before sampling
- 💰 **Sourcing Agents** building verified manufacturer databases

## Quick Start

```json
{
  "queries": ["wireless earbuds factory"],
  "factoryOnly": true,
  "factoryLevel": "金牌制造"
}
```

## Installation

```bash
# Run directly on Apify
apify run -m devcake/1688-com-supplier-scraper

# Or use as a library
npm install @apify/actor-devcake/1688-com-supplier-scraper
```

## Input Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `queries` | array | ** keywords |
| `Required** | SearchmaxSuppliers` | integer | 20 | Suppliers per query |
| `factoryOnly` | boolean | false | Factories only |
| `factoryLevel` | string | "" | 金牌制造, 银牌制造, 无牌工厂 |
| `includeOffers` | boolean | true | Include products |

## Output Example

```json
{
  "company_name": "Shenzhen Electronics Factory",
  "factory_level": "金牌制造",
  "is_factory": true,
  "composite_score": 4.5,
  "repeat_rate": 0.72,
  "offer_count": 3,
  "offer_price": "15.50 ($2.17)",
  "offers": [...]
}
```

## Topics

`1688` `alibaba` `supplier` `manufacturer` `factory` `scraper` `dropship` `fba` `china` `sourcing` `wholesale` `ecommerce`

## Related Actors

| Platform | Actor |
|----------|-------|
| Alibaba Suppliers | [alibaba-supplier-scraper](https://apify.com/devcake/alibaba-supplier-scraper) |
| Alibaba Products | [alibaba-products-scraper](https://apify.com/devcake/alibaba-products-scraper) |
| 1688 Products | [1688-com-products-scraper](https://apify.com/devcake/1688-com-products-scraper) |

---

**Powered by [Apify](https://apify.com)** - The web scraping and automation platform
