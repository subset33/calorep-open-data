# Calosplit public food catalogue

Download the machine-readable public food data for the November 25 and November 27 Calosplit catalogues. The November 25 snapshot matches the licensed profiles in iOS build 63. [Download the catalogue ZIP](https://github.com/subset33/calorep-open-data/releases/latest/download/calorep-food-catalogue.zip).

## Sources and licences

Contains information from [Open Food Facts](https://world.openfoodfacts.org/data). The database and Calosplit’s Open Food Facts-derived catalogue are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Individual Open Food Facts contents are available under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). The underlying Open Food Facts snapshot dates from 23 October 2026. Brand names identify products.

In build 63, 50 generic profiles use [ANSES, Ciqual 2025 food composition table](https://doi.org/10.57745/RDMHWY), data version 3 November 2025, published 19 November 2025. These values are available under the [French Open Licence 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2018/11/open-licence.pdf). Three additional legacy composition profiles use public-domain reference data. Calosplit derives tracked energy from the recorded macronutrients. Profile-level source URLs for these 53 records are in `generics/composition-sources.json`.

## Catalogues in this archive

The main `generics/` and `catalog-*.json` files match the public subset of the November 25 catalogue in build 63. The `2026-11-27/` directory supplies a complete updated snapshot for the same public subset in generation `it-generic-manual-v7-20261127`. The latter contains 36 manually curated profiles, 14 Ciqual profiles, three legacy public-domain profiles and 3,438 Open Food Facts profiles. Both snapshots retain stable food identities. For revised foods, `legacyIds` points back to earlier immutable profile revisions. The newer directory includes its own manifest, profile source credits, translations, portion associations, and machine-readable changes. The shared barcode, editorial and extended files apply to both editions.

## Files

- `generics/metadata.json.gz` contains all 3,438 Open Food Facts-derived nutrition profiles in this generation, all 50 Ciqual profiles and all three USDA profiles. It includes their current names, families, variants, aliases and selection metadata. Join food IDs to the variant IDs in each family. `generics/manifest.json` records counts and the compressed file hash. `generics/changes.json` identifies the 27 added and nine retired profiles in this public scope since the preceding generation.
- `catalog-localization.json` contains the current labels, aliases and canonical mappings for the included profiles and families, in seven languages.
- `catalog-portion-mappings.json` gives the current associations between included profiles and portion rule IDs and links to the original reference for each rule. The reference weights and multilingual household measure descriptions have separate sources and are outside this snapshot. The association file identifies the previous public release and member to which its rule IDs refer.
- `barcodes/` and `barcode-portions/` contain the hosted Open Food Facts barcode catalogue and its barcode-specific servings. They cover 2,844,381 barcode records and 1,331,378 barcode portions.
- `editorial/` and `extended/` contain the underlying Open Food Facts editorial and extended datasets. These two datasets and both barcode datasets are byte-for-byte copies of the corresponding files in the [7 November release](https://github.com/subset33/calorep-open-data/releases/tag/catalogue-2026-11-07-portions). Each directory has its original manifest, counts and part hashes.
- `SHA256SUMS` covers the included data and documentation.

## Scope of the public download

Twelve additional generic nutrition records used in build 63 are outside this distribution: one sourced to the Indian Food Composition Tables and eleven sourced to manufacturer labels. Their nutrition profiles and associated profile translations are excluded. The public archive contains the source data and labels for the licensed profiles. It excludes mixed-source precompiled search indexes, third-party reference portion measurements, food photographs, app binaries and user data. Licence statements apply to the sources identified above; this download grants no rights in third-party trademarks or packaging artwork.

## Row formats

Most large tables are split into gzip-compressed JSON arrays, with columns in the order below. Source product IDs link editorial records to extended representatives.

- editorial/groups: id, name, family_id, preparation, storage, product_count
- editorial/products: id, group_id, name, brand, language, basis, calories_milli, protein_mg, carbs_mg, fat_mg, url
- editorial/documents: id, group_id, product_id, name, brand
- editorial/brands: norm, name, support
- extended/representatives: id, identity_key, group_id, family_id, preparation, storage, basis, source_id, calories_milli, support, kind, legacy_id
- extended/links: group_id, brand_scope, food_id

Nutrition fields with a milli suffix use thousandths of the named unit; protein, carbohydrate and fat use milligrams. Basis is recorded at the row level.
