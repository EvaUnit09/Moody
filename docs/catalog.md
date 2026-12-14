# Catalog load

One-time path that fills `movies` before `/recommend` or `/popular` can return anything. This is separate from the scheduled popularity refresh in [INGEST_POPULAR.md](INGEST_POPULAR.md). That job only `UPDATE`s rows that already exist.

Run the scripts from `backend/` so `app` imports resolve. `TMDB_API_READ_TOKEN` and `SUPABASE_DB_URL` come from `.env`. `OPENAI_API_KEY` is required only for the embedding step.

```bash
mkdir -p data
python -m app.scripts.fetch_movies
python -m app.scripts.fetch_keywords
python -m app.scripts.build_embeddings
```

JSON lands in `backend/data/` and is gitignored (`raw_movies.json`, `movies_with_keywords.json`). The scripts do not create `data/`; opening the output file fails if the directory is missing.

Apply `sql/schema.sql` in the Supabase SQL editor before the upsert. Enable the `vector` extension first. The table stores one `embedding_half halfvec(1536)` column. There is no full-precision `vector` column.

## Discover (`fetch_movies.py`)

TMDB `/discover/movie`, one year at a time, timeout 30s. Each call sets `primary_release_year`, `sort_by=popularity.desc`, and `include_adult=false`. Filters are `vote_count.gte` 20 and `vote_average.gte` 5.0 (`MIN_VOTE_AVERAGE` in `tmdb.py`). The request does not set `language`, `with_original_language`, or a page size.

`PAGE_SIZE` is 20. Pages requested for a year are `ceil(quota / 20)`, always from page 1. The script does not stop early and does not trim the year to the quota. 800, 600, and 400 divide evenly (40, 30, and 20 pages). 150 does not: that year asks for 8 pages, which is 160 rows when every page is full. A page that returns fewer than 20 rows stores fewer movies than `pages × 20`, even when every request succeeds.

Years run in bucket order, ascending inside each bucket. `CURRENT_YEAR` is `date.today().year` at import. Pages inside one year share a semaphore of 15. The next year starts after that year's gather finishes.

| Years | Quota | Pages |
| --- | --- | --- |
| 2015 through the current year | 800 | 40 |
| 2000–2014 | 600 | 30 |
| 1980–1999 | 400 | 20 |
| 1950–1979 | 150 | 8 |

Movies are deduped by TMDB id. The first copy wins, so a later year does not replace a title already stored. A failed page is printed and treated as an empty list. The script does not drop rows that lack `release_date`. That check happens later, at upsert.

## Keywords (`fetch_keywords.py`)

Reads `data/raw_movies.json` and calls `/movie/{id}/keywords` (timeout 30s). Every movie is scheduled in one `asyncio.gather`. A semaphore keeps 15 requests in flight. A failed call stores `[]` for that id and continues. Writes `data/movies_with_keywords.json`.

## Embed and upsert (`build_embeddings.py`, `embeddings.py`, `db.py`)

Each movie becomes one string:

```text
{title}. {overview} Genres: {names}. Keywords: {names}.
```

Genre names come from the hardcoded `GENRE_MAP` in `tmdb.py`. Unknown ids are dropped. The names that remain stay in `genre_ids` order. Keywords are joined as stored; an empty list leaves `Keywords: .`.

`build_blob` reads `overview` with an f-string. A JSON `null` overview becomes the word `None` (`Example. None Genres: Drama, Comedy. Keywords: .` for ids 18, an unknown id, and 35). A missing `overview` key raises `KeyError` before any OpenAI call. `keywords` must be a list of strings. A missing key is treated as `[]`. A JSON `null` for `keywords` raises `TypeError` on `join`, also before any OpenAI call.

`embed_batch` calls OpenAI `text-embedding-3-small` in chunks of 100 (timeout 20s). That batch helper is not wrapped in the `embedding.generate` span. Only `embed_text`, used by `/recommend`, is. `close_pool()` runs only after `upsert_movies` returns. That function opens the asyncpg pool once it starts writing. An exception after the pool is open skips `close_pool()`, so the process holds a Supabase session-pooler slot until it exits. A failure inside `embed_batch`, or a bad `release_date` while the row list is built, happens before the pool opens. `fetch_movies` and `fetch_keywords` do not open the pool.

`upsert_movies` writes batches of 1000 with `ON CONFLICT (tmdb_id) DO UPDATE`. A rerun replaces keywords, overview, and `embedding_half`. The value is cast `$14::vector(1536)::halfvec(1536)`. `release_date` is parsed with `date.fromisoformat` while building the row list, before any batch is sent. A missing or non-ISO date aborts the script with nothing written. A failure inside a later batch can leave earlier batches committed: the loop uses autocommit, not one transaction.

`ingest_popular` does not insert. A title that never made it through this upsert stays off the carousel.

## HNSW index

`sql/schema.sql` creates `movies_embedding_half_hnsw_idx` on `embedding_half` with `halfvec_cosine_ops` (`m = 16`, `ef_construction = 64`). Those two numbers are build-time only. `search_similar` orders by `embedding_half <=> $1` and drops rows under `vote_average` 5.0. With that opclass, `<=>` is cosine distance: a smaller value is closer. The query does not `SET hnsw.ef_search`, so recall uses the session's current value.

The select list is `tmdb_id`, `title`, `overview`, `genre_ids`, `keywords`, `poster_path`, the year of `release_date`, `vote_average`, and that distance. It does not read `original_title`, `original_language`, `backdrop_path`, `popularity`, or `vote_count`. `genre_ids` are replaced with names before the row leaves `db.py`.

`app/scripts/create_index.py` runs the same `CREATE INDEX IF NOT EXISTS` with a 10-minute statement timeout. It imports `psycopg2`, which is not in `requirements.txt`. Set `SUPABASE_DB_DIRECT_URL` to the direct Postgres URL so the build does not hold a session-pooler slot. If that env is unset, the script uses `SUPABASE_DB_URL`. Prefer the SQL file. Re-running either path is a no-op once the index exists. The script still prints `Index created`.
