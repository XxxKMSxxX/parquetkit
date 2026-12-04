---
slug: compare-two-csv-files-with-duckdb
title: "Compare Two CSV Files and Find the Differences with DuckDB"
description: "Diff two CSV exports by row or by key with DuckDB SQL: find added, removed and changed records, and avoid false differences from type inference and whitespace."
date: "2026-12-05"
faq:
  - question: "Why does diff or a text compare tool show every line as changed?"
    answer: "Line-based tools compare raw text, so a re-sorted export, a different quoting style or 10.0 written as 10 makes lines differ even when the data is the same. Comparing the parsed rows with SQL removes those false positives."
  - question: "Can I compare two CSV files without installing anything?"
    answer: "Yes. Drop both files into the SQL Workbench on this site and run the EXCEPT or FULL OUTER JOIN queries from this guide. DuckDB runs in your browser on WebAssembly, so neither file is uploaded."
  - question: "Should I compare CSV values as text or as typed values?"
    answer: "Compare typed values when you care about meaning (10.0 equals 10) and read everything as text with all_varchar=true when you need to catch formatting changes. DuckDB infers types per file, so the same column can come out as DOUBLE in one file and BIGINT in the other."
  - question: "How do I compare CSV files that have no unique key?"
    answer: "Use EXCEPT ALL in both directions. It compares whole rows and respects duplicate counts, so it reports every row that appears more often in one file than in the other, without needing a key column."
---

## Why text diff fails on CSV

Two CSV exports of the same table rarely match line by line. One tool sorts
by id, the other by date; one writes `10.0`, the other `10`; one quotes
every field. `diff old.csv new.csv` reports all of that as change. What you
actually want is a comparison of the rows after parsing, and DuckDB does
that in a few lines of SQL, either from its CLI or Python or in the
[SQL Workbench](/sql) in your browser, which accepts `.csv` files directly.

## Step 1: compare the shape first

Check that both files parsed the way you expect before comparing values:

```sql
DESCRIBE SELECT * FROM 'old.csv';
DESCRIBE SELECT * FROM 'new.csv';

SELECT (SELECT count(*) FROM 'old.csv') AS old_rows,
       (SELECT count(*) FROM 'new.csv') AS new_rows;
```

DuckDB samples each file to infer column types, and it does this for each
file separately. If `amount` is `DOUBLE` in one and `BIGINT` in the other,
or a column became `VARCHAR` because one row says `n/a`, you have found
your first difference already.

## Step 2: whole-row diff, no key needed

`EXCEPT` returns rows from the first query that are missing from the
second. Run it in both directions and label the results:

```sql
WITH o AS (SELECT * FROM read_csv('old.csv', all_varchar = true)),
     n AS (SELECT * FROM read_csv('new.csv', all_varchar = true))
SELECT 'removed' AS change, * FROM (SELECT * FROM o EXCEPT ALL SELECT * FROM n)
UNION ALL
SELECT 'added', * FROM (SELECT * FROM n EXCEPT ALL SELECT * FROM o)
ORDER BY 2, 1;
```

`all_varchar = true` makes this a strict comparison: `10.0` and `10` count
as different, which is what you want when checking that an export job
produces exactly the same output as before. Drop the option to compare
typed values instead. `EXCEPT ALL` (rather than `EXCEPT`) keeps duplicate
counts, so a row that appears twice in one file and once in the other still
shows up. Both files need the same columns in the same order.

## Step 3: key-based diff, column by column

When the files share an id, a `FULL OUTER JOIN` tells you *what* changed
in each record, not just that the row is different:

```sql
SELECT coalesce(o.id, n.id) AS id,
       CASE WHEN o.id IS NULL THEN 'added'
            WHEN n.id IS NULL THEN 'removed'
            ELSE 'changed' END AS status,
       o.name AS old_name,   n.name AS new_name,
       o.amount AS old_amount, n.amount AS new_amount
FROM 'old.csv' o
FULL OUTER JOIN 'new.csv' n ON o.id = n.id
WHERE o.id IS NULL OR n.id IS NULL
   OR o.name   IS DISTINCT FROM n.name
   OR o.amount IS DISTINCT FROM n.amount
ORDER BY id;
```

Use `IS DISTINCT FROM`, not `<>`: with `<>`, a value that changed from
empty to filled compares as `NULL` and the row silently drops out.

## False differences to rule out

- **Whitespace.** `'alice'` and `'alice '` are different strings and look
  identical in a result grid. Compare `trim(o.name)` with `trim(n.name)` if
  trailing spaces are not meaningful.
- **Number formatting.** Typed comparison treats `10.0` and `10` as equal;
  text comparison does not. Choose deliberately.
- **Dates.** One file says `2026-03-01`, the other `03/01/2026`. Force a
  format with `read_csv('new.csv', dateformat = '%m/%d/%Y')`.
- **Duplicate keys.** If `id` repeats, the join multiplies rows. Check with
  `SELECT id, count(*) FROM 'new.csv' GROUP BY id HAVING count(*) > 1`.

## Comparing the same data as Parquet

If these CSVs are snapshots you compare regularly, convert them once with the
[CSV to Parquet converter](/convert/csv-to-parquet). Types are then fixed
in the file instead of re-inferred on every read, and the
[Parquet Diff](/diff) tool can do the key-based comparison above without
writing any SQL. For Parquet-specific cases, see
[comparing two Parquet files](/docs/compare-two-parquet-files).
