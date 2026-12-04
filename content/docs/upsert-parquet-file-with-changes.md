---
slug: upsert-parquet-file-with-changes
title: "Upsert a Parquet File: Apply Updates and Deletes from a Change File"
description: "Merge a file of inserts, updates and deletes into an existing Parquet snapshot with DuckDB: anti-join plus UNION, MERGE INTO, and latest-wins when keys repeat."
date: "2026-12-05"
faq:
  - question: "Can I update rows inside a Parquet file in place?"
    answer: "No. Parquet files are immutable once written. An upsert reads the current file and the changes, computes the new snapshot, and writes it to a new file that replaces the old one."
  - question: "How do I apply deletes from a change file?"
    answer: "Give the change file a delete flag such as is_deleted. Remove every base row whose key appears in the changes, then add back only the change rows where the flag is false. Deleted keys end up in neither part."
  - question: "What if the change file contains the same key more than once?"
    answer: "Decide which version wins before merging. Usually that is the row with the latest updated_at, which you can pick with row_number() and QUALIFY. Without that step, the anti-join approach keeps every version and creates duplicates."
  - question: "Can I do this without installing DuckDB?"
    answer: "Yes. The SQL Workbench on this site runs DuckDB in your browser. Drop the base and change files, run the anti-join query and download the result. Nothing is uploaded."
---

## The situation

You keep a snapshot such as `customers.parquet`, and every night a smaller
file arrives with what changed: new customers, edited ones, maybe a few
removals. You need a new snapshot with the changes applied. Parquet has no
`UPDATE`, so the job is: read both, compute the result, write a new file.

The examples assume a key column `id`, an `updated_at` timestamp, and an
`is_deleted` boolean in the change file only.

## Step 0: check the change file

Two quick checks save you from duplicates later. Does the change file
repeat keys?

```sql
SELECT id, count(*) FROM 'changes.parquet' GROUP BY id HAVING count(*) > 1;
```

And do its columns match the snapshot? Compare
`DESCRIBE SELECT * FROM 'changes.parquet'` with the same query on the base
file. You can also open each file in the [Parquet Viewer](/parquet-viewer).

## Option 1: anti-join plus UNION (works everywhere)

Keep base rows whose key is *not* in the changes, then append the changes
that are not deletions:

```sql
COPY (
  SELECT b.* FROM 'customers.parquet' b
  ANTI JOIN 'changes.parquet' c USING (id)
  UNION ALL BY NAME
  SELECT * EXCLUDE (is_deleted) FROM 'changes.parquet' WHERE NOT is_deleted
) TO 'customers_new.parquet' (FORMAT parquet);
```

Each key ends up in exactly one of three places: untouched (kept from the
base), replaced (taken from the changes), or deleted (in the changes with
`is_deleted = true`, so in neither part). `UNION ALL BY NAME` matches
columns by name, so the order of columns in the two files does not matter.

Write to a new file, check it, then replace the old one. Never `COPY` to
the same path you are reading from.

In the browser, run the `SELECT` part (without `COPY`) in the
[SQL Workbench](/sql) and click *Download CSV*. Convert the CSV back with
[CSV to Parquet](/convert/csv-to-parquet) if you need Parquet, and check
that timestamp and decimal columns came back with the types you expect.

## Option 2: MERGE INTO (DuckDB 1.4 and later)

Recent DuckDB versions support the SQL `MERGE` statement. It works on
tables, so load the snapshot first:

```sql
CREATE TABLE customers AS FROM 'customers.parquet';

MERGE INTO customers
USING (FROM 'changes.parquet') AS c
ON customers.id = c.id
WHEN MATCHED AND c.is_deleted THEN DELETE
WHEN MATCHED THEN UPDATE SET name = c.name, amount = c.amount, updated_at = c.updated_at
WHEN NOT MATCHED AND NOT c.is_deleted THEN
  INSERT (id, name, amount, updated_at) VALUES (c.id, c.name, c.amount, c.updated_at);

COPY customers TO 'customers_new.parquet' (FORMAT parquet);
```

This reads closer to the intent and makes each case explicit, but you
have to list columns. Option 1 picks up new columns without changes to the
query.

## When keys repeat: latest wins

If the change file holds several versions of one key, or you are stacking
many daily change files, pick one version per key by timestamp:

```sql
SELECT * FROM (
  SELECT *, false AS is_deleted FROM 'customers.parquet'
  UNION ALL BY NAME
  SELECT * FROM read_parquet('changes/*.parquet')
)
QUALIFY row_number() OVER (PARTITION BY id ORDER BY updated_at DESC) = 1;
```

Wrap it in `SELECT * EXCLUDE (is_deleted) FROM (...) WHERE NOT is_deleted`
to apply deletes as well. If two versions share the same `updated_at`, the
winner is arbitrary, so add a second sort column such as a sequence
number. [Finding duplicate rows](/docs/find-duplicate-rows-in-parquet)
covers this window-function pattern in more detail.

## Verify before replacing the old file

Row counts should match exactly:

```sql
SELECT
  (SELECT count(*) FROM 'customers.parquet')
  + (SELECT count(*) FROM 'changes.parquet' c
     WHERE NOT is_deleted AND id NOT IN (SELECT id FROM 'customers.parquet'))
  - (SELECT count(*) FROM 'changes.parquet' c
     WHERE is_deleted AND id IN (SELECT id FROM 'customers.parquet')) AS expected,
  (SELECT count(*) FROM 'customers_new.parquet') AS actual;
```

For a row-level check, load the old and new snapshots into the
[Parquet Diff](/diff) tool with `id` as the key. The added, removed and
changed rows should match the change file. If the snapshot grows large,
consider writing changes as new files instead of rewriting everything; see
[appending to a Parquet file](/docs/append-to-existing-parquet-file).
