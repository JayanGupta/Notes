# Swiggy Restaurants

Complete data file: [`swiggy_restaurants.sqlite`](swiggy_restaurants.sqlite).

This is one SQLite database. Distinct source tables and variants are kept together without lossy joins. The `_sources` table records provenance, original column names, checksums and record counts. Exact duplicate source files share a data table.

| Table | Records |
|---|---:|
| `rest_json_zip_rest` | 623 |
| `restaurants` | 61,425 |
| `swiggy_csv_zip_swiggy` | 148,541 |

Open with SQLite or Python:

```python
import sqlite3
connection = sqlite3.connect("swiggy_restaurants.sqlite")
print(connection.execute("SELECT name FROM sqlite_master WHERE type='table'").fetchall())
```

Distinct tables/variants are retained together without lossy joins.

Source collection: [Notes dataset snapshot](https://github.com/JayanGupta/Notes/tree/288b8a4cd0915d1077a45f79dfad61d8a6827987/datasets) and [HarshvardhanSingh-13/Datasets](https://github.com/HarshvardhanSingh-13/Datasets). Preserve source attribution and check the original dataset terms before reuse.
