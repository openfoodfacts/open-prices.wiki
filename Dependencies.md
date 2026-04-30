## Open Food Facts

### OxF product DB

synced live with Redis. And daily syncs.

### SDKs

#### openfoodfacts-python

https://github.com/openfoodfacts/openfoodfacts-python
- to interact with the OFF API (auth, product fetching, product creation, getting taxonomies...)

#### openfoodfacts-webcomponents

github.com/openfoodfacts/openfoodfacts-webcomponents
- for the barcode scanner

### Taxonomies

- each "barcode product" has their categories (and labels & brands) synced 
- for "non-barcode product" price creation (categories, labels, origins) (see [open-prices-frontend/data](https://github.com/openfoodfacts/open-prices-frontend/tree/main/data)
- for the monthly challenges (categories & categories_full)
- for product creation

### Brand images

see https://github.com/openfoodfacts/brand-images

### Mobile integration

see https://github.com/openfoodfacts/openfoodfacts-dart

## External

### OpenStreetMap

Photon API, Nominatim lookup, storing Location objects

see https://github.com/openfoodfacts/open-prices/wiki/Location-search-&-lookup