## Update locations

For instance if you add a new field, and want to update all existing locations. Example: following [this PR](https://github.com/openfoodfacts/open-prices/pull/296)

```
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