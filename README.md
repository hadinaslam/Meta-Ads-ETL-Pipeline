# Meta Ads Performance Analytics Pipeline

An Apache Airflow ETL pipeline that ingests, transforms, and loads Meta (Facebook/Instagram)
Ads campaign performance data into PostgreSQL, with analytics queries feeding a Power BI dashboard.

Built as a portfolio project modeling a real use case: a digital marketing agency running
Meta ad campaigns for clients and needing daily performance visibility (spend, CTR, CPC,
conversions, cost-per-conversion) across campaigns, ad sets, and ads.

> **Note on data source:** This pipeline currently runs against a **simulated dataset**
> generated to match the exact schema of Meta's Marketing API (Graph API) insights response
> — because a live Meta Business/Ads account with API access wasn't available at build time.
> The extract step is isolated in a single task (`extract_meta_ads_data`) so it can be
> swapped for a real `facebook_business` SDK call without touching transform/load logic.

## Stack

- **Orchestration:** Apache Airflow 3.0 (via Astro CLI, Docker)
- **Database:** PostgreSQL
- **Data generation:** Python (Faker) — mimics Meta Graph API insights schema
- **Dashboard:** Power BI (CSV export)
- **Verification:** DBeaver

## Architecture

```
[Mock Meta API Generator] --> [Extract Task] --> [Transform Task] --> [Load Task] --> [PostgreSQL]
                                                                                            |
                                                                                      [Power BI Dashboard]
```

## Project Structure

```
meta-ads-pipeline/
├── dags/
│   └── meta_ads_pipeline_dag.py      # Airflow DAG: extract -> transform -> load
├── data_generator/
│   └── generate_meta_ads_data.py     # Simulates Meta Marketing API response data
├── sql/
│   ├── schema.sql                    # Postgres dimension + fact tables
│   └── analytics_queries.sql         # Queries for dashboard / DBeaver verification
├── requirements.txt
└── README.md
```

## Data Model

Star schema:

- `dim_campaign` — campaign_id, name, objective, account_id
- `dim_ad_set` — ad_set_id, name, campaign_id (FK)
- `dim_ad` — ad_id, name, ad_set_id (FK)
- `fact_ad_performance` — daily grain: impressions, reach, clicks, CTR, spend, CPC, CPM, conversions, cost-per-conversion

## Setup

1. **Clone and start Airflow:**
   ```bash
   astro dev init   # if not already an Astro project
   astro dev start
   ```

2. **Create the schema in Postgres:**
   ```bash
   psql -h localhost -U postgres -d postgres -f sql/schema.sql
   ```

3. **Set the Postgres connection in Airflow UI:**
   Admin → Connections → `postgres_default` → host/port/db matching your Docker Postgres.

4. **Trigger the DAG** (`meta_ads_performance_pipeline`) from the Airflow UI, or let the
   daily schedule run it.

5. **Verify data in DBeaver**, then run `sql/analytics_queries.sql` and export results as
   CSV for Power BI import.

## Key Metrics Tracked

- **CTR** (Click-Through Rate) — engagement quality
- **CPC** (Cost Per Click) — efficiency of spend
- **CPM** (Cost Per 1,000 Impressions) — reach cost
- **Cost Per Conversion** — the metric that actually matters to a client paying for leads/sales

## Roadmap

- [ ] Swap mock generator for live Meta Marketing API calls once ad account access is available
- [ ] Add anomaly detection for sudden spend spikes or CTR drops
- [ ] Add Slack/email alerting for underperforming campaigns
