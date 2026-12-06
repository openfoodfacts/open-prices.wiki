# Benchmark: receipt metadata prediction

## Context

Today, adding prices from a receipt in the frontend is a 2-step flow: first the proof with all its metadata (location, date, currency...), then the prices.

Proposed flow:
1. upload the receipt image as a draft proof (`POST /api/v1/proofs/drafts/upload`): the LLM receipt extraction runs on it
2. ask the user to confirm (or change) the predicted metadata: date, currency, location
3. then the prices (already pre-filled with the receipt items)

Question: are the predictions good enough to pre-fill these fields?

This page benchmarks the predictions against the values entered by the users, one field at a time: date, currency, total, number of prices, then location (the prediction is the store name & address, it needs to be matched with an Open Prices / OpenStreetMap location).

## Dataset

- `ProofPrediction` of type `RECEIPT_EXTRACTION` (Gemini), with `schema_version` 2.0 or 2.1 (the older predictions don't have the currency, and are not representative of the current prompt)
- on non-draft `RECEIPT` proofs
- ground truth: the proof field (`date`, `currency`, `receipt_price_total`, `receipt_price_count`), entered by the user. The LLM doesn't see it (the prediction only uses the image). Users can make mistakes too, so some "wrong" predictions may actually be user errors: check the examples.

The scripts run in the Django shell (`python manage.py shell`), without external calls. They print markdown tables (to paste in the Results sections). `SINCE` (at the top) limits the run to the predictions created since a given date.

## Date

Categories:
- `exact`: same date
- `empty`: no date predicted
- `invalid`: not a valid `YYYY-MM-DD` date
- `day_month_swap`: day and month swapped (ex: 2025-03-04 instead of 2025-04-03)
- `off_by_1_day`
- `wrong_year`: same day & month, different year
- `other`

<details>
<summary>Script</summary>

```python
from collections import Counter, defaultdict
from datetime import date

from open_prices.proofs import constants as proof_constants
from open_prices.proofs.models import ProofPrediction

SINCE = None  # only predictions created since this date, ex: "2026-06-01"
SCHEMA_VERSIONS = ["2.0", "2.1"]
TOP_COUNTRIES = 10
EXAMPLES_PER_KIND = 5
KINDS = ["exact", "empty", "invalid", "day_month_swap", "off_by_1_day", "wrong_year", "other"]


def classify(predicted, actual):
    if not predicted:
        return "empty"
    try:
        predicted = date.fromisoformat(str(predicted).strip())
    except ValueError:
        return "invalid"
    if predicted == actual:
        return "exact"
    if (predicted.day, predicted.month) == (actual.month, actual.day):
        return "day_month_swap"
    if abs((predicted - actual).days) == 1:
        return "off_by_1_day"
    if (predicted.month, predicted.day) == (actual.month, actual.day):
        return "wrong_year"
    return "other"


predictions = ProofPrediction.objects.filter(
    type=proof_constants.PROOF_PREDICTION_RECEIPT_EXTRACTION_TYPE,
    proof__type=proof_constants.TYPE_RECEIPT,
    proof__draft=False,
    proof__date__isnull=False,
    data__schema_version__in=SCHEMA_VERSIONS,
).select_related("proof__location")
if SINCE:
    predictions = predictions.filter(created__date__gte=SINCE)

version_stats = defaultdict(Counter)
country_stats = defaultdict(Counter)
examples = defaultdict(list)
for prediction in predictions.iterator():
    proof = prediction.proof
    location = proof.location
    country = (location.osm_address_country_code if location else None) or "(no country)"
    predicted = prediction.data.get("date")
    kind = classify(predicted, proof.date)
    for group in [prediction.data.get("schema_version"), "all"]:
        version_stats[group][kind] += 1
    country_stats[country][kind] += 1
    if kind not in ["exact", "empty"] and len(examples[kind]) < EXAMPLES_PER_KIND:
        examples[kind].append((proof.id, predicted, str(proof.date)))


def print_table(title, first_column, rows):
    print(f"\n#### {title}\n")
    print(f"|{first_column}|total|" + "|".join(KINDS) + "|")
    print("|-" * (len(KINDS) + 2) + "|")
    for name, counter in rows:
        total = sum(counter.values())
        print(f"|{name}|{total}|" + "|".join(f"{counter[kind] / total:.0%}" for kind in KINDS) + "|")


countries = sorted(country_stats.items(), key=lambda x: -sum(x[1].values()))
country_rows = countries[:TOP_COUNTRIES]
others = sum((counter for _, counter in countries[TOP_COUNTRIES:]), Counter())
if others:
    country_rows.append(("others", others))

print(f"Run on {date.today()}, SINCE={SINCE}")
print_table("Per schema version", "version", [(v, version_stats[v]) for v in SCHEMA_VERSIONS + ["all"] if version_stats[v]])
print_table("Per country (all versions)", "country", country_rows)
print("\n#### Examples (proof id, predicted, user)\n")
for kind in KINDS:
    if examples[kind]:
        print(f"- {kind}: {examples[kind]}")
```

</details>

### Results

#### 2026-12-05 (all predictions)

|version|total|exact|empty|invalid|day_month_swap|off_by_1_day|wrong_year|other|
|-|-|-|-|-|-|-|-|-|
|2.0|3270|54%|35%|0%|1%|2%|3%|6%|
|2.1|1432|54%|31%|0%|2%|2%|6%|6%|
|all|4702|54%|34%|0%|1%|2%|4%|6%|

<details>
<summary>Per country (all versions) & examples</summary>

|country|total|exact|empty|invalid|day_month_swap|off_by_1_day|wrong_year|other|
|-|-|-|-|-|-|-|-|-|
|FR|1632|61%|27%|0%|1%|3%|3%|6%|
|DE|794|44%|47%|0%|1%|1%|4%|4%|
|US|298|64%|29%|0%|0%|3%|2%|2%|
|SG|155|69%|2%|0%|6%|3%|10%|11%|
|PL|152|82%|12%|0%|1%|0%|4%|1%|
|ES|143|38%|55%|0%|0%|3%|1%|3%|
|IT|108|35%|52%|0%|1%|3%|4%|6%|
|RU|102|69%|16%|0%|0%|0%|4%|12%|
|BE|98|67%|17%|0%|3%|1%|3%|8%|
|GB|96|27%|65%|0%|1%|0%|2%|5%|
|others|1124|45%|40%|0%|1%|2%|5%|7%|

Examples (proof id, predicted, user):
- day_month_swap: (142967, '2026-01-11', '2026-11-01'), (69602, '2026-01-02', '2026-02-01'), (104703, '2026-03-04', '2026-04-03'), (108403, '2026-11-04', '2026-04-11'), (115638, '2020-06-06', '2026-06-06')
- off_by_1_day: (63565, '2026-01-15', '2026-01-16'), (63749, '2026-01-17', '2026-01-18'), (63754, '2026-01-17', '2026-01-18'), (63842, '2026-01-17', '2026-01-18'), (64440, '2026-01-22', '2026-01-23')
- wrong_year: (138074, '2023-09-28', '2026-09-28'), (141160, '2020-10-24', '2026-10-24'), (141263, '2023-10-25', '2026-10-25'), (142429, '2023-10-31', '2026-10-31'), (143850, '2020-11-05', '2026-11-05')
- other: (139353, '2021-08-31', '2026-10-05'), (139996, '2020-10-12', '2026-10-17'), (144190, '2023-11-08', '2026-11-06'), (144227, '2020-03-24', '2026-11-07'), (125774, '2026-07-30', '2026-08-14')

</details>

Observations:
- when a date is predicted, it's correct 82% of the time (54% / 66%). No improvement between 2.0 and 2.1.
- the main issue is `empty` (34%), very variable per country (GB 65%, ES 55%, IT 52%, DE 47% vs PL 12%, SG 2%). Hypotheses to check: the image is resized to 1024px (max side) before the LLM call, so the date (small, at the bottom of long receipts) may be unreadable; or the photo is cropped to the items.
- `wrong_year` (4%, 6% in 2.1): 2020 / 2023 predicted instead of 2026 (2-digit year misread, or LLM prior?). Could be fixed with a sanity check against the upload date (receipts are uploaded within days/weeks).
- `off_by_1_day`: all examples from January 2026, with the user date always 1 day after the predicted one: probably a user-side issue (upload date, or a timezone shift), to check on the images.
- `day_month_swap`: rare overall, but SG stands out (6%, plus 10% `wrong_year` and 11% `other`): local date format?
- script caveat: when day == month (ex: proof 115638, `2020-06-06` vs `2026-06-06`), a `wrong_year` is counted as `day_month_swap` (negligible impact).

## Currency

Categories:
- `exact`: same currency (ISO 4217 code)
- `empty`: no currency predicted
- `wrong`

<details>
<summary>Script</summary>

```python
from collections import Counter, defaultdict
from datetime import date

from open_prices.proofs import constants as proof_constants
from open_prices.proofs.models import ProofPrediction

SINCE = None  # only predictions created since this date, ex: "2026-06-01"
SCHEMA_VERSIONS = ["2.0", "2.1"]
TOP_COUNTRIES = 10
EXAMPLES_PER_KIND = 5
KINDS = ["exact", "empty", "wrong"]


def classify(predicted, actual):
    if not predicted:
        return "empty"
    if str(predicted).strip().upper() == actual:
        return "exact"
    return "wrong"


predictions = ProofPrediction.objects.filter(
    type=proof_constants.PROOF_PREDICTION_RECEIPT_EXTRACTION_TYPE,
    proof__type=proof_constants.TYPE_RECEIPT,
    proof__draft=False,
    proof__currency__isnull=False,
    data__schema_version__in=SCHEMA_VERSIONS,
).exclude(proof__currency="").select_related("proof__location")
if SINCE:
    predictions = predictions.filter(created__date__gte=SINCE)

version_stats = defaultdict(Counter)
country_stats = defaultdict(Counter)
examples = defaultdict(list)
for prediction in predictions.iterator():
    proof = prediction.proof
    location = proof.location
    country = (location.osm_address_country_code if location else None) or "(no country)"
    predicted = prediction.data.get("currency")
    kind = classify(predicted, proof.currency)
    for group in [prediction.data.get("schema_version"), "all"]:
        version_stats[group][kind] += 1
    country_stats[country][kind] += 1
    if kind not in ["exact", "empty"] and len(examples[kind]) < EXAMPLES_PER_KIND:
        examples[kind].append((proof.id, predicted, proof.currency))


def print_table(title, first_column, rows):
    print(f"\n#### {title}\n")
    print(f"|{first_column}|total|" + "|".join(KINDS) + "|")
    print("|-" * (len(KINDS) + 2) + "|")
    for name, counter in rows:
        total = sum(counter.values())
        print(f"|{name}|{total}|" + "|".join(f"{counter[kind] / total:.0%}" for kind in KINDS) + "|")


countries = sorted(country_stats.items(), key=lambda x: -sum(x[1].values()))
country_rows = countries[:TOP_COUNTRIES]
others = sum((counter for _, counter in countries[TOP_COUNTRIES:]), Counter())
if others:
    country_rows.append(("others", others))

print(f"Run on {date.today()}, SINCE={SINCE}")
print_table("Per schema version", "version", [(v, version_stats[v]) for v in SCHEMA_VERSIONS + ["all"] if version_stats[v]])
print_table("Per country (all versions)", "country", country_rows)
print("\n#### Examples (proof id, predicted, user)\n")
for kind in KINDS:
    if examples[kind]:
        print(f"- {kind}: {examples[kind]}")
```

</details>

### Results

#### 2026-12-05 (all predictions)

|version|total|exact|empty|wrong|
|-|-|-|-|-|
|2.0|3270|94%|5%|1%|
|2.1|1432|90%|9%|1%|
|all|4702|93%|6%|1%|

<details>
<summary>Per country (all versions) & examples</summary>

|country|total|exact|empty|wrong|
|-|-|-|-|-|
|FR|1632|98%|1%|0%|
|DE|794|98%|2%|0%|
|US|298|98%|1%|0%|
|SG|155|100%|0%|0%|
|PL|152|96%|4%|0%|
|ES|143|96%|4%|0%|
|IT|108|93%|7%|0%|
|RU|102|100%|0%|0%|
|BE|98|94%|6%|0%|
|GB|96|97%|3%|0%|
|others|1124|77%|20%|3%|

Examples (proof id, predicted, user):
- wrong: (144227, 'RUB', 'KZT'), (64273, 'EUR', 'CHF'), (134387, 'EUR', 'ADP'), (77443, 'USD', 'CAD'), (115747, 'BGN', 'EUR')

</details>

Observations:
- 93% exact, only 1% wrong: good enough to pre-fill.
- `empty` mostly in the smaller countries (`others`: 20% empty, 3% wrong), vs 93-100% exact in the top 10 countries. Slightly more `empty` in 2.1 (9% vs 5%).
- `wrong` examples: ambiguous symbols (`$`: USD vs CAD, RUB vs KZT on a Cyrillic receipt, EUR vs CHF), which the location country would solve; user errors (`ADP`, the Andorran peseta, replaced by the euro in 2002); the Bulgarian euro changeover on 2026-01-01 (BGN vs EUR, receipts showing both).
- in the new flow: pre-fill with the prediction, and check it against the location country once the location is chosen.

## Total

Part A: the predicted `total_price` vs the user `receipt_price_total` ("Total amount" in the proof form). Categories:
- `exact`: same total (± 0.01)
- `empty`: no total predicted (or not a number)
- `close`: within 5% (ex: total before / after a discount or a voucher)
- `wrong`

Part B: are the predicted items complete? The sum of the items `price_total` vs the predicted `total_price` (receipts with both). Categories:
- `match`: same amount (± 0.01)
- `items_sum_lower`: probably missing items
- `items_sum_higher`: duplicated items, or discounts not subtracted

<details>
<summary>Script</summary>

```python
from collections import Counter, defaultdict
from datetime import date
from decimal import Decimal, InvalidOperation

from open_prices.proofs import constants as proof_constants
from open_prices.proofs.models import ProofPrediction

SINCE = None  # only predictions created since this date, ex: "2026-06-01"
SCHEMA_VERSIONS = ["2.0", "2.1"]
TOP_COUNTRIES = 10
EXAMPLES_PER_KIND = 5
TOLERANCE = Decimal("0.01")
CLOSE_RATIO = Decimal("0.05")
KINDS = ["exact", "empty", "close", "wrong"]
ITEMS_KINDS = ["match", "items_sum_lower", "items_sum_higher"]


def to_decimal(value):
    if value is None or isinstance(value, bool) or str(value).strip() == "":
        return None
    try:
        return Decimal(str(value).strip())
    except InvalidOperation:
        return None


def classify(predicted, actual):
    if predicted is None:
        return "empty"
    diff = abs(predicted - actual)
    if diff <= TOLERANCE:
        return "exact"
    if diff <= CLOSE_RATIO * actual:
        return "close"
    return "wrong"


def classify_items(items_sum, total):
    if abs(items_sum - total) <= TOLERANCE:
        return "match"
    return "items_sum_lower" if items_sum < total else "items_sum_higher"


predictions = ProofPrediction.objects.filter(
    type=proof_constants.PROOF_PREDICTION_RECEIPT_EXTRACTION_TYPE,
    proof__type=proof_constants.TYPE_RECEIPT,
    proof__draft=False,
    data__schema_version__in=SCHEMA_VERSIONS,
).select_related("proof__location")
if SINCE:
    predictions = predictions.filter(created__date__gte=SINCE)

stats = {part: {"version": defaultdict(Counter), "country": defaultdict(Counter)} for part in ["total", "items"]}
examples = defaultdict(list)
for prediction in predictions.iterator():
    proof = prediction.proof
    data = prediction.data
    version = data.get("schema_version")
    location = proof.location
    country = (location.osm_address_country_code if location else None) or "(no country)"
    predicted_total = to_decimal(data.get("total_price"))
    # Part A: predicted total vs user total
    if proof.receipt_price_total is not None:
        kind = classify(predicted_total, proof.receipt_price_total)
        for group in [version, "all"]:
            stats["total"]["version"][group][kind] += 1
        stats["total"]["country"][country][kind] += 1
        if kind in ["close", "wrong"] and len(examples[kind]) < EXAMPLES_PER_KIND:
            examples[kind].append((proof.id, str(predicted_total), str(proof.receipt_price_total)))
    # Part B: items sum vs predicted total
    item_totals = [to_decimal(item.get("price_total")) for item in data.get("items") or []]
    item_totals = [item_total for item_total in item_totals if item_total is not None]
    if predicted_total is not None and item_totals:
        items_sum = sum(item_totals)
        kind = classify_items(items_sum, predicted_total)
        for group in [version, "all"]:
            stats["items"]["version"][group][kind] += 1
        stats["items"]["country"][country][kind] += 1
        if kind != "match" and len(examples[kind]) < EXAMPLES_PER_KIND:
            examples[kind].append((proof.id, str(items_sum), str(predicted_total), len(data.get("items") or [])))


def print_table(title, first_column, rows, kinds):
    print(f"\n#### {title}\n")
    print(f"|{first_column}|total|" + "|".join(kinds) + "|")
    print("|-" * (len(kinds) + 2) + "|")
    for name, counter in rows:
        total = sum(counter.values())
        print(f"|{name}|{total}|" + "|".join(f"{counter[kind] / total:.0%}" for kind in kinds) + "|")


def country_rows(country_stats):
    countries = sorted(country_stats.items(), key=lambda x: -sum(x[1].values()))
    rows = countries[:TOP_COUNTRIES]
    others = sum((counter for _, counter in countries[TOP_COUNTRIES:]), Counter())
    if others:
        rows.append(("others", others))
    return rows


print(f"Run on {date.today()}, SINCE={SINCE}")
for part, kinds, title in [("total", KINDS, "Total"), ("items", ITEMS_KINDS, "Items sum vs predicted total")]:
    version_stats = stats[part]["version"]
    print_table(f"{title}: per schema version", "version", [(v, version_stats[v]) for v in SCHEMA_VERSIONS + ["all"] if version_stats[v]], kinds)
    print_table(f"{title}: per country (all versions)", "country", country_rows(stats[part]["country"]), kinds)
print("\n#### Examples\n")
print(f"- total (proof id, predicted, user): close: {examples['close']}, wrong: {examples['wrong']}")
print(f"- items (proof id, items sum, predicted total, items count): lower: {examples['items_sum_lower']}, higher: {examples['items_sum_higher']}")
```

</details>

### Results

#### 2026-12-06 (all predictions)

Total:

|version|total|exact|empty|close|wrong|
|-|-|-|-|-|-|
|2.0|1081|89%|1%|7%|4%|
|2.1|466|82%|1%|10%|8%|
|all|1547|86%|1%|8%|5%|

Items sum vs predicted total:

|version|total|match|items_sum_lower|items_sum_higher|
|-|-|-|-|-|
|2.0|2945|80%|10%|10%|
|2.1|1310|81%|9%|10%|
|all|4255|80%|10%|10%|

<details>
<summary>Per country (all versions) & examples</summary>

Total:

|country|total|exact|empty|close|wrong|
|-|-|-|-|-|-|
|FR|578|89%|1%|5%|5%|
|DE|251|97%|0%|1%|2%|
|US|186|69%|2%|22%|7%|
|SG|153|85%|0%|13%|2%|
|BE|66|95%|0%|3%|2%|
|SE|62|97%|0%|3%|0%|
|(no country)|51|71%|2%|4%|24%|
|HR|37|100%|0%|0%|0%|
|NO|30|67%|0%|30%|3%|
|MY|24|79%|0%|17%|4%|
|others|109|78%|1%|7%|14%|

Items sum vs predicted total:

|country|total|match|items_sum_lower|items_sum_higher|
|-|-|-|-|-|
|FR|1480|85%|4%|10%|
|DE|709|87%|5%|8%|
|US|278|43%|50%|7%|
|SG|155|85%|8%|6%|
|PL|147|78%|4%|18%|
|ES|127|90%|9%|2%|
|RU|102|85%|14%|1%|
|(no country)|97|48%|10%|41%|
|BA|89|92%|6%|2%|
|BE|88|85%|7%|8%|
|others|983|77%|11%|12%|

Examples:
- total (proof id, predicted, user):
  - close: (139353, '108.34', '108.510'), (139996, '27310.0', '27318.000'), (141263, '58.85', '60.700'), (142429, '38705.0', '38785.000'), (143850, '170.95', '170.850')
  - wrong: (141160, '27485.0', '36294.000'), (144227, '16755.0', '37.000'), (127645, '54.49', '61.040'), (68714, '5.89', '6.860'), (69518, '41.05', '45.400')
- items (proof id, items sum, predicted total, items count):
  - lower: (139996, '24717.0', '27310.0', 29), (142429, '38185.0', '38705.0', 31), (143850, '158.90', '170.95', 52), (144017, '192.86', '193.1', 37), (145117, '73.00', '83.41', 41)
  - higher: (139353, '112.86', '108.34', 32), (140179, '66.23', '61.34', 23), (140263, '132.65', '132.53', 41), (141160, '29022.0', '27485.0', 32), (141263, '58.88', '58.85', 24)

</details>

Observations:
- total: only 1547 receipts with a user total (vs 4702 with a date): the field is often left empty.
- 86% exact, 1% empty, 8% close, 5% wrong: good enough to pre-fill. 2.1 lower than 2.0 (82% vs 89% exact): probably a different receipt mix (the 2.1 prompt change only concerns the item type).
- `close` high in US (22%), NO (30%), MY (17%), SG (13%): taxes (subtotal vs total with sales tax / GST / service tax) and cash rounding (Norway).
- `wrong` examples: 1-digit misreads on big amounts (KZT?), a user error (16755 vs 37), a few real misses.
- items sum: matches the predicted total for 80% of the receipts.
  - US: 50% `items_sum_lower`, expected (the sales tax is not an item)
  - long receipts with missing items (ex: proof 143850, 52 items, 12 missing in the sum): supports the image size hypothesis (resized to 1024px)
  - `items_sum_higher`: mostly small differences (rounding, discount lines not subtracted?). PL stands out (18%)
- the item count printed on the receipt (not extracted yet) could help detect the missing items.

## Number of prices

The user `receipt_price_count` ("Number of prices" in the proof form) counts the unique prices of the receipt. It's not extracted by the LLM, but could be computed from the predicted items. 2 rules:
- `A`: the number of items (`len(items)`, 1 price per line)
- `B`: the number of distinct (product, `price`, `price_per`), with product = `product_code`, else `category_tag`, else the normalized `product_name` (ex: the same product on 2 lines counts once)

Categories (for each rule): `exact`, `off_by_1`, `lower` (more than 1 below the user count), `higher` (more than 1 above).

Note: the number of products printed on some receipts (ex: "15 ARTICLES") is different: it counts the quantities (2 x milk = 2).

<details>
<summary>Script</summary>

```python
import re
import unicodedata
from collections import Counter, defaultdict
from datetime import date

from open_prices.proofs import constants as proof_constants
from open_prices.proofs.models import ProofPrediction

SINCE = None  # only predictions created since this date, ex: "2026-06-01"
SCHEMA_VERSIONS = ["2.0", "2.1"]
TOP_COUNTRIES = 10
EXAMPLES = 5
RULES = ["A", "B"]
KINDS = ["exact", "off_by_1", "lower", "higher"]


def normalize(value):
    value = unicodedata.normalize("NFKD", str(value or ""))
    value = "".join(c for c in value if not unicodedata.combining(c))
    return " ".join(re.sub(r"[^\w]+", " ", value.lower()).split())


def count_rule_b(items):
    keys = set()
    for item in items:
        product = item.get("product_code") or item.get("category_tag") or normalize(item.get("product_name"))
        keys.add((product, item.get("price"), item.get("price_per")))
    return len(keys)


def classify(predicted, actual):
    diff = predicted - actual
    if diff == 0:
        return "exact"
    if abs(diff) == 1:
        return "off_by_1"
    return "lower" if diff < 0 else "higher"


predictions = ProofPrediction.objects.filter(
    type=proof_constants.PROOF_PREDICTION_RECEIPT_EXTRACTION_TYPE,
    proof__type=proof_constants.TYPE_RECEIPT,
    proof__draft=False,
    proof__receipt_price_count__isnull=False,
    data__schema_version__in=SCHEMA_VERSIONS,
).select_related("proof__location")
if SINCE:
    predictions = predictions.filter(created__date__gte=SINCE)

version_stats = {rule: defaultdict(Counter) for rule in RULES}
country_stats = {rule: defaultdict(Counter) for rule in RULES}
examples = []
for prediction in predictions.iterator():
    proof = prediction.proof
    items = prediction.data.get("items") or []
    if not items:
        continue
    version = prediction.data.get("schema_version")
    location = proof.location
    country = (location.osm_address_country_code if location else None) or "(no country)"
    counts = {"A": len(items), "B": count_rule_b(items)}
    for rule in RULES:
        kind = classify(counts[rule], proof.receipt_price_count)
        for group in [version, "all"]:
            version_stats[rule][group][kind] += 1
        country_stats[rule][country][kind] += 1
    if len(examples) < EXAMPLES and proof.receipt_price_count not in counts.values():
        examples.append((proof.id, proof.receipt_price_count, counts["A"], counts["B"]))


def print_table(title, first_column, columns, rows):
    print(f"\n#### {title}\n")
    print(f"|{first_column}|total|" + "|".join(columns) + "|")
    print("|-" * (len(columns) + 2) + "|")
    for name, total, cells in rows:
        print(f"|{name}|{total}|" + "|".join(cells) + "|")


def percent(counter, kind):
    return f"{counter[kind] / sum(counter.values()):.0%}"


print(f"Run on {date.today()}, SINCE={SINCE}")
versions = [v for v in SCHEMA_VERSIONS + ["all"] if version_stats["A"][v]]
for rule in RULES:
    print_table(
        f"Rule {rule}: per schema version", "version", KINDS,
        [(v, sum(version_stats[rule][v].values()), [percent(version_stats[rule][v], kind) for kind in KINDS]) for v in versions],
    )
countries = sorted(country_stats["A"], key=lambda c: -sum(country_stats["A"][c].values()))
rows = [
    (c, sum(country_stats["A"][c].values()), [percent(country_stats[rule][c], kind) for rule in RULES for kind in ["exact", "off_by_1"]])
    for c in countries[:TOP_COUNTRIES]
]
others = {rule: sum((country_stats[rule][c] for c in countries[TOP_COUNTRIES:]), Counter()) for rule in RULES}
if others["A"]:
    rows.append(("others", sum(others["A"].values()), [percent(others[rule], kind) for rule in RULES for kind in ["exact", "off_by_1"]]))
print_table("Per country (all versions)", "country", ["A exact", "A off_by_1", "B exact", "B off_by_1"], rows)
print(f"\n#### Examples\n\n- both rules != user (proof id, user, A, B): {examples}")
```

</details>

### Results

#### 2026-12-06 (all predictions)

Rule A (`len(items)`):

|version|total|exact|off_by_1|lower|higher|
|-|-|-|-|-|-|
|2.0|1050|75%|13%|6%|6%|
|2.1|445|72%|13%|6%|8%|
|all|1495|74%|13%|6%|6%|

Rule B (distinct product & price):

|version|total|exact|off_by_1|lower|higher|
|-|-|-|-|-|-|
|2.0|1050|71%|17%|9%|2%|
|2.1|445|67%|14%|13%|7%|
|all|1495|70%|16%|10%|3%|

<details>
<summary>Per country (all versions) & examples</summary>

|country|total|A exact|A off_by_1|B exact|B off_by_1|
|-|-|-|-|-|-|
|FR|549|85%|7%|83%|9%|
|DE|232|60%|26%|58%|32%|
|US|191|42%|21%|45%|25%|
|SG|153|83%|17%|78%|18%|
|BE|65|85%|6%|35%|6%|
|SE|61|79%|16%|79%|18%|
|(no country)|48|85%|6%|85%|6%|
|HR|37|92%|8%|84%|16%|
|NO|30|60%|23%|53%|37%|
|MY|24|92%|4%|92%|4%|
|others|105|76%|4%|68%|10%|

Examples (both rules != user) (proof id, user, A, B): (77438, 7, 6, 6), (124102, 8, 7, 7), (132085, 5, 6, 6), (65531, 17, 20, 15), (65532, 19, 14, 14)

</details>

Observations:
- rule A wins: 74% exact (87% within ±1) vs 70% (86%) for rule B. The users count the lines, merging the same products (rule B) doesn't help.
- rule B is too aggressive (`lower` 10% vs 6%), especially in BE (35% exact vs 85%): probably items without name & price, merged into the same key.
- DE & NO (60% exact, ~25% off by 1): probably the deposit lines (Pfand / pant), extracted as items but not counted as prices by the users. US (42% exact): coupon / discount / tax lines.
- in the new flow: pre-fill "Number of prices" with `len(items)` (a backend `predicted_price_count`). Possible improvement: skip the deposit & discount lines.

## Location

The LLM doesn't predict a location, but the store details printed on the receipt: `store_name`, `store_address`, `store_postal_code`, `store_city_name`, `store_phone_number`. They need to be matched with a location. Proposed split:
- backend: rank the existing Open Prices locations (this script)
- frontend: fallback on the OpenStreetMap search (Photon), pre-filled with the predicted store name & city (script 2, later)

Dataset: same as above, restricted to the proofs with an OSM location (online locations excluded). Ground truth: the proof location, chosen by the user.

Part A: coverage, the share of predictions with a non-empty store field.

Part B: candidates & ranking:
- candidate lists:
  - `user`: the locations of the proofs uploaded by the same user before this one
    - note: all the proof types (receipts, price tags, shop imports). In production ([#1642](https://github.com/openfoodfacts/open-prices/pull/1642)), only the user's previous receipts are used: not measured here (in the script: add `type=proof_constants.TYPE_RECEIPT` to the user history query)
  - `nearby`: the OSM locations with the same postcode (spaces removed), or the same city if no postcode predicted. Only the locations created before the proof (otherwise the location created by this proof would always be found)
  - `user+nearby`: both
- score: name similarity (best of `osm_name` & `osm_brand` vs `store_name`, after lowercase / accents & punctuation removal; `difflib` ratio, at least 0.9 if one contains the other) + address bonus (up to 0.3: share of the `store_address` words found in `osm_display_name`). Ties: the most used location by the user first. No threshold.
- measures (share of receipts): `no_candidates`, `in_candidates` (= ceiling), `top1`, `top3`, and the average number of candidates

<details>
<summary>Script</summary>

```python
import difflib
import re
import unicodedata
from bisect import bisect_left
from collections import Counter, defaultdict
from datetime import date

from open_prices.locations import constants as location_constants
from open_prices.locations.models import Location
from open_prices.proofs import constants as proof_constants
from open_prices.proofs.models import Proof, ProofPrediction

SINCE = None  # only predictions created since this date, ex: "2026-06-01"
SCHEMA_VERSIONS = ["2.0", "2.1"]
TOP_COUNTRIES = 10
EXAMPLES = 5
FIELDS = ["store_name", "store_postal_code", "store_city_name", "store_address", "store_phone_number"]
CANDIDATE_LISTS = ["user", "nearby", "user+nearby"]
MEASURES = ["no_candidates", "in_candidates", "top1", "top3"]


def normalize(value):
    # lowercase, remove accents & punctuation (keeps non-latin scripts)
    value = unicodedata.normalize("NFKD", str(value or ""))
    value = "".join(c for c in value if not unicodedata.combining(c))
    return " ".join(re.sub(r"[^\w]+", " ", value.lower()).split())


def normalize_postcode(value):
    return re.sub(r"\s+", "", str(value or "")).upper()


# load the OSM locations (with their normalized fields), indexed by postcode & city
locations = {}
by_postcode = defaultdict(list)
by_city = defaultdict(list)
for location in Location.objects.filter(type=location_constants.TYPE_OSM).only(
    "id", "created", "osm_name", "osm_brand", "osm_display_name", "osm_address_postcode", "osm_address_city"
):
    location.names = [n for n in [normalize(location.osm_name), normalize(location.osm_brand)] if n]
    location.display_words = set(normalize(location.osm_display_name).split())
    locations[location.id] = location
    if postcode := normalize_postcode(location.osm_address_postcode):
        by_postcode[postcode].append(location)
    if city := normalize(location.osm_address_city):
        by_city[city].append(location)

# load the users' proof history: owner -> [(created, location_id)], sorted by date
user_history = defaultdict(list)
for owner, created, location_id in (
    Proof.objects.filter(location__type=location_constants.TYPE_OSM)
    .order_by("created")
    .values_list("owner", "created", "location_id")
):
    user_history[owner].append((created, location_id))


def name_score(store_name, location):
    best = 0
    for name in location.names:
        score = difflib.SequenceMatcher(None, store_name, name).ratio()
        if min(len(name), len(store_name)) >= 3 and (name in store_name or store_name in name):
            score = max(score, 0.9)
        best = max(best, score)
    return best


def score(location, store_name, address_words):
    bonus = 0.3 * sum(w in location.display_words for w in address_words) / len(address_words) if address_words else 0
    return (name_score(store_name, location) if store_name else 0) + bonus


predictions = ProofPrediction.objects.filter(
    type=proof_constants.PROOF_PREDICTION_RECEIPT_EXTRACTION_TYPE,
    proof__type=proof_constants.TYPE_RECEIPT,
    proof__draft=False,
    proof__location__type=location_constants.TYPE_OSM,
    data__schema_version__in=SCHEMA_VERSIONS,
).select_related("proof__location")
if SINCE:
    predictions = predictions.filter(created__date__gte=SINCE)

coverage_version = defaultdict(Counter)
coverage_country = defaultdict(Counter)
stats_version = {name: defaultdict(Counter) for name in CANDIDATE_LISTS}
stats_country = defaultdict(Counter)  # user+nearby only
examples = defaultdict(list)

for prediction in predictions.iterator():
    proof = prediction.proof
    data = prediction.data
    version = data.get("schema_version")
    country = proof.location.osm_address_country_code or "(no country)"
    # Part A: coverage
    for group, counter in [(version, coverage_version), ("all", coverage_version), (country, coverage_country)]:
        counter[group]["total"] += 1
        for field in FIELDS:
            counter[group][field] += bool(str(data.get(field) or "").strip())
    # Part B: candidates
    history = user_history[proof.owner][: bisect_left(user_history[proof.owner], (proof.created,))]
    user_counts = Counter(location_id for _, location_id in history)
    postcode = normalize_postcode(data.get("store_postal_code"))
    city = normalize(data.get("store_city_name"))
    pool = by_postcode.get(postcode, []) if postcode else by_city.get(city, []) if city else []
    candidates = {
        "user": {locations[i] for i in user_counts if i in locations},
        "nearby": {location for location in pool if location.created < proof.created},
    }
    candidates["user+nearby"] = candidates["user"] | candidates["nearby"]
    store_name = normalize(data.get("store_name"))
    address_words = normalize(data.get("store_address")).split()
    for name in CANDIDATE_LISTS:
        ranked = sorted(
            candidates[name],
            key=lambda location: (score(location, store_name, address_words), user_counts[location.id]),
            reverse=True,
        )
        ranked_ids = [location.id for location in ranked]
        result = {
            "no_candidates": not ranked_ids,
            "in_candidates": proof.location_id in ranked_ids,
            "top1": ranked_ids[:1] == [proof.location_id],
            "top3": proof.location_id in ranked_ids[:3],
        }
        groups = [(version, stats_version[name]), ("all", stats_version[name])]
        if name == "user+nearby":
            groups.append((country, stats_country))
        for group, counter in groups:
            counter[group]["total"] += 1
            counter[group]["candidates"] += len(ranked_ids)
            for measure in MEASURES:
                counter[group][measure] += result[measure]
        if name == "user+nearby" and len(examples["not_top1"]) < EXAMPLES and result["in_candidates"] and not result["top1"]:
            examples["not_top1"].append((proof.id, data.get("store_name"), ranked[0].osm_name, proof.location.osm_name))
        if name == "user+nearby" and len(examples["not_in_candidates"]) < EXAMPLES and ranked_ids and not result["in_candidates"]:
            examples["not_in_candidates"].append((proof.id, data.get("store_name"), data.get("store_postal_code"), ranked[0].osm_name, proof.location.osm_name, proof.location.osm_address_postcode))


def country_rows(stats):
    countries = sorted(stats.items(), key=lambda x: -x[1]["total"])
    rows = countries[:TOP_COUNTRIES]
    others = sum((counter for _, counter in countries[TOP_COUNTRIES:]), Counter())
    if others:
        rows.append(("others", others))
    return rows


def print_table(title, first_column, rows, columns, avg_candidates=False):
    print(f"\n#### {title}\n")
    print(f"|{first_column}|total|" + "|".join(columns) + ("|avg candidates|" if avg_candidates else "|"))
    print("|-" * (len(columns) + 2 + avg_candidates) + "|")
    for name, counter in rows:
        total = counter["total"]
        cells = [f"{counter[column] / total:.0%}" for column in columns]
        if avg_candidates:
            cells.append(f"{counter['candidates'] / total:.1f}")
        print(f"|{name}|{total}|" + "|".join(cells) + "|")


versions = [v for v in SCHEMA_VERSIONS + ["all"] if coverage_version[v]["total"]]
print(f"Run on {date.today()}, SINCE={SINCE}")
print_table("Coverage: per schema version", "version", [(v, coverage_version[v]) for v in versions], FIELDS)
print_table("Coverage: per country (all versions)", "country", country_rows(coverage_country), FIELDS)
for name in CANDIDATE_LISTS:
    print_table(f"Candidates `{name}`: per schema version", "version", [(v, stats_version[name][v]) for v in versions], MEASURES, avg_candidates=True)
print_table("Candidates `user+nearby`: per country (all versions)", "country", country_rows(stats_country), MEASURES, avg_candidates=True)
print("\n#### Examples (`user+nearby`)\n")
print(f"- in candidates but not top1 (proof id, store_name, top1 osm_name, user osm_name): {examples['not_top1']}")
print(f"- not in candidates (proof id, store_name, store_postal_code, top1 osm_name, user osm_name, user osm_postcode): {examples['not_in_candidates']}")
```

</details>

### Results

#### 2026-12-05 (all predictions)

Coverage:

|version|total|store_name|store_postal_code|store_city_name|store_address|store_phone_number|
|-|-|-|-|-|-|-|
|2.0|3225|86%|57%|77%|73%|47%|
|2.1|1400|85%|57%|78%|74%|44%|
|all|4625|86%|57%|77%|73%|46%|

Candidates:

|candidates|version|total|no_candidates|in_candidates|top1|top3|avg candidates|
|-|-|-|-|-|-|-|-|
|`user`|2.0|3225|18%|63%|50%|57%|59.6|
|`user`|2.1|1400|14%|68%|57%|63%|44.4|
|`user`|all|4625|17%|64%|52%|59%|55.0|
|`nearby`|2.0|3225|43%|40%|37%|39%|12.0|
|`nearby`|2.1|1400|39%|47%|43%|46%|11.6|
|`nearby`|all|4625|42%|42%|39%|42%|11.9|
|`user+nearby`|2.0|3225|14%|65%|51%|58%|67.0|
|`user+nearby`|2.1|1400|11%|70%|58%|64%|52.6|
|`user+nearby`|all|4625|13%|66%|53%|60%|62.7|

<details>
<summary>Per country (all versions) & examples</summary>

Coverage:

|country|total|store_name|store_postal_code|store_city_name|store_address|store_phone_number|
|-|-|-|-|-|-|-|
|FR|1632|89%|60%|81%|72%|69%|
|DE|794|89%|85%|87%|86%|35%|
|US|298|89%|65%|81%|79%|62%|
|SG|155|100%|96%|94%|99%|66%|
|PL|152|94%|95%|95%|95%|7%|
|ES|143|86%|38%|61%|71%|35%|
|IT|108|78%|43%|65%|66%|26%|
|RU|102|92%|35%|55%|55%|3%|
|BE|98|90%|82%|87%|83%|61%|
|GB|96|84%|22%|54%|52%|17%|
|others|1047|73%|25%|64%|60%|27%|

Candidates `user+nearby`:

|country|total|no_candidates|in_candidates|top1|top3|avg candidates|
|-|-|-|-|-|-|-|
|FR|1632|9%|70%|57%|65%|137.3|
|DE|794|14%|62%|46%|51%|33.8|
|US|298|10%|81%|78%|81%|38.9|
|SG|155|1%|84%|79%|81%|25.4|
|PL|152|10%|62%|48%|59%|23.5|
|ES|143|24%|49%|41%|48%|4.0|
|IT|108|32%|36%|32%|36%|3.4|
|RU|102|5%|73%|47%|58%|12.4|
|BE|98|12%|70%|54%|70%|29.5|
|GB|96|33%|48%|43%|46%|7.6|
|others|1047|18%|63%|49%|55%|13.4|

Examples (`user+nearby`):
- in candidates but not top1 (proof id, store_name, top1 osm_name, user osm_name): (139996, "ТОО 'Скиф Трейд'", 'Виола', 'Small'), (140179, 'Alphamega', 'Metro', 'ΆλφαΜέγα'), (141160, 'ТОО Скиф Трейд', 'Спортмастер', 'Small'), (141263, 'E.Leclerc DRIVE', 'E.Leclerc Drive', 'E.Leclerc Drive'), (142429, 'ТОО ОНИКС ТРЕЙД', 'Спортмастер', 'Small')
- not in candidates (proof id, store_name, store_postal_code, top1 osm_name, user osm_name, user osm_postcode): (140263, 'H.market', '93600', 'Intermarché', 'H Market', '93600'), (142967, 'Lidl', '95037', 'Aldi', 'Lidl', '95037'), (143760, 'SUPER U', '71110', 'Super U', 'Super U', '71110'), (144821, 'Lidl', '53100', 'Rue du Prieuré de Berne', 'Lidl', '53100'), (145192, 'NOZ', '71600', 'Netto', 'NOZ', '71600')

</details>

Observations:
- coverage: store name 86%, city 77%, address 73%, postcode 57%, phone 46%. Much lower postcode coverage in GB, RU, ES, IT (22-43%).
- `user+nearby`: the right location is top1 for 53% of the receipts, top3 for 60% (2.1: 58% / 64%).
- when the right location is in the candidates (66%), the ranking works well: top1 80% of the time, top3 91%.
- the user history does most of the work (`user` top1 52% vs `nearby` 39%).
- per country: US & SG ~78% top1; IT, GB, ES the weakest (32-43% top1, 24-33% `no_candidates`: fewer OP locations, few postcodes predicted).
- not in candidates (34%): the examples are all first visits (the location has the predicted name & postcode, but was created by this proof, so didn't exist before). Expected: the OSM search fallback would cover them. Not measured yet: the share of first visits (= the real ceiling of the backend matching).
- ranking failures:
  - legal company name on the receipt ("ТОО Скиф Трейд" for the "Small" shop): no name similarity possible, the user history should win when all the name scores are low
  - different scripts ("Alphamega" vs "ΆλφαΜέγα"): transliterate before comparing
  - several locations with the same name ("E.Leclerc Drive"): only the address can separate them
- many candidates on average (63, 137 in FR: big cities / postcodes, power users), but fine for a "choose among the top 3" UI.

## Next steps

- location script 1, v2: measure the share of first visits; fall back on the user history when all the name scores are low; transliterate the names
- location script 2: the OpenStreetMap search (Photon) from the predicted store name & city, on a sample (to be planned)
- prompt / schema 2.2 (to measure with these scripts): `null` instead of empty strings, larger image (empty dates, missing items on long receipts), extract the item count printed on the receipt (& maybe the subtotal / taxes)
- number of prices: backend `predicted_price_count` = `len(items)` (rule A), maybe without the deposit & discount lines
