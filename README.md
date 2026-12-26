# koshiran
Koshiran (derived from Kosha(treasury/curated store) + Hiranmaye(Golden Lady)) is a free, open-source batch ETL & serving data engineering pipeline that pairs wardrobe garments into weather-aware, style-scored outfits across occasions (office, semi-formal, formal, informal, day out, date night, gym, sports).
It mirrors a production medallion lakehouse architecture locally using Python, PySpark, Parquet, SQL (SQLite), Flask REST APIs, Shell scripting, and Jenkins CI/CD

## Architecture

```text
data/raw_images/ (Multi-format: PNG, JPG, WEBP, etc.)
        │
        ▼
src/ingestion.py          ──► SHA-256 deduplication, color/hue extraction
        │                     Writes Silver Parquet: data/silver/garments/
        ▼
src/spark_pairing_job.py  ──► PySpark cross-category pairing & style scoring
        │                     Writes Gold Parquet: data/gold/outfit_candidates/
        ▼
tests/test_data_quality.py──► PK uniqueness, temp bounds, referential integrity
        │
        ▼
src/load_gold_to_sqlite.py──► Loads Silver & Gold into SQLite (data/wardrobe.db)
src/weather_client.py     ──► Fetches live weather (Open-Meteo, no API key)
        │
        ▼
src/api_server.py         ──► Flask REST API: OOTD, multi-option, anchor-item, rejections
