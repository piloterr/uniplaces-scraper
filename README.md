<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=uniplaces-scraper"><img src="images/banner.png" alt="Uniplaces Scraper API by Piloterr – scrape Uniplaces data as JSON" width="100%"></a>
</p>

# Uniplaces Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=uniplaces-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Uniplaces Scraper API** lets you extract public data from Uniplaces as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Uniplaces Property API** — Read one Uniplaces room or apartment from its URL: rent, deposit, availability, address, coordinates, rooms and photos.
- **Uniplaces Search API** — List Uniplaces student rooms by city or search URL, with rent, neighbourhood, contract type, availability date and photo.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Uniplaces Property API](#uniplaces-property-api) | `/v2/uniplaces/property` | 100 | Read one Uniplaces room or apartment from its URL |
| [Uniplaces Search API](#uniplaces-search-api) | `/v2/uniplaces/search` | 100 | List Uniplaces student rooms by city or search URL, with rent, neighbourhood, contract type, availability date and photo. |

## Table of contents

- [How it works](#how-it-works)
- [Uniplaces Property API](#uniplaces-property-api)
- [Uniplaces Search API](#uniplaces-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=uniplaces-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Uniplaces Property API

Read one Uniplaces room or apartment from its URL: rent, deposit, availability, address, coordinates, rooms and photos.

`GET | POST https://api.piloterr.com/v2/uniplaces/property` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A uniplaces.com offer URL, 500 characters at most, with the city and the numeric offer identifier in its path. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/uniplaces/property",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.uniplaces.com/accommodation/london/910714",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type UniplacesProperty = {
  id?: string;
  url?: string;
  area?: number;
  city?: string;
  name?: string;
  image?: string;
  price?: number;
  images?: string[];
  address?: string;
  country?: string;
  deposit?: number;
  bedrooms?: number;
  currency?: string;
  latitude?: number;
  bathrooms?: number;
  longitude?: number;
  description?: unknown;
  postal_code?: string;
  contract_type?: string;
  neighbourhood?: string;
  price_display?: string;
  property_type?: string;
  available_from?: string;
  bills_included?: boolean;
  deposit_display?: string;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.uniplaces.com/accommodation/london/910714",
});

const response = await fetch(`https://api.piloterr.com/v2/uniplaces/property?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as UniplacesProperty;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/uniplaces/property
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.uniplaces.com/accommodation/london/910714"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "910714",
  "url": "https://www.uniplaces.com/accommodation/london/910714",
  "area": 280,
  "city": "London",
  "name": "Luminous Double Bedroom close to London Metropolitan University",
  "image": "https://cdn-static-new.uniplaces.com/property-photos/63564f55630144b21a86b08f0a917cf8efd58bce5167fa9d95ead5a9fa164fcb/small.jpg",
  "price": 925,
  "images": [
    "https://cdn-static-new.uniplaces.com/property-photos/63564f55630144b21a86b08f0a917cf8efd58bce5167fa9d95ead5a9fa164fcb/small.jpg",
    "https://cdn-static-new.uniplaces.com/property-photos/51693f12112aba0f0a605b43b48074b03a6fcb98ae76ff16d4534e4a06f71ccf/small.jpg"
  ],
  "address": "1 Goodinge Cl, 3º",
  "country": "United Kingdom",
  "deposit": 1125,
  "bedrooms": 7,
  "currency": "GBP",
  "latitude": 51.5486941,
  "bathrooms": 2,
  "longitude": -0.1253014,
  "description": null,
  "postal_code": "N7 9EX",
  "contract_type": "fortnight",
  "neighbourhood": "Lower Holloway",
  "price_display": "£925",
  "property_type": "house",
  "available_from": "2026-12-17",
  "bills_included": false,
  "deposit_display": "£1,125"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Offer identifier. |
| `url` | string | Offer URL. |
| `area` | integer | Surface as published; 0 when not filled in. |
| `city` | string | City name. |
| `name` | string | Offer title. |
| `image` | string | URL of the main photo. |
| `price` | integer | Reference rent. |
| `images` | string[] | Photo URLs. |
| `address` | string | Street address of the property. |
| `country` | string | Country name. |
| `deposit` | integer | Deposit amount. |
| `bedrooms` | integer | Bedrooms of the property. |
| `currency` | string | Currency code. |
| `latitude` | number | Latitude. |
| `bathrooms` | integer | Bathrooms of the property. |
| `longitude` | number | Longitude. |
| `description` | null | Offer description, or null. |
| `postal_code` | string | Postal code. |
| `contract_type` | string | Contract period, such as fortnight or monthly. |
| `neighbourhood` | string | Neighbourhood name. |
| `price_display` | string | Formatted rent. |
| `property_type` | string | Building type, such as apartment or house. |
| `available_from` | string | Availability date, as YYYY-MM-DD. |
| `bills_included` | boolean | True when water, electricity and gas listed by the offer are all included. |
| `deposit_display` | string | Formatted deposit. |

## Uniplaces Search API

List Uniplaces student rooms by city or search URL, with rent, neighbourhood, contract type, availability date and photo.

`GET | POST https://api.piloterr.com/v2/uniplaces/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A city name or a uniplaces.com search URL, 500 characters at most. The page parameter of the URL selects the page. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/uniplaces/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "london",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type UniplacesSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    guests?: number;
    bedrooms?: number;
    currency?: string;
    bathrooms?: number;
    contract_type?: string;
    neighbourhood?: string;
    price_display?: string;
    property_type?: string;
    reviews_count?: number;
    available_from?: string;
    bills_included?: boolean;
    reviews_average?: number;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "london",
});

const response = await fetch(`https://api.piloterr.com/v2/uniplaces/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as UniplacesSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/uniplaces/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "london"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "49384",
      "url": "https://www.uniplaces.com/accommodation/barcelona/49384",
      "name": "Comfy 1-bedroom apartment in La Sagrera",
      "image": "https://cdn-static-new.uniplaces.com/property-photos/34097a8c1ce3f8bb96cbf76b8b7d5111d66b1d941d5718ef11eac2d895366ed1/small.jpg",
      "price": 1800,
      "guests": 2,
      "bedrooms": 1,
      "currency": "EUR",
      "bathrooms": 1,
      "contract_type": "fortnight",
      "neighbourhood": "La Sagrera (Sant Andreu)",
      "price_display": "1,800 €",
      "property_type": "apartment",
      "reviews_count": 0,
      "available_from": "2026-12-28",
      "bills_included": false,
      "reviews_average": 0
    },
    {
      "id": "553859",
      "url": "https://www.uniplaces.com/accommodation/barcelona/553859",
      "name": "Single bedroom",
      "image": "https://cdn-static-new.uniplaces.com/property-photos/bbb9d20334d18302b597b592175a01fd9d1a1efe4990f6d9d081d3cb5b8f2bbe/small.jpg",
      "price": 558,
      "guests": 1,
      "bedrooms": 9,
      "currency": "EUR",
      "bathrooms": 2,
      "contract_type": "monthly",
      "neighbourhood": "Old Left Eixample (Eixample)",
      "price_display": "558 €",
      "property_type": "apartment",
      "reviews_count": 0,
      "available_from": "2026-12-28",
      "bills_included": true,
      "reviews_average": 0
    }
  ],
  "pagination": {
    "next": "https://www.uniplaces.com/accommodation/barcelona?page=2",
    "page": 1,
    "per_page": 42,
    "total_pages": 41,
    "total_results": 1703
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Offers of the page: id, name, url, price, price_display, currency, available_from, contract_type, bills_included, property_type, neighbourhood, bedrooms, bathro |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].guests` | integer |  |
| `results[].bedrooms` | integer |  |
| `results[].currency` | string |  |
| `results[].bathrooms` | integer |  |
| `results[].contract_type` | string |  |
| `results[].neighbourhood` | string |  |
| `results[].price_display` | string |  |
| `results[].property_type` | string |  |
| `results[].reviews_count` | integer |  |
| `results[].available_from` | string |  |
| `results[].bills_included` | boolean |  |
| `results[].reviews_average` | integer |  |
| `pagination` | object | page, per_page (offers on the page), total_results, total_pages and next (URL of the next page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Property | Search |
|---|---|---|
| cURL (Bash) | [`property`](examples/curl/property.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`property`](examples/php/property.php) | [`search`](examples/php/search.php) |
| C# | [`property`](examples/csharp/Property.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`property`](examples/go/property.go) | [`search`](examples/go/search.go) |
| Java | [`property`](examples/java/PropertyExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`property`](examples/ruby/property.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`property`](examples/nodejs/property.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Uniplaces plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=uniplaces-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Uniplaces?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/uniplaces/property` **100**, `/v2/uniplaces/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=uniplaces-scraper) for plans.

### What data does the Uniplaces API return?

Each endpoint returns structured JSON: **Uniplaces Property** — `id`, `url`, `area`, `city`, `name`, `image`; **Uniplaces Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=uniplaces-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=uniplaces-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=uniplaces-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=uniplaces-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Uniplaces is a trademark of its respective owner. This repository is not affiliated with or endorsed by Uniplaces. Examples are released under the MIT license.</sub>
