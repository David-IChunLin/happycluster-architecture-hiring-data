# HappyCluster Architecture Hiring Benchmark Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25674981.svg)](https://doi.org/10.5281/zenodo.25674981)

Open **CC-BY 4.0** quarterly aggregate benchmark dataset tracking architecture & spatial design hiring volume, city demand, CAD/BIM software demand, AI mention rates, and stated annual salary percentiles — published by **[HappyCluster](https://www.happycluster.xyz/data)**.

> **Release `v2026.4.1` (as of 2026-12-25, Zenodo DOI archived)**
> - **Full-year 2026 hiring volume:** `4,421` job listings tracked across Archinect, Dezeen Jobs, and Gooood (`2026-12` marked `is_partial_month=true`).
> - **Verified Extractor `2.1+` window (`2026-09`–`2026-12`):** `1,213` unique ads across `851` canonical studios (`1,197` full-body text covered; `518` clean annual salary disclosures).

- **Live interactive briefing:** https://www.happycluster.xyz/data#open-dataset
- **Methodology & governance:** https://www.happycluster.xyz/methodology
- **Live open roles (free):** https://www.happycluster.xyz/jobs
- **Free AI-agent MCP server (`search_jobs`):** https://github.com/David-IChunLin/happycluster-mcp · https://www.happycluster.xyz/developers

---

## Mirrors & Archival

- **Live Briefing (Canonical Publisher):** https://www.happycluster.xyz/data#open-dataset
- **Zenodo Concept DOI (always latest):** https://doi.org/10.5281/zenodo.25674981 (`v2026.4.1`: https://zenodo.org/records/25674982)
- **Hugging Face Datasets:** https://huggingface.co/datasets/IChunLin/happycluster-architecture-hiring-benchmark
- **Kaggle Datasets:** https://www.kaggle.com/datasets/agentdavid/happycluster-architecture-hiring-benchmark-dataset

---

## Headline Verified Benchmarks (`2026-09` to `2026-12`, Extractor `2.1+`)

### Stated Annual Pay by City (`n >= 5`, ISO 4217, Hourly/Placeholder Excluded)

| City | Currency | `n` | p25 | Median (p50) | p75 |
|---|---:|---:|---:|---:|---:|
| New York, NY | USD | 184 | 78,500 | 90,000 | 102,925 |
| San Francisco, CA | USD | 40 | 82,500 | 95,000 | 118,125 |
| Los Angeles, CA | USD | 36 | 92,250 | 105,000 | 125,625 |
| London, UK | GBP | 16 | 40,000 | 44,000 | 50,625 |
| Boston, MA | USD | 11 | 73,500 | 95,000 | 110,750 |
| Oakland, CA | USD | 7 | 82,500 | 90,000 | 128,750 |
| Culver City, CA | USD | 5 | 97,500 | 110,000 | 130,000 |
| New Orleans, LA | USD | 5 | 82,500 | 82,500 | 87,500 |
| Seattle, WA | USD | 5 | 120,000 | 122,500 | 130,000 |
| Washington, DC | USD | 5 | 87,500 | 95,000 | 115,000 |

### Top Software & Tool Mentions (`n = 1,197` Full-Body Ads)

| Tool | Ads Mentioning | Share of Full-Body Ads |
|---|---:|---:|
| Revit | 602 | 50.3% |
| AutoCAD | 502 | 41.9% |
| Adobe Creative Suite | 453 | 37.8% |
| Rhino | 346 | 28.9% |
| SketchUp | 297 | 24.8% |
| Photoshop | 201 | 16.8% |
| Enscape | 188 | 15.7% |
| InDesign | 171 | 14.3% |
| Microsoft Office | 158 | 13.2% |
| Bluebeam | 113 | 9.4% |

### Monthly AI Mention Share (`full_body_ads`)

| Month | Full-Body Ads | AI Mention Ads | Share | Partial? |
|---|---:|---:|---:|---|
| 2026-09 | 360 | 21 | 5.8% | No |
| 2026-10 | 320 | 29 | 9.1% | No |
| 2026-11 | 273 | 32 | 11.7% | No |
| 2026-12 | 244 | 23 | 9.4% | Yes (`as of 2026-12-25`) |

---

## Dataset Files

Every release lives under `data/<quarter>/` (immutable snapshot) and `data/latest/` (current release), accompanied by Frictionless [`datapackage.json`](./datapackage.json):

| File | Rows (`v2026.4`) | Scope | Description |
|---|---:|---|---|
| `monthly_hiring_volume.csv` | 12 | `2026-01`–`2026-12` | Monthly job volume, canonical studios, source board mix (`archinect`/`dezeen`/`gooood`), and Extractor `2.1+` coverage |
| `city_hiring_volume.csv` | 23 | `2026-09`–`2026-12` (`v2.1+`, `n >= 5`) | Top hiring cities, distinct studios, and share of window |
| `software_skills_demand.csv` | 64 | `2026-09`–`2026-12` (`v2.1+`, `full_body`, `n >= 5`) | Canonical CAD/BIM/design software mention counts and share against explicit `full_body_denominator` |
| `stated_salary_benchmarks.csv` | 10 | `2026-09`–`2026-12` (`v2.1+`, annual, `n >= 5`) | City × ISO 4217 currency `p25 / p50 / p75` annual base pay (hourly & placeholder ads excluded) |
| `ai_mentions_monthly.csv` | 4 | `2026-09`–`2026-12` (`v2.1+`, `full_body`) | Monthly AI mention counts and shares in architecture job ads |

---

## What Is **Not** Included

To respect source job boards, studio privacy, and HappyCluster's commercial platform, this repository contains **strictly aggregated summary statistics**:
- ❌ No raw third-party job ad descriptions or application text
- ❌ No contact emails, phone numbers, or personal data
- ❌ No studio portfolio photographs or image embeddings

For live role links, studio profiles, and portfolio-to-studio visual matching, visit **[happycluster.xyz](https://www.happycluster.xyz)**.

---

## Methodology & Caveats

- Figures come from **published job advertisements**, not official government labor surveys.
- Stated salary percentiles reflect only the subset of ads that explicitly disclose annual base compensation. Hourly contract rates and placeholder values (e.g., `$0`, `$1`) are excluded.
- City × currency salary rows and software/city demand rows require a minimum sample floor of **`n >= 5`**.
- Software and AI mention shares use **`full_body_ads`** (`has_full_body = true`) as their explicit denominator so truncated card listings do not bias percentages downward.
- Earlier 2026 months (`2026-01`–`2026-08`) are included in `monthly_hiring_volume.csv` (deterministic board counts) but excluded from structured pay/skill/AI tables until upgraded to Extractor `2.1+`.

---

## Citation

Licensed under **[CC-BY 4.0](./LICENSE)**. Attribution: link to **https://www.happycluster.xyz/data** and cite DOI **https://doi.org/10.5281/zenodo.25674981**.

```bibtex
@dataset{happycluster_hiring_benchmark_2026_q4,
  author       = {{HappyCluster} and Lin, David I-Chun},
  title        = {HappyCluster Architecture Hiring Benchmark Dataset},
  year         = {2026},
  version      = {2026.4.1},
  publisher    = {HappyCluster / Zenodo},
  doi          = {10.5281/zenodo.25674981},
  url          = {https://doi.org/10.5281/zenodo.25674981},
  note         = {Live briefing: https://www.happycluster.xyz/data (CC-BY 4.0)}
}
```
