# Dubai Open Real Estate & Coastline BI (`dubai-evidence-bi`)

Live Evidence.dev BI Report: **https://taza-ae.github.io/dubai-evidence-bi/**
Open Data Portal: **https://taza.ae/open-data/**

An [Evidence.dev](https://evidence.dev/) Business Intelligence as Code (SQL + Markdown) project querying three verified open Dubai datasets from **Taza Open Data** directly from local CSV sources (zero credentials required):

1. **Dubai Net Rental Yields & Service Charges** (`sources/dubai_open_data/areas.csv`, `city.csv` — from [`taza-ae/dubai-net-rental-yields`](https://github.com/taza-ae/dubai-net-rental-yields))
2. **Dubai Official Residential Property Price Index** (`sources/dubai_open_data/rppi_quarterly.csv` — DDSE RPPI 2020-Q1 to 2026-Q3 from [`taza-ae/dubai-official-indices`](https://github.com/taza-ae/dubai-official-indices))
3. **Dubai Reclaimed Coastline (1984–2026)** (`sources/dubai_open_data/coastline_land_added.csv` — from [`taza-ae/dubai-coastline`](https://github.com/taza-ae/dubai-coastline))

## Run Locally

```bash
npm install
npm run sources
npm run dev
```

Build static BI bundle:

```bash
npm run sources
npm run build
```

## License & Contact

Code: MIT · Data: CC BY 4.0 — **Taza** (`info@taza.ae`, https://taza.ae/open-data/).
