# SpendGuard

GPU-accelerated personal finance anomaly detector — built for the **GRN AI APAC Hackathon (Gen AI Academy, Google Cloud + NVIDIA + H2S)**, Data Intelligence Challenge track.

**Team:** Brain Challengers
**Members:** Konijeti Venkata Seshu Babu · Ummadisetti Mounika · Syed Adnan

---

## The Problem

Anyone managing personal finances across multiple accounts and cards has no easy way to spot an unusual charge buried in 5,000+ ordinary transactions a year. Manually scrolling bank statements to catch overspending, duplicate charges, or one-off unusual costs doesn't scale.

## What SpendGuard Does

Turns a year of raw bank transactions into a short, ranked list of the handful that actually deserve a second look.

- Ingests transaction data
- Cleans and categorizes it
- Runs GPU-accelerated anomaly detection (z-score based) to flag unusually large or out-of-pattern charges
- Loads flagged results into BigQuery
- Drives a dashboard showing spend trends + a ranked "transactions worth reviewing" list, each with a risk score

Result: hours of manual scrolling replaced with a few seconds of review.

---

## Architecture

```
Data Ingestion & Cleaning  →  GPU-Accelerated Analysis  →  Storage & Decision Layer  →  AI Assistant
   (Google Colab, GPU)         (NVIDIA cuDF/cudf.pandas)      (BigQuery)                 (Gemini API)
   parsed, deduplicated,       aggregation + z-score          flagged transactions       natural-language
   categorized                 anomaly detection               → dashboard + alerts       Q&A on flagged results
```

Pipeline stages: **Ingest → Clean → Analyze → Accelerate → Visualize**

---

## Tech Stack

| Component | Tool | Why |
|---|---|---|
| Data warehouse | Google BigQuery | Serverless, no infra setup, scales from demo data to millions of real transactions with zero pipeline changes |
| GPU acceleration | NVIDIA cuDF (`cudf.pandas`) | Drop-in pandas replacement — identical code benchmarked on CPU and GPU, no rewrites |
| Compute | Google Colab (T4 GPU runtime) | Free GPU access for prototyping |
| AI assistant | Gemini API | Natural-language Q&A over flagged transactions inside the dashboard |
| Dashboard | HTML/JS (Chart.js-style static + interactive) | Loads `dashboard_data.json`, no deployment dependency |

**Two-tool requirement met:** BigQuery (Google Cloud) + NVIDIA cuDF (acceleration layer).

---

## Acceleration Proof

Same analysis code run unchanged on CPU (pandas) vs GPU (cudf.pandas) at increasing data scale:

| Data size multiplier | Rows | Pattern |
|---|---|---|
| 1x | 5,000 | CPU faster (GPU transfer overhead dominates) |
| 5x–20x | 25,000–100,000 | Crossover zone |
| 50x | 250,000 | GPU pulls ahead and keeps widening the lead |

**Takeaway:** CPU wins below ~100K rows; GPU wins above it — the exact pattern a growing transaction history follows. This is a measured crossover point, not an assumed "GPU is always faster" claim.

See `cpu_vs_gpu.png` for the chart.

---

## Features

- Automated transaction ingestion and cleaning
- Category-wise spend aggregation and z-score anomaly detection
- GPU-accelerated pipeline (NVIDIA cuDF via cudf.pandas)
- BigQuery-backed results table for downstream dashboards
- Ranked "transactions worth reviewing" alert list with risk scores
- Spend-by-category and monthly trend visualizations
- Gemini-powered chat assistant for natural-language questions about spending

---

## Repo Contents

```
├── spendguard_pipeline.ipynb     # Full Colab notebook (ingest → clean → analyze → benchmark → export)
├── transactions.csv              # Synthetic transaction dataset (reproducible, privacy-safe)
├── dashboard_data.json           # Exported pipeline results consumed by the dashboard
├── SpendGuard_Dashboard.html     # Interactive dashboard (load dashboard_data.json to populate)
├── cpu_vs_gpu.png                 # CPU vs GPU runtime benchmark chart
├── spend_by_category.png          # Category spend chart
├── monthly_trend.png              # Monthly spend trend chart
└── README.md
```

---

## How to Run

1. Open `spendguard_pipeline.ipynb` in Google Colab
2. Runtime → Change runtime type → T4 GPU
3. Run all cells top to bottom (generates synthetic data, runs CPU baseline, restarts runtime, installs cuDF, runs GPU pipeline, benchmarks, exports JSON)
4. Download the generated `dashboard_data.json`
5. Open `SpendGuard_Dashboard.html` in a browser → click **Load dashboard_data.json** → select the file

To use a different dataset: replace `transactions.csv` with the same columns (`date`, `category`, `merchant`, `amount`), rerun the pipeline, re-export, reload into the dashboard. No HTML changes needed.

---

## Why These Design Choices

- **Synthetic data:** full control over exact anomaly count, reproducible for judges, zero privacy risk — no change to pipeline or acceleration proof
- **cudf.pandas over rewriting in RAPIDS APIs directly:** lets CPU and GPU be benchmarked honestly on identical code, the same way a real team would adopt it
- **BigQuery over a custom DB:** zero infra, works in free Sandbox tier, scales without pipeline changes
- **Interactive dashboard over static charts only:** makes "decision support" tangible — filter by category, sort flagged list, toggle CPU/GPU runtime live
