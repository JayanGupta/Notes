# IMDB Movies

## Main dataset

Original data file: [`movies.csv`](movies.csv).

Rows: **19,808**. Columns: **14**.

This file is restored byte-for-byte from the original dataset collection.

## Alternative SQLite database

The existing database is preserved unchanged at [`alternatively/imdb_movies.sqlite`](alternatively/imdb_movies.sqlite). It also retains the additional tables and variants listed below.

This is one SQLite database. Distinct source tables and variants are kept together without lossy joins. The `_sources` table records provenance, original column names, checksums and record counts. Exact duplicate source files share a data table.

| Table | Records |
|---|---:|
| `basic_member_info` | 4,302 |
| `basic_movie_info` | 250 |
| `cast` | 3,835 |
| `directors` | 177 |
| `genre` | 21 |
| `members` | 4,302 |
| `person_movie_specific` | 4,302 |
| `person_role_specific` | 4,302 |
| `writters` | 436 |
| `year` | 86 |
| `year_2` | 86 |
| `movies` | 19,808 |
| `top_250` | 250 |

Open with SQLite or Python:

```python
import sqlite3
connection = sqlite3.connect("alternatively/imdb_movies.sqlite")
print(connection.execute("SELECT name FROM sqlite_master WHERE type='table'").fetchall())
```

Distinct tables/variants are retained together without lossy joins.

Source collection: [Notes dataset snapshot](https://github.com/JayanGupta/Notes/tree/288b8a4cd0915d1077a45f79dfad61d8a6827987/datasets) and [HarshvardhanSingh-13/Datasets](https://github.com/HarshvardhanSingh-13/Datasets). Preserve source attribution and check the original dataset terms before reuse.
