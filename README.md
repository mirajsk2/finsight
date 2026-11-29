# FinSight

FinSight is an AI/ML-assisted wealth analytics project built around the three supplied datasets. It treats supplied market recommendations as historical labels, not future outcomes or profitable trading advice. Portfolio price history is market data and does not represent customer holdings. No live prices are fabricated.

## Current milestone

Week 1 foundation: repository structure, source review, architecture/evaluation documentation, and an executable local data-ingestion and quality-report pipeline. The repository began with three CSV inputs and no application code. Python is not installed in the current execution environment; the Python implementation is provided, while `npm run pipeline` runs an equivalent dependency-free Node pipeline to create the initial auditable artifacts. The actual Python pipeline still needs a Python 3.11+ environment for execution and model work.

## Supplied inputs

- `finsight_portfolio_data.csv`: historical prices, eight equities and NIFTY 50.
- `finsight_risk_profiles (1).csv`: four example investor profiles. The 110% upper equity bound is flagged for manual review and never silently corrected.
- `finsight_market_signals.csv`: historical indicator snapshots and recommendation labels. Repeated ticker/date keys, large price moves, and inconsistent sector mappings are retained and reported pending provenance review.

Raw source files stay at the project root, unchanged. Pipeline outputs are written under `data/`.

## Run the initial pipeline

Requirements: Node.js 20+ for the local runner. For Python pipeline and ML work, install Python 3.11+ and `pip install -r requirements.txt`.

```powershell
npm.cmd run pipeline
```

Python entry point after Python is available:

```powershell
python -m ml.pipelines.pipeline --input-dir . --output-dir data
```

Outputs include validated copies, processed market/price data, quarantine candidates (none are automatically excluded in the initial audit), and `data/reports/data_quality_report.md` plus machine-readable JSON.

## Architecture and research

See [docs/architecture.md](docs/architecture.md), [docs/research_review.md](docs/research_review.md), [docs/data_dictionary.md](docs/data_dictionary.md), and the Week 1 report at [docs/data_quality_report.md](docs/data_quality_report.md). Diagrams use Mermaid.

## Database direction

The eventual system uses MySQL 8.4 LTS exclusively, with InnoDB, SQLAlchemy, PyMySQL and Alembic. Never commit `.env`. The project currently has no database service or API; these are subsequent milestones, not completed features.

## Responsible use

This project is an analytical prototype, not financial advice. Expected returns in the sample risk file are assumptions. Market data adjustment status is unknown. The recommendation target may encode the supplied indicators, so label leakage and label quality must be investigated before any model is used. No user holdings or live quotes are provided by the supplied files.
