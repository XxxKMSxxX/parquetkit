---
slug: fastparquet-merge-metadata-file
title: "fastparquet merge(): Build a _metadata File for Many Parquet Files"
description: "fastparquet.writer.merge does not combine files into one. It writes a _metadata index over many Parquet files. What it does, when it helps and the stale-index trap."
date: "2026-12-05"
faq:
  - question: "Does fastparquet merge() combine Parquet files into a single file?"
    answer: "No. It reads the footer of every file in the list and writes _metadata and _common_metadata summary files next to them. The data files stay where they are; the summary just lets a reader open the whole set as one dataset in one step."
  - question: "Why are new rows missing after I added a file to the folder?"
    answer: "When a _metadata file exists, fastparquet trusts it and does not list the directory again. A data file added after the last merge() is invisible to ParquetFile until you run merge() again over the full file list."
  - question: "What does 'Incompatible schemas' mean when calling merge()?"
    answer: "merge() checks that every file has the same schema by default (verify_schema=True). One file has a column with a different type or a different set of columns. Find it by comparing the schemas of the files before merging."
  - question: "Do DuckDB or pyarrow need the _metadata file?"
    answer: "No. DuckDB reads a glob such as 'data/**/*.parquet' directly, and the *.parquet pattern skips the _metadata files. The summary file mainly speeds up fastparquet itself on datasets with many files."
---

## What `merge()` actually does

Search results for "fastparquet merge" usually come from people who want to
turn many Parquet files into one. `fastparquet.writer.merge` does something
else. It reads the footer of every file you pass, checks that their schemas
agree, and writes two small summary files in the common parent directory:

- `_metadata`: the schema plus the row-group metadata of every file
- `_common_metadata`: the schema only

The data is not copied or rewritten. Afterwards, `ParquetFile` can open the
directory by reading one footer instead of opening every file.

## Usage

```python
import glob
import fastparquet

files = sorted(glob.glob("events/*/*.parquet"))
pf = fastparquet.writer.merge(files)
print(pf.info)
# {'name': 'events/_metadata', 'columns': ['id', 'v'],
#  'partitions': ['year'], 'rows': 4, 'row_groups': 3}
```

The signature is `merge(file_list, verify_schema=True, open_with=open,
root=False)`. Hive-style folder names such as `year=2025/` are detected as
partition columns, so you can filter on them later:

```python
pf = fastparquet.ParquetFile("events")
df = pf.to_pandas(filters=[("year", "==", 2026)])
```

`open_with` lets you pass a filesystem's open function (for example from
`s3fs`) so the same call works on object storage; see
[fastparquet on S3](/docs/fastparquet-read-write-s3).

## When it is worth it

The summary file pays off when a dataset has hundreds or thousands of files,
especially on S3, where opening each footer is a separate request. With a
`_metadata` file, fastparquet plans the read from one object. For a handful of local files it saves nothing noticeable.

## The stale index trap

Once `_metadata` exists, fastparquet uses it as the list of files. Add a
new file without running `merge()` again and that file is ignored:

```python
fastparquet.write("events/year=2026/part-3.parquet", new_df)
len(fastparquet.ParquetFile("events").to_pandas())  # old count, new file missing
```

DuckDB does not use the index, so the same folder gives a different answer:

```sql
SELECT count(*) FROM read_parquet('events/**/*.parquet', hive_partitioning = true);
```

When two tools disagree on the row count of the same folder, check for an
outdated `_metadata` file first. The fix is to run `merge()` again over the
complete file list after every write, or to delete `_metadata` and
`_common_metadata` if nothing in your stack needs them.

## "Incompatible schemas"

With `verify_schema=True`, `merge()` raises
`ValueError: Incompatible schemas` if any file differs, for example when a
column was written as `float64` in one file and `object` in another. Turning
the check off only hides the problem: the summary records one schema for
files that do not share it. Find the file that differs instead:

```sql
SELECT file_name, name, type
FROM parquet_schema('events/**/*.parquet')
WHERE name = 'v';
```

You can also drop individual files on the [Parquet Viewer](/parquet-viewer)
to see their schemas. The
[data type mismatch guide](/docs/parquet-column-data-type-mismatch) covers
fixing the file once you have found it.

## If you really wanted one file

To physically combine files, read them as one dataset and write a new file.
With DuckDB:

```sql
COPY (SELECT * FROM read_parquet('events/**/*.parquet', union_by_name = true))
TO 'events_combined.parquet' (FORMAT parquet);
```

The [merge Parquet files guide](/docs/merge-multiple-parquet-files) walks
through that route, including files whose columns do not quite match, and
[compacting small files](/docs/compact-small-parquet-files) covers rewriting
a folder into fewer, larger files.
