# Datadog Observability & Evaluation Setup Guide

This document describes the Datadog observability instrumentation and evaluation harness added to the MovieRec backend.

## ⚠️ PRIVACY WARNING

**When tracing is switched on (`DD_TRACE_ENABLED`) and `DD_API_KEY` is set, `wrap_llm_call` sends:**
- The expansion call, only when the query is under 3 normalized words. The prompt includes the typed query. The annotation is the model's tool output plus token counts. A skipped expansion does not call `wrap_llm_call`.
- The rerank call. The prompt includes the original query and each candidate's `tmdb_id`, title, and overview cut to 300 characters (`MAX_OVERVIEW_CHARS`). Keywords stay in the catalog embedding blob and stay out of this prompt. The annotation is the model's tool output (ids and reasons), token counts, `candidate_count`, and a `Prompt` (`id="rerank_prompt"`) that repeats that query and those same truncated lines.
- `LLMObs.enable` is called with provider integrations turned on. The catalog embedding blob (title, overview, genres, keywords) is not one of the annotations above.

**This data includes:**
- User mood text, which can describe personal preferences or sentiment
- Titles and truncated overviews from the candidate pool
- LLM-generated reasons

**Before enabling in production:**
1. Review your privacy policy to ensure compliance
2. Consider user consent requirements for third-party data transmission
3. Evaluate data residency requirements (Datadog site is the `DD_SITE` setting; the code default is in `app/config.py`)
4. Implement appropriate PII scrubbing if needed
5. Leave `DD_TRACE_ENABLED` false if this transmission is a concern

**To disable data transmission entirely:**
- Leave `DD_TRACE_ENABLED` false (the default). `initialize()` returns before it configures the tracer or calls `LLMObs.enable`.
- Switching that flag on and setting `DD_API_KEY` enables agentless LLM Observability. `initialize()` then disables APM export (`apm_tracing_disabled`) and still sends the Haiku annotations.
- Switching that flag on with `DD_TRACE_AGENT_URL` and no API key does not enable LLM Observability. It still configures the tracer, so APM spans can go to that agent. Unset `DD_TRACE_AGENT_URL` as well.

---

## Overview

The implementation follows the observability plan outlined in `architecture.md`:
- **LLM Observability** (agentless) tracks token counts, costs, and latency for Claude Haiku calls
- **Custom spans** instrument embedding, vector search, and LLM reranking operations  
- **Trace filtering** limits observability to `/recommend` endpoint only
- **Evaluation harness** provides systematic quality testing of recommendations (9 queries, including a short-query regression)

**Note**: When using agentless LLM Observability mode (recommended for production), traditional APM tracing is disabled. LLM Observability provides comprehensive request-level visibility without requiring a Datadog agent.

## Architecture

### Observability Components

1. **`app/services/observability.py`**: Core instrumentation service
   - `DatadogObservability` class with static methods for tracing
   - Custom decorators for embedding, vector search, and LLM operations
   - LLM Observability integration for token/cost tracking

2. **Instrumented Services**:
   - `app/services/query_intent.py`: Traces the pre-embed Haiku rewrite (`llm.query_expansion`) and annotates that LLMObs span
   - `app/services/embeddings.py`: Traces `embed_text` only. `embed_batch` (catalog load) is not decorated
   - `app/db.py`: Traces Supabase pgvector similarity searches
   - `app/services/rerank.py`: Traces Claude Haiku reranking and attaches a hallucination-eval `Prompt`

3. **Configuration**:
   - `app/config.py`: Datadog-specific settings (API key, service name, environment)
   - `app/main.py`: Initializes Datadog at startup

### Evaluation Components

1. **`app/services/eval.py`**: Evaluation framework
   - `EvaluationHarness` class for systematic quality testing
   - 9 curated test queries, including the single-word regression `"Fall"`
   - Metrics: result count, genre diversity, average rating, pass/fail

2. **`app/scripts/run_eval.py`**: Evaluation runner script
   - Runs full evaluation suite
   - Outputs summary with pass rate and aggregate metrics
   - Supports JSON output for automated parsing

## Configuration

### Environment Variables

Add the following to your `backend/.env` file:

```bash
# Required - existing variables
OPENAI_API_KEY=sk-...
SUPABASE_DB_URL=postgresql://...
ANTHROPIC_API_KEY=sk-ant-...

# Datadog configuration (new)
DD_TRACE_ENABLED=false                 # Enable observability (default: false - opt-in required)
DD_API_KEY=your_datadog_api_key_here   # Required when DD_TRACE_ENABLED=true for LLM Observability
DD_SERVICE=movie-rec-backend           # Service name in Datadog (default shown)
DD_ENV=dev                             # Environment: dev, staging, production (default: dev)
DD_VERSION=1.0.0                       # Optional: version tag for this deployment
DD_SITE=datadoghq.com                  # LLMObs site (default shown)
DD_LLMOBS_ML_APP=                      # Optional; falls back to DD_SERVICE
DD_TRACE_AGENT_URL=                    # Optional: custom agent URL (advanced use only)
```

### Obtaining a Datadog API Key

1. Sign up at [datadoghq.com](https://www.datadoghq.com/)
2. Navigate to **Organization Settings → API Keys**
3. Create a new API key or copy an existing one
4. Add it to your `.env` file as `DD_API_KEY`

**Important**: The application runs normally without Datadog. Observability is **opt-in** (set `DD_TRACE_ENABLED=true` and provide `DD_API_KEY`).

## Running with Datadog Observability

### Observability Modes

**Agentless LLM Observability (Recommended for Production)**:
- Set `DD_TRACE_ENABLED=true` and provide `DD_API_KEY`
- Uses agentless mode (data sent directly to Datadog, no local agent required)
- Captures LLM calls, token usage, costs, and latency
- Traditional APM tracing is **disabled** in this mode (`tracer.configure(apm_tracing_disabled=True)`)
- `RecommendOnlyFilter` is still registered on the tracer. It does not gate LLM Observability. Both Haiku calls are recorded because they call `wrap_llm_call()`, not because of that filter.

**Agent-based APM (Advanced/Local Development Only)**:
- Requires local Datadog agent running on port 8126
- Set `DD_TRACE_ENABLED=true` and `DD_TRACE_AGENT_URL=http://localhost:8126`
- Omit `DD_API_KEY` to use agent-only mode
- Not recommended for production (use agentless mode instead)

### Local Development with LLM Observability

Start the FastAPI server with Datadog observability enabled:

```bash
cd backend
export DD_TRACE_ENABLED=true
export DD_API_KEY=your_key_here
uvicorn app.main:app --reload
```

**Note**: The Procfile automatically wraps the server with `ddtrace-run` when deployed with `DD_TRACE_ENABLED=true` AND `DD_API_KEY` set. For local development, `ddtrace-run` is optional (the instrumentation initializes at startup either way).

### Custom Spans

On a `/recommend` request the tracer opens these spans when `DD_TRACE_ENABLED=true` and `ddtrace` imports:

1. **`llm.query_expansion`**
   - Resource: `anthropic.claude-haiku-4-5`
   - Wraps all of `expand_query`, including queries that skip the model. A skipped rewrite still sets `llm.query_length` and `llm.expanded_query_length` (they match).
   - Tags: provider, model, operation, original query length, expanded query length
   - LLM Observability (`operation_name="query_expansion"`) runs only when `should_expand` is true: input/output messages and token counts. No `Prompt` annotation. A skip returns the original query and does not call `wrap_llm_call`.

2. **`embedding.generate`**
   - Resource: `openai.text-embedding-3-small`
   - Tags: model, provider, input length, embedding dimension
   - Decorates `embed_text` only. Catalog `embed_batch` does not emit this span.

3. **`vector_search.similarity`**
   - Resource: `supabase.pgvector`
   - Tags: provider, index type (HNSW), similarity metric (cosine), limit, result count

4. **`llm.rerank`**
   - Resource: `anthropic.claude-haiku-4-5`
   - Tags: provider, model, operation, query length, candidate count, output count
   - LLM Observability: token counts, plus a `Prompt` (`id="rerank_prompt"`) whose `query` variable is the user's original text and whose `context` variable is the candidate lines the model saw (`tmdb_id`, title, overview cut to 300 characters). `rag_query_variables` is `["query"]` and `rag_context_variables` is `["context"]`. If `ddtrace.llmobs.types.Prompt` cannot be imported, the call is still annotated without that prompt.

`GET /popular` does not call these helpers.

### Trace Filtering

`RecommendOnlyFilter` keeps a trace when the root span's `http.url` or `http.route` contains `/recommend`, and drops the rest. It is registered in both agentless and agent-based startup.

In agentless mode, APM export is off, so that filter does not decide what shows up under LLM Observability. LLMObs spans come from `wrap_llm_call()` inside query expansion and rerank. `/health` and `/popular` do not call it.

## Running the Evaluation Harness

The evaluation harness tests recommendation quality across 9 curated queries. It calls `expand_query`, then `embed_text`, then `search_similar` with `limit=25` (the same `CANDIDATE_LIMIT` `POST /recommend` passes), then `rerank` on the original query. It does not apply `exclude_tmdb_ids` and does not fetch watch providers.

Eight of the queries are 3 or more words after normalization, so expansion does not call Haiku and the embedding is the original text. `"Fall"` is the query that still expands. A query passes when it returns at least 3 results, matches at least one expected genre, averages `vote_average` of at least 6.0, and the average reason is at least 20 characters (`min_reason_length`). The rerank prompt asks for at most 15 words, which is a separate limit from that character floor.

### Basic Usage

```bash
cd backend
python -m app.scripts.run_eval
```

### Output Example

```
[Eval] Starting evaluation harness...

============================================================
EVALUATION SUMMARY
============================================================
Total queries:          9
Passed:                 9
Failed:                 0
Pass rate:              100.0%
Avg results per query:  5.4
Avg genre diversity:    3.2
Avg rating:             7.3/10
Elapsed time:           4.23s
============================================================
```

### Verbose Output

Include detailed per-query results:

```bash
python -m app.scripts.run_eval --verbose
```

### JSON Output

For automated parsing or CI integration:

```bash
python -m app.scripts.run_eval --json
```

### Exit Codes

- `0`: All queries passed (100% pass rate)
- `1`: One or more queries failed

## Evaluation Metrics

Each test query is evaluated on five criteria (all must pass):

1. **Result count**: Must return at least `min_results` (default: 3)
2. **Genre diversity**: Number of unique genres in results (must be > 0)
3. **Expected genre matching**: At least 1 genre from `expected_genres` must appear in results
4. **Average rating**: Mean `vote_average` across results (must be ≥ 6.0)
5. **Reason quality**: Average reason length must be ≥ `min_reason_length` (default: 20 characters)

**Example**:
```python
EvalQuery(
    query="a lighthearted comedy for Friday night",
    expected_genres=["Comedy"],  # At least one must match
    min_results=3,
    min_reason_length=20,
)
```

### Test Query Coverage

The 9 test queries cover:
- Emotional/mood-based requests ("something slow and melancholic")
- Scenario-based requests ("Friday night with friends")
- Genre + mood combinations ("mind-bending sci-fi")
- Artistic characteristics ("visually stunning with minimal dialogue")
- Audience-specific requests ("heartwarming family movie")
- A one-word regression, `"Fall"`, described in code as a guard against matching the movie titled *Fall*. It uses the same five checks. `expected_genres` is Drama, Romance, Family, Comedy, and Fantasy (any one is enough).

A query passes the genre check when at least one string in `expected_genres` appears anywhere in the combined `genres` of the returned titles. Extra genres do not fail it. A Comedy query that also returns Horror passes. A Comedy query whose titles are only Horror fails. Genre strings have to match `GENRE_MAP` in `tmdb.py` (the science-fiction entry is `Science Fiction`). `unique_genres_count > 0` is a separate check: a result set with no mapped genres fails even when the other numbers clear their floors.

The `EvalQuery` block above is a shape example. The nine strings that actually run are `EvaluationHarness.get_test_queries()`. The comedy query in that list is `a lighthearted comedy for Friday night with friends`.

`run_eval` prints per-query detail when `--verbose` is set or when any query failed. Exit code is `0` only when `pass_rate` is exactly `1.0`.

## Manual retrieval prints

`run_eval` is the pass/fail gate. Two other scripts only print a sample. They do not score it, and they do not call `expand_query`.

| Command | What it runs |
| --- | --- |
| `python -m app.scripts.test_retrieval` | The six strings in `QUERIES`, embedded as typed. `search_similar` limit 10. Prints cosine distance (`<=>`; smaller is closer) and an overview cut to 160 characters. No Anthropic call. |
| `python -m app.scripts.test_retrieval_reranked` | The same six strings. `search_similar` limit 25 (`CANDIDATE_LIMIT`), then `rerank`. Prints `vote_average`, the reason, and an overview cut to 160 characters. The model saw overviews cut to 300 characters. Needs `ANTHROPIC_API_KEY`. |

All six strings are at least 4 words after `normalize_query` (hyphens become spaces, so `sc-fi` is `sc fi`). `POST /recommend` would skip expansion for them too. The scripts still skip the recommend cache, `exclude_tmdb_ids`, and watch providers. `search_similar` drops rows under `vote_average` 5.0.

Both scripts call `close_pool()` only after the loop returns. An exception before that leaves the asyncpg pool up until the process exits, and that process still holds a Supabase session-pooler slot. `run_eval` closes the pool in a `finally`.

`docs/test_retrieval.md`, `docs/test_retrieval_filter_low_rated.md`, and `docs/test_retrieval_w_rerank.md` are frozen samples committed on 2026-09-07 (`a73557f`). No script writes them, and there is no `filter_low_rated` mode. A fresh run will not match those files line for line. The reranked sample includes reasons longer than 15 words; the tool schema asks for that cap and the API does not reject a longer reason.

## Datadog Dashboard Metrics

Once tracing is active, the following metrics are available in Datadog:

### APM Metrics
- **Requests/min**: Total `/recommend` request rate
- **p50/p95/p99 latency**: Request latency percentiles
- **Error rate**: Percentage of requests returning 4xx/5xx

### Custom Span Metrics
- **Embedding latency**: Time spent in OpenAI embedding calls
- **Vector search latency**: Time spent in pgvector similarity search
- **LLM rerank latency**: Time spent in Claude Haiku reranking

### LLM Observability Metrics
- **Token count**: Input/output tokens per LLM call
- **Cost per request**: Estimated cost based on Anthropic pricing
- **Cost per day**: Aggregate daily cost projection
- **Model performance**: Claude Haiku-specific latency and error tracking

## Integration with CI/CD

### Running Evals in CI

Add the evaluation harness to your CI pipeline to catch regressions:

```yaml
# Example GitHub Actions workflow
- name: Run evaluation harness
  run: |
    cd backend
    python -m app.scripts.run_eval --json > eval-results.json
  env:
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
    SUPABASE_DB_URL: ${{ secrets.SUPABASE_DB_URL }}
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    DD_TRACE_ENABLED: false  # Disable tracing in CI
```

### Datadog in Production

For production deployments (e.g., Railway):

1. Set environment variables:
   ```bash
   DD_TRACE_ENABLED=true
   DD_API_KEY=your_production_key
   DD_ENV=production
   DD_VERSION=1.0.0
   DD_SERVICE=movie-rec-backend
   ```

2. The Procfile automatically uses `ddtrace-run` when **both** `DD_TRACE_ENABLED=true` AND `DD_API_KEY` are set:
   ```bash
   # From backend/Procfile
   web: if [ "$DD_TRACE_ENABLED" = "true" ] && [ -n "$DD_API_KEY" ]; then 
     ddtrace-run uvicorn app.main:app --host 0.0.0.0 --port $PORT
   else 
     uvicorn app.main:app --host 0.0.0.0 --port $PORT
   fi
   ```

3. Monitor the Datadog LLM Observability dashboard for token usage, costs, and latency

**Note**: Agentless mode is used in production (no Datadog agent required). Traditional APM metrics are not available; use LLM Observability for request-level visibility.

## Cost Considerations

- **Datadog APM**: Free tier includes 1M spans/month
- **Datadog LLM Observability**: Included in APM; no additional cost
- **Scoped tracing**: `RecommendOnlyFilter` keeps an APM trace only when the root span's `http.url` or `http.route` contains `/recommend`. Production agentless startup disables APM export (`apm_tracing_disabled`), so those spans are not exported. LLM Observability still records Haiku calls that reach `wrap_llm_call`.

## Troubleshooting

### "DD_API_KEY not set" Warning

This is expected if you haven't configured Datadog. The application runs normally without observability.

To enable observability:
1. Set `DD_TRACE_ENABLED=true` in `.env`
2. Add `DD_API_KEY=your_key` to `.env`
3. Restart the application

### No Data in Datadog

1. Verify **both** `DD_TRACE_ENABLED=true` and `DD_API_KEY` are set
2. Make a request to `/recommend` (not `/health`, which is not traced)
3. Check Datadog **LLM Observability** dashboard (not APM - agentless mode uses LLM Observability only)
4. Allow 1-2 minutes for data to appear

### Eval Harness Fails

Common causes:
- Missing environment variables (`OPENAI_API_KEY`, etc.)
- Empty or incomplete database (`select count(*) from movies;` should return >0)
- Network issues connecting to OpenAI, Anthropic, or Supabase

## References

- Architecture document: `docs/architecture.md`
- Datadog APM docs: https://docs.datadoghq.com/tracing/
- Datadog LLM Observability: https://docs.datadoghq.com/llm_observability/
- `ddtrace` Python library: https://ddtrace.readthedocs.io/
