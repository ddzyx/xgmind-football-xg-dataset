# XG Mind — Open Historical Football Match & xG Benchmark Dataset

[![Harvard Dataverse DOI](https://img.shields.io/badge/DOI-10.7910%2FDVN%2FIJ84J8-1e40af)](https://doi.org/10.7910/DVN/IJ84J8)
[![Terminal](https://img.shields.io/badge/XG%20Mind-xgmind.com-10b981)](https://xgmind.com/)
[![Public Ledger](https://img.shields.io/badge/Open%20Ledger-Verified-blue)](https://xgmind.com/performance/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> *Compiled from publicly available sports statistics and processed by XG Mind Data Engine ([https://xgmind.com](https://xgmind.com/)).*

Daily updated normalized historical match statistics, expected goals (xG) archive (30-day lag cutoff for open distribution), and cross-league empirical baselines compiled from **105,859 completed official fixtures** (GitHub mirrors sync daily; Hugging Face and Kaggle sync weekly on Sundays).

- **xG Match Archive (30-day lag)**: **25,830 completed fixtures** with non-null `xg_home` & `xg_away` (25,830 verified; anonymized `QXC-*` `match_id`)
- **League Empirical Baselines**: **127 competitions** aggregated in `league_empirical_benchmarks.csv`
- **Last Automated Sync**: 2026-12-20 20:30 UTC
- **Files**: `data/european_football_xg_matches.parquet` (full 30-day lagged archive), `data/european_football_xg_matches.csv` (full 25,830 xG fixtures), `data/league_empirical_benchmarks.csv`
- **Academic Citation (Harvard Dataverse)**: [10.7910/DVN/IJ84J8](https://doi.org/10.7910/DVN/IJ84J8) ([Harvard Dataverse Landing Page](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/IJ84J8))
- **Fresh <30-Day & Pre-Match Live Data**: Available via [QiuXiaoCe Live Data API](https://www.qiuxiaoce.com/data-account/) (500 free trial credits).

## Column Schema (`european_football_xg_matches`)

| Column | Description |
| :--- | :--- |
| `match_id`, `match_date`, `season_year`, `league_code`, `league`, `country`, `round` | Normalized competition (anonymized `QXC-LG-*` code + country) & kickoff metadata |
| `home_team`, `away_team` | Standardized club names |
| `home_score`, `away_score`, `half_home_score`, `half_away_score` | Official full-time and half-time goals |
| `xg_home`, `xg_away` | Expected goals (xG) |
| `shots_total_*`, `shots_on_target_*`, `corners_*`, `possession_*` | Match technical statistics |
| `total_goals`, `result` | Derived total goals and `H`/`D`/`A` full-time outcome |

## Official Links & Live API Access

- **XG Mind Terminal**: https://xgmind.com/
- **Public Verification Ledger**: https://xgmind.com/performance/
- **Chinese Open Benchmark & Audited Ledger**: https://www.qiuxiaoce.com/open-benchmark/
- **Live Pre-Match Data API (500 Free Trial Credits)**: https://www.qiuxiaoce.com/data-account/
- **Methodology & Calibration**: https://xgmind.com/methodology/
- **Harvard Dataverse DOI**: https://doi.org/10.7910/DVN/IJ84J8
