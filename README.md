# CSV → JSON Converter (AWS Glue)

An AWS Glue (PySpark) job that reads CSV files from an S3 bucket, runs a data-quality check, and writes the rows out as JSON to a second S3 bucket.

## Files

| File | Purpose |
| --- | --- |
| `csv_to_json.py` | The Glue job script (ETL: read CSV → evaluate quality → write JSON). |
| `sample-simple.csv` | Sample input CSV, 10 rows of synthetic people data. |
| `run-AmazonS3_node1794755145592-4-part-r-00000` | Sample output produced by the job (one JSON object per line), kept as-is from the Glue run. |
| `README.md` | This file. |

## How it works

1. **Read** — `glueContext.create_dynamic_frame.from_options()` reads every object under the input S3 prefix as CSV, with `withHeader = True`, separator `,`, and quote character `"`.
2. **Data quality** — `EvaluateDataQuality` applies the default ruleset (`ColumnCount > 0`) and publishes the results to the Data Quality context. Publishing failures are best-effort and do not stop the job.
3. **Write** — `glueContext.write_dynamic_frame.from_options()` writes the frame to the output prefix in `json` format.

The job is split into three Glue Data Catalog nodes: `AmazonS3_node1794755122687` (source), `EvaluateDataQuality_node1794755070003`, and `AmazonS3_node1794755145592` (target).

## Configuration

The S3 locations are **hard-coded** in the script and must be changed before you run it in your own account:

```python
# input  (CSV)
"paths": ["s3://awss3input-645757704814-ap-southeast-2-an"]

# output (JSON)
"path": "s3://awss3jsonbucket-disha"
```

Also update the region (`ap-southeast-2` in this run) and give the Glue role `s3:GetObject`/`s3:ListBucket` on the input bucket and `s3:PutObject` on the output bucket.

The job requires the `JOB_NAME` argument, resolved via `getResolvedOptions`:

```python
args = getResolvedOptions(sys.argv, ['JOB_NAME'])
```

## Running it

1. Create two S3 buckets (or reuse existing ones) and upload the CSV to the input prefix.
2. In the AWS Glue console, create a Spark job, point it at `csv_to_json.py`, and set:
   - **Glue version:** 4.0 or later (needs `awsgluedq`)
   - **Language:** Python 3
   - **IAM role:** one with the S3 permissions above
3. Start the run. The output appears under the output prefix in files named like `run-<job-node>-part-r-00000`.
4. Download or copy the output file into this repo if you want to keep a sample of a new run.

## Output format

The job writes **newline-delimited JSON** (JSON Lines), *not* a single JSON array: one object per line, no commas between objects, pretty-printed validation requires splitting on newlines.

```json
{"id":"1","first_name":"Liam","last_name":"Williams","email":"liam.williams1@sample.net","age":"49","city":"Riverside","salary":"156973.24","joined":"2020-04-18"}
```

Notes:

- Every value is a **string**, because Glue reads the CSV without inference. Add a `ResolveChoice`/cast step if you need numeric types.
- Output is written to a **folder** per run/partition (`partitionKeys: []` means no partitioning), not to a single named file.
- Empty input directories produce a job that finishes with no output file.

## Requirements

- AWS account with permission to create S3 buckets, Glue jobs, and IAM roles
- An S3 VPC endpoint or internet access for the Glue job if it runs in a VPC

No local installation is needed — the script runs on AWS Glue, not on your machine.

## License

Add a license of your choice (e.g. MIT) before publishing.
