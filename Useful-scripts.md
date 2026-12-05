## Prices

### Count

```
Price.objects.filter(owner=username).count()
```

### Prices per source

```
from collections import Counter
from datetime import datetime, date

Counter(Price.objects.values_list("source", flat=True))

// today
Counter(Price.objects.filter(created__date=date.today()).values_list("source", flat=True))
```

### Delete duplicate prices

- price duplicates from mobile (Smoothie)
- ignore duplicates receipt/GDPR
- also deletes proofs (if the proof had only 1 price, the duplicate that will be deleted)

```
from open_prices.proofs import constants as proof_constants

DUPLICATE_FIELDS = ["product_code", "location_id", "date", "price", "currency"]
for user in User.objects.all():
    user_prices = list()

    for price in Price.objects.select_related("proof").filter(owner=user.user_id, source__contains="Smoothie", proof__type__in=proof_constants.TYPE_SINGLE_SHOP_LIST).order_by("created"):
        res = next((p for p in user_prices if all(getattr(p, duplicate_field) == getattr(price, duplicate_field) for duplicate_field in DUPLICATE_FIELDS)), None)
        if res:
            if price.proof.prices.count() == 1:
                print("deleting proof", price.proof.id)
                price.proof.delete()
            print(user.user_id, "/ duplicate", price.id)
            price.delete()
        else:
            user_prices.append(price)
```

### Fix proofs without locations

```
for proof in Proof.objects.exclude(type="GDPR_REQUEST").filter(location=None):
   if proof.prices.count():
      proof_prices_location_list = list(proof.prices.values_list("location", flat=True).distinct())
      if len(proof_prices_location_list) == 1:
         location = proof.prices.first().location
         proof.location_osm_id = location.osm_id
         proof.location_osm_type = location.osm_type
         proof.save()
      else:
         print("different locations", proof, proof.prices.count(), proof_prices_location_list)

// run afterwards
for location in Location.objects.all():
    location.update_price_count()
```

### Fix proofs without date

```
for proof in Proof.objects.exclude(type="GDPR_REQUEST").filter(date=None):
   if proof.prices.count():
      proof_prices_date_list = list(proof.prices.values_list("date", flat=True).distinct())
      if len(proof_prices_date_list) == 1:
         proof.date = proof_prices_date_list[0]
         proof.save()
      else:
         print("different dates", proof, proof.prices.count(), proof_prices_date_list)
```

### Fix proofs without currency

```
for proof in Proof.objects.exclude(type="GDPR_REQUEST").filter(currency=None):
   if proof.prices.count():
      proof_prices_currency_list = list(proof.prices.values_list("currency", flat=True).distinct())
      if len(proof_prices_currency_list) == 1:
         proof.currency = proof_prices_currency_list[0]
         proof.save()
      else:
         print("different currencies", proof, proof.prices.count(), proof_prices_currency_list)
```

## Products

### Count

```
// product in OFF DB
Price.objects.filter(owner=u).values_list("product_id", flat=True).distinct().count()
// product code (product in OFF DB + product not found)
Price.objects.filter(owner=u).values_list("product_code", flat=True).distinct().count()
// product category_tag
Price.objects.filter(owner=u).values_list("category_tag", flat=True).distinct().count()
```

### Prices per category

```
from collections import Counter
Price.objects.filter(type="CATEGORY").count()
Counter(Price.objects.filter(type="CATEGORY").values_list("category_tag", flat=True))
```

### Top products without source

```
for product in Product.objects.filter(source=None).exclude(code__startswith=0, code__startswith=2).order_by("-price_count")[:50]:
    print(product.code, product.price_count)
```

### Invalid barcodes

```
import openfoodfacts

count = 0
for product_code in Product.objects.filter(source=None).values_list("code", flat=True):
    if not openfoodfacts.barcode.has_valid_check_digit(product_code):
        count += 1

for product in Product.objects.prefetch_related("prices").filter(prices__isnull=False):
    if not openfoodfacts.barcode.has_valid_check_digit(product.code):
        print(product.id, product.code)
```

## Locations

### Count

```
Price.objects.filter(owner=username).values_list("location_id", flat=True).distinct().count()
```

### Fix a location

Useful to update a location if the user did a mistake (goal: replace this with allowing a user to edit it)
- first get the ids of the old & the new locations

```
// Django
for proof in Proof.objects.filter(location_id=<old_location_id>):
    proof.update_location(<new_location_osm_id>, <new_location_osm_type>)
    # proof's prices will be updated in the post_save signal

// SQL
// example : old location is 593, new location is 46
update prices set location_id = 46, location_osm_id = 5406986218 where owner = 'user' and location_id = 593 and date = '2024-06-27';
update proofs set location_id = 46, location_osm_id = 5406986218 where owner = 'user' and location_id = 593 and date = '2024-06-27';
// also update the location price_count
update locations set price_count = ? where id = 593;
update locations set price_count = ? where id = 46;
```

### Update all locations

For instance if you add a new field, and want to update all the existing locations. Example: following [this PR](https://github.com/openfoodfacts/open-prices/pull/296)

```
// Django
from open_prices.locations.models import Location
// TODO


// FastAPI (old)
import time
from app.crud import get_locations, update_location
from app.db import session
from app.models import Location
from app.utils import fetch_location_openstreetmap_details

Location.__table__.columns.keys()

db = session()
db_locations = get_locations(db=db)

for index, db_location in enumerate(db_locations):
    if not db_location[0].osm_tag_key:
        location_openstreetmap_details = fetch_location_openstreetmap_details(location=db_location[0])
        if location_openstreetmap_details:
            update_location(db, location=db_location[0], update_dict=location_openstreetmap_details)
            print(index, "updated", db_location[0].id)
            if index % 10 == 0:
                time.sleep(1)
```

## Proofs

### Count

```
Proof.objects.filter(owner=username).count()
```

## History

See https://openfoodfacts.github.io/open-prices/topics/history/

### Items with history

```
from collections import Counter

Proof.history.count()

Counter(Proof.history.values_list("history_type", flat=True))

proof_with_history_id_list = set(Proof.history.filter(history_type="~").values_list("id", flat=True))
```

### Loop on history

https://madil.in/going-through-historical-changes-with-django-simple-history/

```
from itertools import tee

def pair_iterable_for_delta_changes(iterable):
    a, b = tee(iterable)
    next(b, None)
    return zip(a,b)

for proof in Proof.objects.filter(id__in=proof_with_history_id_list):
    proof_iterator = proof.history.all().order_by("history_date").iterator()
    for old_record, new_record in pair_iterable_for_delta_changes(proof_iterator):
        delta = new_record.diff_against(old_record)
        print(proof.id, proof.history.count(), old_record.history_date, new_record.history_date, [change for change in delta.changes])
```


## JSONL data dumps

### Download and import a data dump

```
// Django
from openfoodfacts import Flavor
from open_prices.common import openfoodfacts as common_openfoodfacts

common_openfoodfacts.import_product_db(flavor=Flavor.opf)
common_openfoodfacts.import_product_db(flavor=Flavor.off, obsolete=True)
common_openfoodfacts.import_product_db(flavor=Flavor.off, obsolete=True, force_update=True)

// curl
curl https://world.openproductsfacts.org/data/openproductfacts-products.jsonl.gz  --output openproductfacts-products.jsonl.gz
```

### Full resync, streaming the data dumps (no disk space needed)

`import_product_db` downloads the whole dump before importing it, but the OFF dump (~14 GB gz) doesn't fit on the server disk. This variant streams the dumps from the OxF static servers and decompresses them on the fly (nothing saved to disk). If the connection drops, it resumes at the same byte.

Start tmux and the shell

```
tmux new -s resync
docker exec -it open_prices-api-1 uv run python manage.py shell_plus
```

Helpers block

```
import json
import time
import zlib
import requests
from openfoodfacts import DatasetType, Environment, Flavor
from openfoodfacts.dataset import DATASET_FILE_NAMES
from openfoodfacts.utils import URLBuilder, http_session
from open_prices.common import openfoodfacts as common_openfoodfacts

def stream_jsonl(url):
    # resume at the same byte (HTTP Range) with the same decompressor if the connection drops
    decompressor = zlib.decompressobj(16 + zlib.MAX_WBITS)
    offset = 0
    buffer = b""
    while True:
        try:
            with http_session.get(url, headers={"Range": f"bytes={offset}-"}, stream=True, timeout=120) as response:
                if response.status_code != 206:
                    raise RuntimeError(f"unexpected status {response.status_code}")
                for chunk in response.iter_content(1 << 20):
                    data = decompressor.decompress(chunk)
                    # multi-member gzip: start a new decompressor on the next member
                    while decompressor.eof and decompressor.unused_data:
                        rest = decompressor.unused_data
                        decompressor = zlib.decompressobj(16 + zlib.MAX_WBITS)
                        data += decompressor.decompress(rest)
                    offset += len(chunk)
                    buffer += data
                    *lines, buffer = buffer.split(b"\n")
                    for line in lines:
                        if line.strip():
                            yield json.loads(line)
            break
        except requests.RequestException as e:
            print(f"connection lost at byte {offset} ({e}), retrying in 10s")
            time.sleep(10)
    if buffer.strip():
        yield json.loads(buffer)

class StreamingProductDataset:
    # replaces openfoodfacts.ProductDataset in import_product_db: same interface, nothing saved to disk
    def __init__(self, flavor=Flavor.off, obsolete=False, **kwargs):
        file_name = DATASET_FILE_NAMES[flavor][DatasetType.jsonl]
        if obsolete:
            file_name = file_name.replace(".jsonl.gz", "_obsolete.jsonl.gz")
        self.url = f"{URLBuilder.static(flavor, Environment.org)}/data/{file_name}"
    def __iter__(self):
        return stream_jsonl(self.url)

common_openfoodfacts.ProductDataset = StreamingProductDataset

```

Then the imports (the patch only applies to this shell session):

```
common_openfoodfacts.import_product_db(flavor=Flavor.opff, force_update=True)
common_openfoodfacts.import_product_db(flavor=Flavor.obf, force_update=True)
common_openfoodfacts.import_product_db(flavor=Flavor.opf, force_update=True)
common_openfoodfacts.import_product_db(flavor=Flavor.off, force_update=True)
common_openfoodfacts.import_product_db(flavor=Flavor.off, obsolete=True, force_update=True)
```

Detach with `Ctrl+b` then `d`, and come back later with `tmux attach -t resync`

cleanup

```
from django.db import connection

with connection.cursor() as cursor:
    cursor.execute("VACUUM ANALYZE products")
```

### Check if a code is inside a data dump

The file is usually located in `/home/<user>/.cache/openfoodfacts/datasets/`

```
gzip -dk /home/<user>/.cache/openfoodfacts/datasets/openproductsfacts-products.jsonl.gz
grep -r 5702017582931 /home/<user>/.cache/openfoodfacts/datasets/openproductsfacts-products.jsonl
```

## Scheduled tasks

```
// get latest location OSM fetch
Task.objects.filter(func="open_prices.locations.tasks.fetch_and_save_data_from_openstreetmap").first().__dict__
```

## Moderation

### Wrong price

Loop and delete 1 by 1 one to have the pre/post signals working:
- price pre_delete: resets linked price_tags
- price post_delete: update counts

```
for price in Price.objects.filter(id__in=[X, Y, Z]):
  price.delete()
```

### Fix location

See https://github.com/openfoodfacts/open-prices/wiki/Useful-scripts#fix-a-location

### Absurd products

see https://github.com/openfoodfacts/open-prices/tree/main/open_prices/moderation