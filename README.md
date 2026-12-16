# Mexico broker-network listing records, network D (January–March 2026): sample and aggregates

**This sample: 504 rows of 5,597 (9.00 %). The aggregates cover all 5,597 rows.**

5,597 sale and rental listing records from the website of a real-estate broker network operating in Mexico, collected January 5 to March 4, 2026, none with a do-not-show signal in the source, in one table with unified columns, INEGI municipality codes and quality flags. This dataset is a free trailer of that table: a 504-row sample, listing counts by state, operation and property type, a coverage map in 0.1° cells, price statistics, and the data dictionary.

This is an archive of listing records with the status the source gave each one, not a list of current offers. The sample and the counts here come only from records without a do-not-show signal in the source, none of them closed or cancelled.

**Full dataset:** the complete file is an archive of 16,697 listing records, each with the status the source gave it, 9,017 of them closed or cancelled; 11,100 are marked not to be shown on the internet (flagged). CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-broker-network-d-listings-sample) or write to contacto@noctivel.com

**Buy the full file online:** [https://noctivel.gumroad.com/l/broker-network-red-d](https://noctivel.gumroad.com/l/broker-network-red-d)

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 504 listing records drawn for this copy from a common 560-row group stratified by state; not representative of the file |
| `sample.parquet` | The same 504 rows as `sample.csv`, typed (Parquet) |
| `aggregates/listings_by_state_and_operation.csv` | Listings per state and operation, counted on the 5,597 records (with INEGI state keys) |
| `aggregates/listings_by_state_and_type.csv` | Listings per state and property type, counted on the 5,597 records (with INEGI state keys) |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 listings or more, named by its centre: a size class for all listings, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 listings; 0 means fewer than 25). Listings offered for both count only in the total. No counts, prices or exact coordinates; listings without usable coordinates are left out |
| `aggregates/prices_by_state_municipality_type_operation.csv` | Listings, and 25th percentile, median and 75th percentile of the asking price, by state, municipality, property type, operation and currency, plus the median price per square meter where the area is reliable, computed on all 5,597 rows of the file; cells with fewer than 10 rows are left out |
| `aggregates/prices_by_month_state_type_operation.csv` | The same by month, at state level, computed on all 5,597 rows of the file; cells with fewer than 10 rows are left out |
| `aggregates/omitted_cells_summary.csv` | Cells published and cells left out (fewer than 10 rows), and the rows they hold, for each of the price and coverage files above |
| `data_dictionary.csv` | Each column: type, meaning and share of the 5,597 records with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## How the sample was drawn

- A common group of 560 rows is drawn once from the 5,597 eligible rows (rows with a do-not-show signal are never drawn). Its size is 10 % of the 5,597 rows of the file.
- Stratified by state (32 strata in the file, 32 of them in the group): half of the rows follow each stratum's share of the file and half are split equally across strata, so small strata are over-represented (the smallest stratum with rows holds 3 in the group). Within a stratum rows are drawn at random with the fixed seed 2612147.
- Each channel publishes a different 504 of the 560 rows of the group (90 %), with a row identifier of its own. No row was invented or altered.
- `sample.parquet` holds the same rows as `sample.csv`, typed (numbers as numbers; codes, dates and identifiers as text).

## Aggregates computed on all rows

The files in `aggregates/` are computed on all 5,597 rows of the file, not on the sample. Cells with fewer than 10 rows are left out of the tables listed below, because a median over so few rows is not reliable. `omitted_cells_summary.csv` gives the number of cells and rows left out of each file.

- `prices_by_state_municipality_type_operation.csv`: state x municipality x property type x operation x currency, with the number of listings, the number with a usable price, the 25th percentile, median and 75th percentile of the asking price and the median price per square meter. The municipality is taken from `location_municipality_code / location_municipality`; "Not stated" is the group without one.
- `prices_by_month_state_type_operation.csv`: the same by month of the update date (`updated_date`), at state level; rows without a readable date are left out.
- A price is usable when it is above zero and none of these flags is set: `flag_no_price`, `flag_price_removed`, `flag_price_low`, `flag_price_high`. The price per square meter also needs an area above zero in `area_built_m2` and none of `flag_area_anomaly`. Flagged values are not corrected in the sample.
- Currency is never mixed: every price statistic is computed per currency. Percentiles use linear interpolation; the median price per square meter is shown only where the area is reliable.
- Amounts are rounded to whole numbers (halves up).
- `prices_by_state_municipality_type_operation.csv`: 132 cells published; 1,230 cells with fewer than 10 rows are left out, which hold 2,631 of the 5,597 rows counted (47.01 %). Where fewer than 10 rows have a usable price, `priced_listings` and the price statistics of the cell are left blank; likewise `area_priced_listings` and the price per square meter where fewer than 10 rows have a usable area.
- `prices_by_month_state_type_operation.csv`: 95 cells published; 2,052 cells with fewer than 10 rows are left out, which hold 4,044 of the 5,597 rows counted (72.25 %). Where fewer than 10 rows have a usable price, `priced_listings` and the price statistics of the cell are left blank; likewise `area_priced_listings` and the price per square meter where fewer than 10 rows have a usable area.
- `omitted_cells_summary.csv` repeats these counts. The earlier count and map aggregates are unchanged.

## Coverage of the 5,597 records

- 5,597 sale and rental listing records, collected January 5 to March 4, 2026.
- Each row is the record of one listing: operation (sale or rent), the status the source gave it, property type and sector, asking price and currency, state, municipality (with its official INEGI code), neighborhood, postal code and coordinates, bedrooms, bathrooms and half bathrooms, parking spaces, built and land area, construction year, and the last-modification date the source holds.

## What Noctivel adds

- A short common vocabulary for property type.
- State names written as the 32 federal entities and, where the municipality is known, its official (INEGI) code.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags on prices, areas and rooms that look implausible, kept and flagged rather than corrected.
- Its own row identifier; no contact columns and no free text in this edition.

## Provenance

Listing facts collected January 5, 2026 to March 4, 2026 by Noctivel's own software from the website of a real-estate broker network operating in Mexico. The source took no part in the collection and does not endorse this dataset. The data was collected without an account or login, and without a license or agreement with the source. This edition carries no title, description or contact columns.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices held in the network's records, not the prices at which properties sold or rented; not a property valuation. They are in the listing's currency (MXN or USD) and are not converted.
- It is what the website returned to our software, not the market or the network's list of current offers, with no guarantee of completeness. Coverage by state is very uneven.
- The listing_status column says what the source marked at collection time: of the 5,597 records, 5,541 active and 56 with a purchase intention. It does not confirm that a listing was still available. The source gives no listing date.
- Where the source asks not to show the address, coordinates are rounded to two decimals (about 1 km) and flagged; where it asks not to show the price (32 records), the price is left empty.
- Values are as published: implausible prices, areas and rooms occur. They are flagged, not corrected; filter on the flag columns before computing averages.
- The exception: in 1 of the 5,597 records the price field held 10 or more digits, which is not a credible price; it was left empty and marked in flag_price_removed.
- One source: listings also published on other sites are not matched or removed.
- A fixed-date file, collected January 5 to March 4, 2026: there are no later deliveries and no price history.
- The sample is stratified and over-represents small states: it is not representative. Use it to see the data; use the aggregates, computed on all rows, for proportions and prices.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico broker-network listing records, network D: sample and aggregates. Version v2026.12.2.
