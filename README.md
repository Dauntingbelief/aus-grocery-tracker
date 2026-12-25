# Aussie Grocery Basket Tracker

[![CI](https://github.com/Dauntingbelief/aus-grocery-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/Dauntingbelief/aus-grocery-tracker/actions/workflows/ci.yml)

A data pipeline that tracks the prices of 62 Australian supermarket products week by week. The goal is to compare category price changes with the ABS Consumer Price Index (CPI), and to measure how often items go on special and how deep the discounts really are.

**Built with:** Python, pandas, Parquet, AWS (S3, Lambda, Glue, Athena, Budgets), AWS CDK, pytest and GitHub Actions.

## Status

| Part | State |
|:---|:---|
| Price collection template, validation and transform | Built and tested |
| AWS infrastructure (`infra/`) | Built and tested |
| Weekly price data | Not published yet |
| ABS CPI import | Planned |
| Analysis and dashboard | Planned |

## How it works

```mermaid
flowchart LR
    A[Weekly price CSV] -->|upload| B[(S3 raw)]
    B -->|S3 event| C[Lambda: validate and transform]
    C --> D[(S3 Parquet)]
    D --> E[Glue table]
    E --> F[Athena SQL]
```

The same transform also runs locally from the command line, without an AWS account.

## Design choices

- **Hand-collected prices.** Retailer website terms restrict automated collection, so prices are recorded by hand. See [the data sourcing decision](docs/data-sourcing.md).
- **Full rebuild on every upload.** The data is small, so reprocessing everything is quick, and repeated uploads always give the same result.
- **Low cost.** The stack is designed to cost well under $0.10 a month, with a $5 budget alert and a 100 MB scan limit on queries.
- **One schema.** A single definition drives both the Parquet files and the Glue table, and a test fails if they drift apart.

## Quickstart

Requires Python 3.12 or later.

```bash
git clone https://github.com/Dauntingbelief/aus-grocery-tracker.git
cd aus-grocery-tracker
python -m venv .venv
source .venv/bin/activate       # macOS or Linux
.venv\Scripts\activate          # Windows
pip install -e ".[dev]"
pytest
```

The infrastructure tests also need Node.js and `pip install -e ".[dev,infra]"`. Without them, those tests are skipped.

Record and process a week of prices:

```bash
grocery-tracker new-week --date 2026-11-22   # creates a blank CSV to fill in
grocery-tracker validate                     # checks it without writing anything
grocery-tracker transform                    # writes the processed Parquet
```

## Repo layout

```
src/grocery_tracker/   pipeline code: sources, units, transform, categories, CLI
  aws/                 Lambda handler
infra/                 AWS CDK app
data/basket.csv        the fixed basket of tracked products
data/raw/prices/       weekly price CSVs
tests/                 pytest suite, including infrastructure tests
docs/                  guides and decisions
```

## Documentation

- [Data sourcing decision](docs/data-sourcing.md)
- [Weekly price collection guide](docs/collecting-prices.md)
- [Deploying to AWS](docs/deploy.md)

## Acknowledgement

Built with assistance from [Claude Code](https://claude.com/claude-code).
