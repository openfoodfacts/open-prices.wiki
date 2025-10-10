## Links

- [django-simple-history](https://django-simple-history.readthedocs.io/en/stable/index.html)
- https://github.com/openfoodfacts/open-prices/issues/831

## Useuful scripts

### Items with history

```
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