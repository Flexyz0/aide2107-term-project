# Datasheet – Inside Airbnb Istanbul Listings (snapshot 2026-09-25)

**Source:** https://insideairbnb.com/get-the-data/ (Istanbul, Marmara, Turkey)
**Licence:** Creative Commons Attribution 4.0 (CC BY 4.0) – credit: Inside Airbnb
**Files used:**
- `listings.csv.gz` – 27,232 rows × 90 columns (one row per listing)
- `reviews.csv` – 624,804 rows × 2 columns (`listing_id`, `date`; one row per review)

## Motivation
Inside Airbnb is an independent project that publishes public Airbnb listing data so the effect of short-term rentals on cities and housing can be studied. We use it for a course project: predicting the nightly listed price.

## Composition
Each listing has: location (district `neighbourhood_cleansed` – 39 districts, latitude/longitude), property details (room type, property type – 88 types, capacity, bedrooms, beds, bathrooms, amenities), host details (superhost, identity verified, number of listings, years as host), availability, minimum/maximum nights, review counts and review scores, and the nightly price.
Room types after cleaning: Entire home/apt 16,722 · Private room 7,296 · Hotel room 262 · Shared room 148.

## Collection process
Scraped by Inside Airbnb from public Airbnb pages. The price is the listed price on the scrape date, **not** a price that a guest actually paid. Reviews file holds only review dates (no review text).

## Known quality issues (found in our profile, Task 1)
- 14 columns are 100% empty: neighborhood_overview, host_since, host_response_time, host_response_rate, host_acceptance_rate, host_thumbnail_url, host_neighbourhood, host_total_listings_count, host_verifications, neighbourhood, neighbourhood_group_cleansed, bathrooms, calendar_updated, instant_bookable.
- 2,679 listings (9.8%) have no price.
- Price is stored as text (e.g. "$4,736.32"). The file has no currency column; the values match Turkish lira levels, so we assume TRY (not confirmed by the source).
- Extreme price outliers (max ≈ 4.99 million); 125 rows outside 300–100,000 were removed.
- About 35.5% of listings have no review scores (no reviews yet).
- `reviews.csv` has 3,615 repeated (listing_id, date) rows – these can be real reviews written on the same day, so we kept them and only aggregated.
- Some hosts with many hotel-room listings show very different prices for similar rooms (e.g. one 21-listing host: half ≈ 2,900, half ≈ 56,000–64,000). These are probably placeholder or wrong prices.

## Personal data and sensitive attributes
- Personal data (KVKK / GDPR): host name, host "about" text, host location, host and listing URLs, profile photos, listing name/description (free text may contain names or phone numbers), licence number, exact coordinates.
- Sensitive variable used for fairness analysis: district (`neighbourhood_cleansed`) and the derived Asian/European side.

## Preprocessing done by us
See README and report: empty, personal and leaking columns dropped; types fixed; reviews joined as per-listing aggregates; rows without price or with implausible price removed. A k ≥ 5 version (`model_table_k5.csv`) has generalised quasi-identifiers and 937 suppressed rows.

## Recommended uses
Teaching, research on price modelling and on short-term rental markets.

## Not suitable for
Decisions about individual hosts or guests, official/tax price setting, or any use that tries to identify hosts.

## Maintenance
Snapshot is fixed (2026-09-25). Inside Airbnb publishes new snapshots roughly quarterly; results may change with a newer snapshot.
