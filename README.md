# Landal Holiday Park Scraper: Python & JavaScript examples

Download prices, availability and accommodation details of Landal GreenParks holiday parks in eight European countries as JSON, CSV or Excel.

Landal GreenParks runs holiday parks with bungalows, villas and other holiday homes.

These examples use the [Landal GreenParks Scraper](https://apify.com/knagymate/landal-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Landal GreenParks.

## What you get

- **Total price of the stay**, rent only and price per night (`totalPrice`, `rentalPrice`, `pricePerNight`)
- **Arrival and departure date** of the priced stay, number of nights and guests (`checkIn`, `checkOut`, `nights`, `adults`)
- **Accommodation details**: bedrooms, bathrooms, floor area, building type, comfort level and key features (`bedrooms`, `areaM2`, `comfortLevel`, `features`)
- **Park** name, region, country and coordinates (`parkName`, `address`, `location`)
- **Park rating, review count** and cheapest stay when you search for parks (`reviewScore`, `reviewCount`, `cheapestAccommodation`)
- **Exact dates or a flexible period** (`checkIn`, `periodFrom`, `stayDuration`)
- **Filters** for country, region, type, wellness, pets, ski areas and more (`countries`, `regions`, `accommodationTypes`)
- **Links and photo links** (`url`, `images`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Holiday park and holiday home operators:** compare your prices with Landal by region, size and season
- **Travel agencies and comparison sites:** show current prices and the cheapest arrival date of each park in a period
- **Market research:** map the parks and compare prices and ratings between regions

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "regions": [
        "eifel"
    ],
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/landal-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("parkName"), item.get("name"), item.get("checkIn"), item.get("nights"), item.get("totalPrice"), item.get("priceCurrency"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  regions: [
    "eifel"
  ],
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/landal-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.parkName, item.name, item.checkIn, item.nights, item.totalPrice, item.priceCurrency);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 results or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Find the cheapest summer week | One row per park in the Netherlands with its cheapest week for a family of four, arrival in July or August 2027. Cheapest parks first, up to 50. | [cheapest-summer-week.json](examples/cheapest-summer-week.json) | [Run it](https://apify.com/knagymate/landal-scraper) |
| Compare two regions for the same weekend | One row per park in Gelderland and Drenthe, with its cheapest stay for four adults that matches Landal's bungalow filter, on the same three nights in March 2027. | [compare-regions.json](examples/compare-regions.json) | [Run it](https://apify.com/knagymate/landal-scraper) |
| List parks with their guest rating | One row per park in Germany and Belgium, with rating, review count, highlights and the cheapest stay. | [park-ratings.json](examples/park-ratings.json) | [Run it](https://apify.com/knagymate/landal-scraper) |
| Price a ski holiday in Austria | Accommodations in ski areas for one week in March 2027, for two adults and two children, cheapest first. | [ski-holiday-austria.json](examples/ski-holiday-austria.json) | [Run it](https://apify.com/knagymate/landal-scraper) |
| Find luxury stays with a sauna and a dog | Luxury accommodations in the Netherlands that allow pets and match Landal's sauna filter, arrival in April 2027, highest price first. | [luxury-with-dog.json](examples/luxury-with-dog.json) | [Run it](https://apify.com/knagymate/landal-scraper) |
| Get Danish texts and prices in DKK | Accommodations in Jutland on the Danish website, for a short stay with arrival between 1 May and 15 June 2027. Prices are in Danish kroner. | [danish-prices.json](examples/danish-prices.json) | [Run it](https://apify.com/knagymate/landal-scraper) |

## Integrations

- **Make, Zapier and n8n**: send new prices to Google Sheets, Slack or Airtable and compare `totalPrice` by `accommodationId`.
- **Apify API**: start runs and read prices from your own code, as in the scripts above.
- **AI agents**: let an assistant search holiday parks through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**Can I search by park name or paste a Landal link?** No. You choose countries or regions and add filters. Every row has `parkId` and `parkName`, so you can keep one park in your own code.

**Which dates are used if I leave them empty?** Landal picks an upcoming stay for each result; `checkIn`, `checkOut` and `nights` show which one. For accommodations this is often not the cheapest arrival. To get the cheapest one, set `periodFrom`, `periodTo` and `sortBy` to `price_low_to_high`. Set `checkIn` and `checkOut` to compare the same dates, or `searchType` to `parks` for the cheapest stay of each park.

**Why is the rating empty?** `reviewScore` and `reviewCount` are only filled when `searchType` is `parks`, and only if the park has a rating. Review texts are not returned.

**Is the total price everything I pay?** `totalPrice` includes the surcharges Landal adds to the rent. Costs that are paid on top, such as tourist tax, are listed in `priceExcludes`. The Danish website (`language` set to `da`) labels its prices as excluding surcharges; `priceIncludes` shows what applies to each row.

**Are the results sorted exactly by price?** Nearly. The order comes from Landal, and some rows can be a few places off. Sort by `totalPrice` in your own code if the exact order matters.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Landal GreenParks and with the privacy laws that apply to you.

## Related Actors by the same author

- [Landal GreenParks Reviews Scraper](https://apify.com/knagymate/landal-reviews-scraper): guest reviews of Landal parks with sub-ratings.
- [Pitchup Reviews Scraper](https://apify.com/knagymate/pitchup-reviews-scraper): campsite, glamping and holiday park reviews.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/landal-scraper/issues). The [Store page](https://apify.com/knagymate/landal-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
