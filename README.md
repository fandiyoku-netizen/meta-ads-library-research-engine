# Meta Ads Library Research Engine (Ad Hunter)

A lightweight, browser-based **Growth Engineering & Competitor Intelligence API** built with **Python, FastAPI, Pydantic, and Pandas** in Google Colab. Designed to programmatically fetch, analyze, and visualize active competitor ads from the **Meta Ad Library API** to identify high-longevity ("Winning") creative patterns.

<img width="1256" height="528" alt="Screenshot 2026-12-08 12 09 21" src="https://github.com/user-attachments/assets/d7463e45-08ef-4aef-9bc1-5ca8b24c0bf9" />


---

## Project Overview (STAR Framework)

- **Situation:** Performance marketers and growth teams often spend hours manually scrolling through the Meta Ad Library to identify which competitor creatives are scaling profitably. Without a structured pipeline, creative research is slow, subjective, and hard to track over time.
- **Task:** Architect a clean, self-documenting REST API module capable of querying Meta's Graph API (`ads_archive`), validating responses with strict schemas, flagging long-running ads (>14 active days as a proxy for positive ROAS), and exporting synchronized CSV reports and visualizations.
- **Action:**
  - Built a versioned FastAPI endpoint (`GET /api/v1/research/meta-ads`) with Pydantic response validation and structured HTTP error diagnostics.
  - Engineered a **Dual-Mode Connector**: connects securely to Meta Graph API `v21.0` (`ad_type=ALL`, `ad_active_status=ACTIVE`) via Colab Secrets (`META_ACCESS_TOKEN`), and automatically falls back to a schema-accurate **Simulation Fallback Mode** if the token is missing, expired, or awaiting Meta's `ads_archive` identity permission (`HTTP 400`).
  - Implemented Pandas analytics to compute `active_days`, classify winning ads (`active_days > 14`), rank top performers, and aggregate `publisher_platforms` dominance.
  - Verified API behavior end-to-end using `fastapi.testclient.TestClient` and automated synchronized exports (`competitor_winning_ads_report.csv` + `meta_ads_visualization.png`).
- **Result:** Delivered a zero-setup, reproducible competitor intelligence prototype that converts raw ad library payloads into executive-ready reports and charts in seconds.

---

## Key Features & Architecture

1. **Versioned REST API (`FastAPI` + `Pydantic`)**
   - Endpoint: `GET /api/v1/research/meta-ads?search_terms=skincare&ad_reached_countries=GB&limit=25`
   - Strict input validation (`min_length=2`, `1 <= limit <= 100`) and clear `api_error` diagnostics.
2. **Resilient Dual-Mode Ingestion**
   - **Live Mode (`LIVE_META_API`):** Queries `https://graph.facebook.com/v21.0/ads_archive` using EU/UK commercial ad fields (`ad_creative_bodies`, `ad_delivery_start_time`, `publisher_platforms`, `eu_total_reach`, `ad_snapshot_url`).
   - **Graceful Fallback (`SIMULATION_FALLBACK_*`):** Prevents pipeline crashes when API tokens lack `ads_archive` permissions, making the notebook testable out-of-the-box by reviewers.
3. **Secret Management Hygiene**
   - Never hardcodes credentials; reads `META_ACCESS_TOKEN` securely from Google Colab Secrets or environment variables.

---

## Sample Output Summary (25 Ads Run — `skincare`, `GB`)

*Note: Sample outputs below were generated via the built-in Simulation Fallback mode while live Meta `ads_archive` identity verification is pending.*

| Metric | Value |
| :--- | :--- |
| **Total Ads Captured** | 25 |
| **Winning Ads (>14 Active Days)** | 13 (52.0%) |
| **Longest-Running Ad** | 33 Active Days |
| **Average Active Longevity** | 14.8 Days |
| **Average EU Total Reach** | 59,777 |
| **Top Placement Occurrences** | Audience Network (13), Facebook (10), Messenger (10), Instagram (8) |

---

## Tech Stack

- **Backend & Validation:** Python 3, FastAPI, Pydantic, Requests, `TestClient`
- **Data & Visualization:** Pandas, Matplotlib, Seaborn
- **Environment:** Google Colab (Cloud/Browser-based)

---

## How to Run

1. Open `meta_ads_research_engine.ipynb` in **Google Colab**.
2. *(Optional for Live Data)* Add your verified Meta User Access Token in Colab **Secrets** as `META_ACCESS_TOKEN` and enable Notebook access.
3. Run cells sequentially from top to bottom to test the API endpoint, inspect the top 10 longest-running ads, and generate synchronized CSV and PNG outputs.

---

## Next Roadmap Iterations
- Activate live EU/UK commercial ad pulls upon Meta identity verification approval.
- Add automated weekly scheduling via **GitHub Actions** and send top winning ad alerts to Slack/Telegram.

<img width="1920" height="1280" alt="IMG-20261203-WA8199" src="https://github.com/user-attachments/assets/c563748f-6cb9-4fea-ad0d-03714cf5894a" />
