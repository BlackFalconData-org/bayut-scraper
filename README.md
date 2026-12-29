# Bayut Scraper

Extract property listings, agents and agencies from [Bayut](https://bayut.com) across the UAE, Saudi Arabia, Qatar, Oman and Jordan, with price, location and the agent contact details shown on the listing.

**[Bayut Scraper on Apify →](https://apify.com/blackfalcondata/bayut-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by country, purpose, property type, and more.

**Detail enrichment** — Fetch full descriptions, contact information for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Optionally include unchanged and expired listings as well as new and changed ones. Skip listings that are posted again under a new ID.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Choose how many listings to return. Set to 0 for as many as are available.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare listings across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from Bayut on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from Bayut.

**Change monitoring**
Use incremental mode to monitor new and changed listings across scheduled runs.

**Lead generation**
Extract available contact details alongside listings.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "location": "Dubai Marina",
  "purpose": "for-rent",
  "propertyType": "apartments",
  "query": "sea view",
  "maxResults": 50
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Optional free-text keyword to narrow results within the selected location — e.g. "sea view", "maids room", a building or project name. Leave empty to return all listings for the filters. |
| `location` | string | — | Emirate, city or community — e.g. "Dubai", "Dubai Marina", "Business Bay". Matched to Bayut's location list; covers all sub-communities. Accepts an exact slug like "/dubai/dubai-marina", or a JSON array for several areas. |
| `country` | enum | `"ae"` | Which Bayut country site to search with the structured filters below. Ignored for Start URLs (they pick their country from the URL host). |
| `maxResults` | integer | `100` | Maximum listings to return (0 = as many as available). Large searches are read in full. |
| `startUrls` | array | `[]` | Paste Bayut URLs from any country site (.com/.sa/.qa/.om/.jo) — property search URLs, single listing URLs (/property/details-12345678.html), /companies/ or /brokers/ URLs. Each becomes its own search; every row is tagged rowType (listing/company/broker). These replace the location, purpose, type, price and bedroom filters below; the extra filters (max bedrooms/bathrooms, area, amenities, posted within, verified, video, 360° tour, floor plan) still apply on top. |
| `purpose` | enum | `"for-rent"` | For-sale or for-rent listings. |
| `instantDatabase` | boolean | `false` | Return agents (brokers) with name, agency, email, phone and WhatsApp — no URL needed. Uses the Country above (UAE or Saudi only). |
| `dbAgencyName` | string | — | Only agents at agencies matching this name (e.g. "Betterhomes"; all branches). |
| `dbHasEmail` | boolean | `false` | Keep only agents with an email. |
| `dbHasPhone` | boolean | `false` | Keep only agents with a phone. |
| `dbHasWhatsapp` | boolean | `false` | Keep only agents with WhatsApp. |
| `propertyType` | enum | `""` | Restrict to one property type. Leave empty for all types. |
| `priceMin` | integer | — | Minimum price, in the selected country's local currency (AED, SAR, QAR, OMR or JOD). For rentals this is per the selected rent frequency. |
| `priceMax` | integer | — | Maximum price, in the selected country's local currency. |
| `bedsMin` | integer | — | Minimum number of bedrooms (0 = studio). |
| `bedsMax` | integer | — | Maximum number of bedrooms (0 = studio). |
| `bathsMin` | integer | — | Minimum number of bathrooms. |
| `bathsMax` | integer | — | Maximum number of bathrooms. |
| `areaMinSqft` | integer | — | Minimum built-up area in square feet (1 m² = 10.76 sq ft). |
| `areaMaxSqft` | integer | — | Maximum built-up area in square feet. |
| `furnishingStatus` | enum | `"any"` | Filter by furnishing status. |
| `rentFrequency` | enum | `""` | Rentals only — filter by contract frequency. |
| `completionStatus` | enum | `""` | Ready (completed) or off-plan (under construction). |
| `offplanSaleType` | enum | `""` | For off-plan listings: sold by the developer (new) or by an owner (resale). Leave on Any to include everything. |
| `postedWithinDays` | integer | — | Only listings first posted within this many days (e.g. 7 for the last week). Leave empty for all. |
| `amenities` | array | — | Only listings that have ALL of these amenities, using Bayut's own names, e.g. "swimming pool", "balcony or terrace", "gym or health club", "covered parking", "maids room", "private garden", "pets allowed", "study room", "waterfront". Case does not matter. |
| `verifiedOnly` | boolean | `false` | Only listings Bayut has verified (TruCheck). |
| `truBrokerOnly` | boolean | `false` | Only listings posted by a TruBroker agent. |
| `hasVideo` | boolean | `false` | Only listings with a video. |
| `has360Tour` | boolean | `false` | Only listings with a 360° virtual tour. |
| `hasFloorPlan` | boolean | `false` | Only listings with a floor plan. |
| `agents` | array | — | Only listings posted by these agents. Type the agent's name as Bayut shows it, their Bayut profile URL, or their agent id. Several agents with the same name are all included; use the profile URL to pick one. UAE and Saudi Arabia only. Works with or without a location. |
| `agencies` | array | — | Only listings from these agencies. Type the agency name (e.g. "Betterhomes" includes every Betterhomes branch), its Bayut profile URL, or its id. Works with or without a location. |
| `developers` | array | — | Only listings in projects by these developers, e.g. "Emaar", "Binghatti", "DAMAC". Type the developer name, its Bayut profile URL, or its id. Works with or without a location. |
| `sortBy` | enum | `"default"` | Ordering of results. |
| `lat` | number | — | GPS latitude of the search centre. Pair with Longitude and Search radius to get only listings within that radius of this point (a location is optional). |
| `lon` | number | — | GPS longitude of the search centre. Pair with Latitude. |
| `radiusKm` | integer | — | Only listings within this many kilometres of the (Latitude, Longitude) centre. Works on its own (no location needed) or together with a location. |
| `includeAgentEmail` | boolean | `true` | Add the listing agent's email (agentEmail) from Bayut's agent directory. UAE and Saudi Arabia only. No extra charge. |
| `includeDetails` | boolean | `true` | Add each listing's full description (description, descriptionHtml, descriptionTranslated) in the chosen language. On by default; turn off for faster runs without descriptions. |
| `language` | enum | `"en"` | Language of titles and localized fields. Falls back to English where Bayut does not offer the chosen language for a country. |
| `compact` | boolean | `false` | Return only the core fields (id, title, price, beds/baths, location, contact) instead of the full record. |
| `excludeEmptyFields` | boolean | `false` | Omit fields that are null or empty from each record. |
| `incrementalMode` | boolean | `false` | Only emit listings that are new or changed since the previous run with the same filters. Tracks state across runs. |
| `stateKey` | string | — | Advanced: override the automatic incremental state key. Leave empty to derive it from the filters. |
| `emitUnchanged` | boolean | `false` | In incremental mode, also emit listings that were seen before and are unchanged. |
| `emitExpired` | boolean | `false` | In incremental mode, emit a record for listings that disappeared since the last full run. |
| `skipReposts` | boolean | `false` | In incremental mode, skip listings detected as reposts of an earlier one. |
| `notifyOnlyChanges` | boolean | `false` | Only send notifications for new/changed listings (incremental mode). |
| `notificationLimit` | integer | `5` | Maximum listings to include per notification batch. |
| `telegramToken` | string | — | Optional — send new listings to Telegram. |
| `telegramChatId` | string | — | Chat ID to deliver Telegram notifications to. |
| `discordWebhookUrl` | string | — | Optional — post new listings to a Discord channel. |
| `slackWebhookUrl` | string | — | Optional — post new listings to a Slack channel. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API access token from Meta Business Manager. The recipient must have messaged your business number within the last 24 hours. |
| `whatsappTo` | string | — | Recipient phone number in E.164 format without + (e.g. "33612345678"). Recipient must have messaged your business number within the last 24 hours. |
| `webhookUrl` | string | — | Optional — POST new listings as JSON to your own endpoint. |
| `webhookHeaders` | object | — | Optional JSON object of custom HTTP headers for the webhook POST (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Notion is supported today (a run-summary page); other connectors are best-effort as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary is created under, if that app requires one. |

---

## Output fields

The full schema lists 112 fields. Output depends on your settings and the data available for each listing.

- `listingId`
- `listingKey`
- `referenceNumber`
- `title`
- `purpose`
- `propertyType`
- `propertyCategory`
- `location`
- `city`
- `neighbourhood`
- `locationTree`
- `latitude`
- `longitude`
- `priceValue`
- `priceCurrency`
- `priceText`
- `rentFrequency`
- `beds`
- `baths`
- `areaSqm`
- `areaSqft`
- `plotAreaSqm`
- `furnishingStatus`
- `completionStatus`
- `completionPercentage`
- `amenities`
- `agencyName`
- `agencyId`
- `agentName`
- `phoneMobile`
- `phonePhone`
- `phoneWhatsapp`
- `phoneProxy`
- `isVerified`
- `photoCount`
- `videoCount`
- `panoramaCount`
- `coverPhotoUrl`
- `photoUrls`
- `createdAt`
- `updatedAt`
- `publishedAt`
- `url`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `contentHash`
- `scrapedAt`
- `source`
- `changeType`
- `rowType`
- `priceUsd`
- `description`
- `descriptionTranslated`
- `completionDate`
- `offplanSaleType`
- `occupancyStatus`
- `agentIsTruBroker`
- `agentEmail`
- `developerName`
- `dldBuildingId`
- `dldHasSaleTransactions`
- `dldHasRentTransactions`
- `verificationStatus`
- `verifiedAt`
- `trucheckedAt`
- `reactivatedAt`
- `paymentPlan`
- `hasFloorPlan`
- `videoUrl`
- `originalPrice`
- `discountPercentage`
- `streetName`
- `descriptionHtml`
- `agentId`
- `developerId`
- `dldPropertyId`
- `portalUrl`
- `market`
- `regaBrokerageLicenseNumber`
- `regaAdLicenseExpiryDate`
- `companyId`
- `name`
- `slug`
- `agentsCount`
- `licenses`
- `logoUrl`
- `adsSaleCount`
- `adsRentCount`
- `adsTotalCount`
- `isFeatured`
- `product`
- `brokerId`
- `email`
- `cell`
- `phone`
- `whatsapp`
- `proxyPhone`
- `specialities`
- `serviceAreas`
- `languages`
- `isTruBroker`
- `saleCount`
- `rentCount`
- `totalAdsCount`
- `about`
- `photoUrl`
- `experienceScore`
- `isSuperLister`
- `isQualityLister`
- `isHighlyResponsive`
- `agencyLicenses`

---

## Sample output

One object per listing. Example record:

```json
{
  "listingId": "3852f411bd0d95b48df85a3ee2b74ff56d8418c9396397290934eb973af8d8f8",
  "listingKey": "15896928",
  "referenceNumber": "4799-ZMfoHS",
  "title": "Modern 2BR | Fully Furnished | High Floor| Vacant",
  "purpose": "for-rent",
  "propertyType": "apartments",
  "propertyCategory": "residential",
  "location": "UAE > Dubai > Dubai Marina > The Torch",
  "city": "Dubai",
  "neighbourhood": "The Torch",
  "locationTree": [
    {
      "name": "UAE",
      "slug": "/uae",
      "externalID": "5001",
      "level": 0
    },
    {
      "name": "Dubai",
      "slug": "/dubai",
      "externalID": "5002",
      "level": 1
    },
    {
      "name": "Dubai Marina",
      "slug": "/dubai/dubai-marina",
      "externalID": "5003",
      "level": 2
    },
    {
      "name": "The Torch",
      "slug": "/dubai/dubai-marina/the-torch",
      "externalID": "5071",
      "level": 3
    }
  ],
  "latitude": 25.0879001617432
}
```

*Truncated — this record has 50 fields. See Output fields for the complete list.*

**[Try Bayut Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/bayut-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.0006 |

See the [actor on Apify](https://apify.com/blackfalcondata/bayut-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape Bayut?**
Use this actor on Apify to extract structured data from bayut.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get Bayut data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape Bayut?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check Bayut's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be included too.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [ImmobilienScout24 Scraper](https://apify.com/blackfalcondata/immoscout24-scraper?fpr=1h3gvi) — ImmoScout24 homes for sale and rent in Germany and Switzerland

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Bayut Scraper](https://apify.com/blackfalcondata/bayut-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
