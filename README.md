# retailcheck

Config-driven pandas validation that runs before a load and gates the pipeline.

## Run
    pip install -e ".[test]"
    python scripts/make_data.py data
    retailcheck --config config/retail.yaml --data-dir data --as-of 2026-12-27
    pytest --cov=retailcheck --cov-report=html:reports/coverage
    python -m scripts.benchmark          # Linux only

Options: `--chunksize N`, `--report PATH`, `--json PATH`, `--as-of YYYY-MM-DD` (default today).
Omit `--as-of` in production, or the freshness and future-date rules use a fixed date.

Exit codes: **0** no error-level failure, **1** an error-level rule failed or could not run,
**2** bad config, or unreadable or missing data.

## Data
The data is **synthetic** (seed 42): 17,500 order lines, 2,000 customers, 500 products, with
defects in known numbers (`data/injected_defects.json`). To use real files, edit `file`,
`key` and the column names in the config.

## Configuration (YAML or JSON)
    tables:
      stores:                      # a new table needs no code
        file: stores.csv
        key: [store_id]            # columns shown as sample failing keys
        rules:
          - {name: store_id_unique, type: unique, severity: error, column: store_id}

Every rule needs `name`, `type` and `severity` (`warning` or `error`).
Unknown types or parameters are rejected, so a typo cannot silently disable a rule.

## Rules
Nulls pass every rule except `not_null` and `required_if`. Add one of those where a value is mandatory.
Optional parameters are in [brackets]. Date formats default to `%Y-%m-%d`.

| Type | Parameters | Fails when | Notes |
|---|---|---|---|
| not_null | column | value is null or blank | |
| dtype | column, dtype, [format] | value does not parse as int, float, date or bool | infinity is invalid |
| range | column, [min], [max] | outside inclusive bounds or not numeric | needs min or max |
| allowed_values | column, values | not in the list | case-sensitive, compared as text |
| regex | column, pattern | whole value does not match | |
| string_length | column, [min], [max] | length outside bounds | |
| unique | column or columns | key seen before | counts 2nd and later rows; rows with a null key are skipped |
| foreign_key | column, ref_table, ref_column | value absent from the reference table | |
| not_future | column, [format] | date after as-of | unparseable dates are left to dtype |
| compare | left, op, right, [as_type], [format] | `left op right` is false | op: < <= > >= == != ; as_type: number or date; both columns |
| line_total | result, factors, [discount], [tolerance] | result differs from product x (1 - discount) | tolerance 0.01 |
| required_if | column, when_column, equals | condition true but column blank | |
| freshness | column, max_age_days, [format] | newest non-future date is too old, or none exists | table-level |
| min_rows | min | table has fewer rows | table-level; catches empty extracts |
| schema | expected, [allow_extra] | missing or unexpected columns | table-level |

## Results
Each result has table, rule, check, column, severity, status, checked_rows, failing_rows,
pass_percentage, up to 5 sample_keys and a message.
- `status` is passed, failed, or error (missing column or exception). Other rules keep running.
- Pass % is over rows the rule could evaluate, so read it together with checked_rows.
  An empty frame gives 100% with 0 checked for row rules; use `min_rows` to block it.
- Table-level rules report 1 checked and 0 or 1 failing.

In memory: `validate_frame(df, rules, key=[...], refs={(table, column): values})`.

## Chunked mode: 500,000 order rows
Measured once on a 1-CPU Linux container (pandas 3.0.6). Times exclude imports; memory is
whole-process peak. Failure counts were identical in all modes.

| Mode | Seconds | Peak MB |
|---|---|---|
| default | 2.5 | 176 |
| 100k chunks | 2.8 | 127 |
| 50k chunks | 3.3 | 127 |
| 10k chunks | 7.0 | 112 |

All are well under the 60 s target. 100k is a good choice when memory matters; otherwise use default.

## Design trade-offs
- **Declarative rules, no expressions.** Analysts can add tables safely (no `eval`), but a new
  kind of logic needs a small `@register` class.
- **One code path.** Default mode is a single chunk, so the modes cannot drift apart. The cost
  is that every rule must be written as an accumulator.
- **Read everything as text.** Type rules see the raw value and chunks cannot infer different
  dtypes. The cost is repeated parsing when several rules use one column.
- **Uniqueness uses 64-bit hashes.** Memory is 8 bytes per distinct key rather than the key
  itself, but still grows with the data, and a collision (very unlikely) would be a false
  duplicate. Merging the sorted array each chunk makes very small chunks slower.
- **Reference keys are held in memory.** Fast lookups; unsuitable for huge dimension tables.
- **Sequential execution.** Simple and deterministic, with no parallel speed-up.
