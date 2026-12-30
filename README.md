<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=company-data-api"><img src="images/banner.png" alt="Company Database Scraper API by Piloterr – scrape Company Database data as JSON" width="100%"></a>
</p>

# Company Database Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=company-data-api) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Company Database Scraper API** lets you extract public data from Company Database as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Company Database API** — Retrieve comprehensive company data including financials, technologies, social profiles, and location by domain name.

Use it for lead generation, CRM enrichment, market mapping, investment research or job market analytics.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Company Database API](#company-database-api) | `/v2/company` | 100 | Retrieve comprehensive company data including financials, technologies, social profiles, and location by domain name. |

## Table of contents

- [How it works](#how-it-works)
- [Company Database API](#company-database-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=company-data-api).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Company Database API

Retrieve comprehensive company data including financials, technologies, social profiles, and location by domain name.

`GET | POST https://api.piloterr.com/v2/company` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Website of the company to look up. A bare domain, a www host or a full URL all work; only the registered domain is used. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/company",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "gucci.com",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CompanyDatabase = {
  name?: string;
  domain?: string;
  founded?: number;
  revenue?: string;
  location?: {
    lat?: string;
    lng?: string;
    city?: string;
    address?: unknown;
    country?: string;
    postcode?: string;
    country_code?: string;
  };
  domain_tld?: string;
  industries?: string[];
  updated_at?: unknown;
  description?: string;
  domain_name?: string;
  staff_range?: string;
  phone_number?: string;
  technologies?: string[];
  business_type?: unknown;
  social_networks?: {
    twitter?: string;
    youtube?: string;
    facebook?: string;
    linkedin?: string;
    instagram?: string;
    pinterest?: string;
    twitter_id?: string;
    youtube_id?: string;
    facebook_id?: string;
    instagram_id?: string;
    pinterest_id?: string;
    linkedin_id_alpha?: string;
    linkedin_id_numeric?: number;
    linkedin_sales_navigator?: string;
  };
  monthly_visitors?: string;
  technology_categories?: string[];
};

const params = new URLSearchParams({
  "query": "gucci.com",
});

const response = await fetch(`https://api.piloterr.com/v2/company?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CompanyDatabase;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/company
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "gucci.com"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "name": "Gucci",
  "domain": "gucci.com",
  "founded": 1921,
  "revenue": "over-1b",
  "location": {
    "lat": "43.7567104",
    "lng": "11.1847619",
    "city": "Scandicci",
    "address": null,
    "country": "Italy",
    "postcode": "50018",
    "country_code": "IT"
  },
  "domain_tld": "com",
  "industries": [
    "fashion",
    "jewelry"
  ],
  "updated_at": null,
  "description": "Influential, innovative and progressive, Gucci is reinventing a wholly modern approach to fashion. Under the new vision of creative direc…",
  "domain_name": "gucci",
  "staff_range": "over-10k",
  "phone_number": "example",
  "technologies": [
    "akamai",
    "amazon-cloudfront"
  ],
  "business_type": null,
  "social_networks": {
    "twitter": "http://twitter.com/gucci",
    "youtube": "https://youtube.com/user/gucciofficial",
    "facebook": "http://www.facebook.com/gucci",
    "linkedin": "https://www.linkedin.com/company/6585",
    "instagram": "https://instagram.com/gucci",
    "pinterest": "https://pinterest.com/gucci",
    "twitter_id": "gucci",
    "youtube_id": "gucciofficial",
    "facebook_id": "gucci",
    "instagram_id": "gucci",
    "pinterest_id": "gucci",
    "linkedin_id_alpha": "gucci",
    "linkedin_id_numeric": 6585,
    "linkedin_sales_navigator": "https://www.linkedin.com/sales/company/6585"
  },
  "monthly_visitors": "100m-500m",
  "technology_categories": [
    "accounting-and-finance",
    "application-development"
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `name` | string | Company name. |
| `domain` | string | Website domain of the company. |
| `founded` | integer | Year the company was founded, or null. |
| `revenue` | string | Revenue range, such as over-1b, or null. |
| `location` | object | Address, city, lat, lng, postcode, country and country_code of the company. |
| `location.lat` | string |  |
| `location.lng` | string |  |
| `location.city` | string |  |
| `location.address` | null |  |
| `location.country` | string |  |
| `location.postcode` | string |  |
| `location.country_code` | string |  |
| `domain_tld` | string | Domain extension, such as com. |
| `industries` | string[] | Industry tags of the company. |
| `updated_at` | null | Date of the last analysis of the record, or null. |
| `description` | string | Presentation text of the company. |
| `domain_name` | string | Domain without its extension. |
| `staff_range` | string | Headcount range, such as over-10k, or null. |
| `phone_number` | string | Company phone number, or null. |
| `technologies` | string[] | Technologies detected on the website. |
| `business_type` | null | Legal or business type, or null. |
| `social_networks` | object | Social profile links and identifiers, such as linkedin, twitter or facebook_id. |
| `social_networks.twitter` | string |  |
| `social_networks.youtube` | string |  |
| `social_networks.facebook` | string |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | API |
|---|---|
| cURL (Bash) | [`default`](examples/curl/default.sh) |
| PHP | [`default`](examples/php/default.php) |
| C# | [`default`](examples/csharp/Default.cs) |
| Go | [`default`](examples/go/default.go) |
| Java | [`default`](examples/java/DefaultExample.java) |
| Ruby | [`default`](examples/ruby/default.rb) |
| Node.js | [`default`](examples/nodejs/default.mjs) |

## Practical use cases

- **Lead generation** — Build target account lists from public company data.
- **CRM enrichment** — Keep firmographics, websites and descriptions up to date.
- **Market mapping** — Map competitors and segments across countries and industries.
- **Investment research** — Screen companies, funding and signals for deal flow.
- **Job market analytics** — Track hiring, roles and salaries where available.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Company Database plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=company-data-api).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Company Database?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/company` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=company-data-api) for plans.

### What data does the Company Database API return?

Each endpoint returns structured JSON: **Company Database** — `name`, `domain`, `founded`, `revenue`, `location`, `location.lat`.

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

- [Capterra Scraper API](https://github.com/piloterr/capterra-scraper)
- [ClearedJobs Scraper API](https://github.com/piloterr/clearedjobs-scraper)
- [Crunchbase Scraper API](https://github.com/piloterr/crunchbase-scraper)
- [Europages Scraper API](https://github.com/piloterr/europages-scraper)
- [Fiverr Scraper API](https://github.com/piloterr/fiverr-scraper)
- [Franchise Direct Scraper API](https://github.com/piloterr/franchisedirect-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=company-data-api).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=company-data-api).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=company-data-api">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=company-data-api">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Company Database is a trademark of its respective owner. This repository is not affiliated with or endorsed by Company Database. Examples are released under the MIT license.</sub>
