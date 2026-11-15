# CSV → JSON on AWS Glue

A serverless **AWS Glue (PySpark)** job that converts CSV files sitting in Amazon S3 into
newline-delimited JSON in a second S3 bucket, with a data-quality gate in the middle.
No servers, no cluster to manage — Glue provisions the Spark environment per run.

![Pipeline: CSV in S3 → Glue job with data-quality gate → JSON Lines in S3](docs/pipeline.png)

## At a glance

| Property | Value |
| --- | --- |
| **What it does** | CSV in S3 → JSON Lines in S3, one object per row |
| **Stack** | AWS Glue 4.x, PySpark, Python 3, S3, Glue Data Catalog |
| **Input** | Any CSV under an S3 prefix (`withHeader=True`, `,`, `"`) |
| **Output** | `format="json"` → newline-delimited JSON, folder per run |
| **Quality gate** | `EvaluateDataQuality` ruleset: `ColumnCount > 0` |
| **Cost model** | Pay per DPU-hour while the run is active |

## Sample input → output

`sample-simple.csv` (10 rows, synthetic people data):

```csv
id,first_name,last_name,email,age,city,salary,joined
1,Liam,Williams,liam.williams1@sample.net,49,Riverside,156973.24,2020-04-18
2,Jane,Williams,jane.williams2@example.com,71,Fairview,50435.05,2024-01-27
```

`sample-simple.jsonl` — the file Glue actually produced:

```json
{"id":"1","first_name":"Liam","last_name":"Williams","email":"liam.williams1@sample.net","age":"49","city":"Riverside","salary":"156973.24","joined":"2020-04-18"}
{"id":"2","first_name":"Jane","last_name":"Williams","email":"jane.williams2@example.com","age":"71","city":"Fairview","salary":"50435.05","joined":"2024-01-27"}
```

Every value is a **string** and objects are **not** wrapped in an array — both are
consequences of CSVs having no schema and of Glue writing JSON Lines.

## How it works

1. **Read** — `create_dynamic_frame.from_options(connection_type="s3", format="csv")` reads every file under the input prefix (`recurse: True`) into a DynamicFrame.
2. **Check** — `EvaluateDataQuality` runs `ColumnCount > 0` and publishes results to the Data Quality context; publishing is `BEST_EFFORT`, so a metrics failure never blocks the load.
3. **Write** — `write_dynamic_frame.from_options(format="json")` lands the records in the output prefix, partitioned by nothing (`partitionKeys: []`).

## Repo layout

```
csv_to_json.py       Glue job script (read → quality → write)
sample-simple.csv    Sample input, 10 rows
sample-simple.jsonl  Sample output kept from a real Glue run
docs/pipeline.png    Architecture diagram (pipeline.svg is the editable source)
screenshots/         Console captures (see screenshots/README.md)
```

## Running it

1. Upload a CSV to your input bucket.
2. Create a Glue job pointing at `csv_to_json.py` — Glue **4.0+** (needs `awsgluedq`), Python 3.
3. Give the job role `s3:GetObject` + `s3:ListBucket` on the input bucket and `s3:PutObject` on the output bucket.
4. Set the `JOB_NAME` argument (the script resolves it via `getResolvedOptions`) and start the run.

> **Before running in your account**, change the two hard-coded paths in `csv_to_json.py`:
> `s3://awss3input-645757704814-ap-southeast-2-an` (input) and `s3://awss3jsonbucket-disha` (output),
> plus the region if you aren't in `ap-southeast-2`.

## Design decisions

- **Managed Glue over a Lambda or a script** — CSV/JSON conversion is embarrassingly parallel; Glue scales on data volume and handles schema drift better than hand-rolled `csv` module code.
- **JSON Lines over a single array** — the output streams into Athena, Redshift `COPY`, or any line-oriented consumer without being parsed whole into memory.
- **Quality check in-flight** — validating inside the same job means bad loads never reach the output prefix, with no separate crawler to schedule.
- **DynamicFrames over DataFrames** — the script was generated from Glue Studio, so it stays editable in the visual editor as well as in code.

## Known limitations / next steps

- **No type inference** — all columns are strings. Add `ResolveChoice` or explicit casts for `age`, `salary`, and `joined`.
- **Many output files** — one file per Spark partition. `coalesce(1)` if a single file is required (at the cost of parallelism).
- **Hard-coded paths** — should be `--INPUT_PATH` / `--OUTPUT_PATH` job parameters.
- **No partitioning** — partition output by `joined` year/month once volume grows.
- **No tests** — a local `pyspark` fixture over `sample-simple.csv` would make the transform CI-testable.

## Screenshots

Glue console captures belong in [`screenshots/`](screenshots/README.md). Once you add the PNGs, uncomment them here:

<!--
![Glue job diagram](screenshots/glue-job-diagram.png)
![Data quality results](screenshots/data-quality-results.png)
![S3 output object](screenshots/s3-output.png)
-->

## License

MIT (add a `LICENSE` file if you publish this).
