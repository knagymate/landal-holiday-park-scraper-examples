# Input and output fields of the Landal GreenParks Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `searchType` | string | `accommodations` | Return one record per accommodation type in each park (with capacity, bedrooms and size), or one record per park (with the guest rating and the cheapest stay, or the dearest one when sorted by price from high to low). One of `accommodations`, `parks`. |
| `countries` | array | – | Only parks in any of these countries. Leave empty for no restriction. Any of `netherlands`, `germany`, `belgium`, `austria`, `switzerland`, `denmark`, `united_kingdom`, `czech_republic`. |
| `regions` | array | – | Only parks in any of these regions. Leave empty for no restriction. Any of 45 values, such as `drenthe`, `flevoland`, `friesland`, `gelderland`. |
| `maxItems` | integer | `100` | Maximum number of accommodations (or parks) to scrape. Leave empty for all results. |
| `checkIn` | string | – | Exact arrival date, YYYY-MM-DD. Use it together with the departure date. |
| `checkOut` | string | – | Exact departure date, YYYY-MM-DD, later than the arrival date. |
| `periodFrom` | string | – | Start of a flexible travel period, YYYY-MM-DD. Landal picks one arrival within the period for each result; set `sortBy` to `price_low_to_high` to get the cheapest one. Ignored when exact dates are set. |
| `periodTo` | string | – | End of the flexible travel period, YYYY-MM-DD. |
| `stayDuration` | string | `short` | Length of stay for flexible or date-less searches. Every Landal website has its own buckets: landal.com 2-4 / 4-7 / 7-10 / 10-14 nights, landal.nl/.de/.be 1-5 / 6-8 / 6-8 / 9-14 nights, landal.dk 2-4 / 5-6 / 7-10 / 10-14 nights. Ignored when exact dates are set. One of `short`, `medium`, `week`, `long`. |
| `adults` | integer | `2` | Number of adults (18 years and older). |
| `children` | integer | `0` | Number of children from 3 to 17 years. |
| `babies` | integer | `0` | Number of babies up to 2 years. |
| `pets` | integer | `0` | Number of pets. With pets, only pet-friendly accommodations are returned. |
| `sortBy` | string | `recommended` | Order of the results, as on Landal's search page. Rows sorted by price can be a few places off. Without exact dates, the order also decides which stay of an accommodation is shown: only `price_low_to_high` looks for the cheapest one. One of `recommended`, `name`, `price_low_to_high`, `price_high_to_low`. |
| `accommodationTypes` | array | – | Only accommodations of any of these types. Leave empty for no restriction. Any of `bungalow`, `apartment`, `mobile_home`, `safari_tent_glamping_tent`, `island_house`, `new_renovated_accommodation`, `chalet`, `cottage`, `group_accommodation`, `holiday_tent`, `hotel_room`, `lodge`, `suite`, `tiny_house`, `villa`. |
| `comfortLevels` | array | – | Only accommodations with any of these comfort levels. Leave empty for no restriction. Any of `comfort`, `luxury`, `extra_luxury`. |
| `groupSizes` | array | – | Only accommodations for any of these group sizes. Leave empty for no restriction. Any of `1_4_persons`, `5_8_persons`, `9_13_persons`, `14_19_persons`, `from_20_persons`. |
| `accommodationFeatures` | array | – | Only accommodations with any of these features. Leave empty for no restriction. Any of 28 values, such as `hot_tub_outside`, `bathtub`, `free_wi_fi`, `sauna`. |
| `petsAndAccessibility` | array | – | Only accommodations matching any of these options. Leave empty for no restriction. Any of `accessible_accommodation`, `pet_friendly`, `pet_free_accommodation`, `children_s_accommodation`, `baby_bungalow`, `dog_accommodation`, `wellness_accommodation`, `design_accommodation`, `pets_allowed_in_selected_bungalows`, `water_bungalow`. |
| `swimming` | array | – | Only parks with any of these swimming facilities. Leave empty for no restriction. Any of `indoor_swimming_pool`, `subtropical_swimming_paradise`, `paddling_pool`, `outdoor_swimming_pool`, `natural_swimming_water`, `accommodation_with_private_pool`, `swimming_lake`, `water_playground`. |
| `wellness` | array | – | Only parks with any of these wellness facilities. Leave empty for no restriction. Any of `sauna_turkish_steam_bath`, `wellness`, `massage_treatments`, `solarium`, `fitness`, `beauty_salon`. |
| `foodAndDrinks` | array | – | Only parks with any of these food & drink facilities. Leave empty for no restriction. Any of `restaurant_s`, `supermarket_park_shop`, `minishop`, `snackbar`, `cafe_bar`. |
| `kidsFacilities` | array | – | Only parks with any of these facilities for children. Leave empty for no restriction. Any of `playground_s`, `petting_zoo_animal_meadow`, `fun_entertainment_all_year`, `fun_entertainment_school_holidays`, `indoor_play_area`, `bollo_at_the_park`, `children_s_club_bollo_club`, `amusement_arcade`, `koos_at_the_park`, `indoor_play_paradise`. |
| `sports` | array | – | Only parks with any of these sports. Leave empty for no restriction. Any of `bike_rental`, `mini_golf_course`, `bowling_alley`, `fishing_possibilities`, `tennis_court`, `water_sports_facilities`, `golf_course_near_the_park`, `squash_court`, `pump_track`, `voetbalveld`, `padel`, `petanque_court`, `sport_playground`, `fishpond`. |
| `parkFeatures` | array | – | Only parks with any of these features. Leave empty for no restriction. Any of `free_wi_fi_in_the_entire_park`, `free_wi_fi_in_central_building`, `new_parks`, `charging_station_for_electric_cars`, `fireworks_allowed`, `firework_free`, `firework_free_light`, `firework_free_carbide`. |
| `parkLocations` | array | – | Only parks in any of these surroundings. Leave empty for no restriction. Any of `in_the_woods`, `on_the_coast`, `on_the_water_recreation_lake`, `rural_location`, `in_a_ski_area`, `in_the_mountains`, `in_the_rolling_countryside`. |
| `skiAreas` | array | – | Only parks in any of these ski areas. Leave empty for no restriction. Any of `brandnertal`, `montafon`, `arosa_lenzerheide`, `braunlage`, `morschach_stoos`, `bad_kleinkirchheim`, `katschberg`, `skiliftkarussell_winterberg`, `lipno`, `hochkonig`, `grosser_arber`. |
| `skiFeatures` | array | – | Only parks with any of these winter sports features. Leave empty for no restriction. Any of `park_located_directly_on_the_slopes`, `suitable_for_novice_skiers`, `suitable_for_advanced_skiers`, `ski_school`, `ski_rental`, `100_m_to_ski_lift`, `250_m_to_ski_lift`, `500_m_to_ski_lift`, `1000_m_to_ski_lift`, `more_than_1000_m_to_ski_lift`. |
| `language` | string | `en` | Language of the texts and the Landal website the search runs on. Prices are in EUR, except Danish (DKK, without surcharges). Availability can differ slightly between the markets. One of `en`, `nl`, `de`, `fr`, `da`. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
A value the site does not show is `null` or empty.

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
| `address.country` | string | Country code, e.g. NL or DE | `AT` |
| `address.region` | string | Region of the park, e.g. Eifel (DE) | `Voralberg (AT)` |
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
| `totalPrice` | number | Total price for the stay incl. surcharges (without surcharges when language is da) | `763.2` |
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
