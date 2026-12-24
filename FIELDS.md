# Output fields of the Landal GreenParks Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.

| Field | Type | Description | Example |
|---|---|---|---|
| `listingType` | string | accommodation or park | `accommodation` |
| `accommodationId` | string | Unique ID: park code + accommodation code | `CTN-4A` |
| `accommodationCode` | string | Landal accommodation type code | `4A` |
| `name` | string | Accommodation or park name | `4-person apartment` |
| `nameAddition` | string | Name addition, e.g. Widely accessible | `Extra accessible` |
| `url` | string | Link to the accommodation (or park) page | `https://www.landal.com/parks/chalet-matin/accommodations/4a` |
| `parkId` | string | Landal park code | `CTN` |
| `parkName` | string | Park name | `Alpine chalets Chalet Matin` |
| `parkUrl` | string | Link to the park page | `https://www.landal.com/parks/chalet-matin` |
| `brand` | string | Landal brand code | `LGP` |
| `image` | string | Main photo | `https://mss-p-014-delivery.stylelabs.cloud/api/public/conten…` |
| `images` | array | All photos | `https://mss-p-014-delivery.stylelabs.cloud/api/public/conten…` |
| `address` | object | Country, region, city and location text |  |
| `address.country` | string | Country code, such as NL or DE | `AT` |
| `address.region` | string | Region of the park | `Voralberg (AT)` |
| `address.city` | string | Town of the park | `Bürserberg` |
| `address.location` | string | Town and region in one text | `Bürserberg, Voralberg (AT)` |
| `location` | object | Latitude and longitude of the park |  |
| `location.latitude` | number | Latitude of the park | `47.146257` |
| `location.longitude` | number | Longitude of the park | `9.776926` |
| `comfortLevel` | string | Comfort label, e.g. Luxury | `Comfort` |
| `bedrooms` | integer | Number of bedrooms | `1` |
| `bathrooms` | integer | Number of bathrooms | `1` |
| `areaM2` | number | Floor area in m² | `50` |
| `buildingType` | string | Stand-alone, semi-detached, ... | `Apartment building` |
| `isRenewed` | boolean | Renewed accommodation | `false` |
| `features` | array | Key features (USPs) | `Circa 50 m²` |
| `parkHighlights` | array | Park highlights (parks only) | `Hiking and cycling paradise` |
| `reviewScore` | number | Average guest rating 1-5 (parks only) | `4.2` |
| `reviewCount` | integer | Number of guest reviews (parks only) | `230` |
| `totalPrice` | number | Total price for the stay incl. surcharges | `763.2` |
| `rentalPrice` | number | Rent only, without surcharges | `649` |
| `pricePerNight` | number | Total price divided by nights | `109.03` |
| `priceCurrency` | string | EUR or DKK | `EUR` |
| `priceLabel` | string | Price label, e.g. Now from | `from` |
| `priceIncludes` | array | What the total price includes | `incl. all surcharges for 4 persons` |
| `priceExcludes` | string | Mandatory costs not included | `All prices (expressed in Euros) exclude obligatory: € 15.25…` |
| `cheapestAccommodation` | string | Accommodation the park price is based on (parks only) | `Apartment 4` |
| `isAvailable` | boolean | A price is available for the search | `true` |
| `checkIn` | string | Arrival date of the priced stay | `2027-03-06` |
| `checkOut` | string | Departure date of the priced stay | `2027-03-13` |
| `nights` | integer | Number of nights | `7` |
| `adults` | integer | Adults searched | `2` |
| `children` | integer | Children searched | `2` |
| `babies` | integer | Babies searched | `0` |
| `pets` | integer | Pets searched | `0` |
| `scrapedAt` | string | Scrape time (ISO 8601, UTC) | `2026-12-23T22:44:59Z` |
