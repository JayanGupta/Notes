# Airbnb

Complete data file: [`airbnb.sqlite`](airbnb.sqlite).

This is one SQLite database. Distinct source tables and variants are kept together without lossy joins. The `_sources` table records provenance, original column names, checksums and record counts. Exact duplicate source files share a data table.

| Table | Records |
|---|---:|
| `airbnb` | 14,456 |
| `airbnb_2` | 12,805 |
| `airbnb_v2` | 12,805 |

Open with SQLite or Python:

```python
import sqlite3
connection = sqlite3.connect("airbnb.sqlite")
print(connection.execute("SELECT name FROM sqlite_master WHERE type='table'").fetchall())
```

Distinct tables/variants are retained together without lossy joins.

Source collection: [Notes dataset snapshot](https://github.com/JayanGupta/Notes/tree/288b8a4cd0915d1077a45f79dfad61d8a6827987/datasets) and [HarshvardhanSingh-13/Datasets](https://github.com/HarshvardhanSingh-13/Datasets). Preserve source attribution and check the original dataset terms before reuse.
