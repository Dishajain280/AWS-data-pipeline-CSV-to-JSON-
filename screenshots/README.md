# Screenshots

The main README expects three console captures. Save them here with these exact names
so the `![...]` lines in `README.md` work once uncommented.

| File | What to capture | Where |
| --- | --- | --- |
| `glue-job-diagram.png` | The Glue Studio visual canvas showing the three nodes (Amazon S3 source → EvaluateDataQuality → Amazon S3 target). | Glue Studio → your job → **Visual** tab |
| `data-quality-results.png` | A run's data-quality scorecard, so the reviewer can see the ruleset passing. | Glue → job run → **Data quality** tab |
| `s3-output.png` | The output bucket listing with the `part-r-00000` object and its size. | S3 console → output bucket |

## Capture tips

- Crop to the relevant panel — full-browser screenshots with the bookmark bar and personal
  account menus look unpolished in a portfolio repo.
- Blur or avoid account IDs, ARNs and email addresses if the repo is public.
- Keep each file under ~500 KB (`.png`), and keep the 3:2-ish aspect ratio for a tidy grid.

## Enabling them in the README

Open `README.md`, find the `## Screenshots` section, and remove the `<!--` and `-->`
comment markers around the three image lines:

```markdown
![Glue job diagram](screenshots/glue-job-diagram.png)
![Data quality results](screenshots/data-quality-results.png)
![S3 output object](screenshots/s3-output.png)
```

Until then the README shows no broken images, which matters more than showing empty frames.
