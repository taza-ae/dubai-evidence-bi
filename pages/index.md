---
title: Dubai rental yields by area and the official price index
description: A report written in SQL and Markdown with Evidence over open tables about Dubai homes - apartment rental yields in 26 areas before and after the building service charge, and the official quarterly home price index.
og:
  image: https://raw.githubusercontent.com/taza-ae/dubai-evidence-bi/main/.github/social-preview.png
---

A report written in SQL and Markdown with [Evidence](https://evidence.dev/) over open tables about Dubai homes. Every chart below is a query you can read, and the tables are CSV files in the repository. The second page is about [land added to the coast](./coastline).

```sql city_headline
select
  net_yield_pct as net_yield,
  gross_yield_pct as gross_yield,
  service_charge_drag_points as charge_takes,
  service_charge_aed_sqft as charge_aed_sqft,
  buildings,
  sales,
  rental_contracts,
  period
from dubai_open_data.city
where scope = 'all sizes'
```

<BigValue data={city_headline} value=net_yield title="Yield after the service charge" fmt='0.00"%"'/>
<BigValue data={city_headline} value=gross_yield title="Yield before it" fmt='0.00"%"'/>
<BigValue data={city_headline} value=charge_takes title="The charge takes, points" fmt=num2/>
<BigValue data={city_headline} value=buildings title="Buildings counted" fmt=num0/>

Apartments in finished buildings, city, all sizes, 12 months of records ({city_headline[0].period.replace('/', ' to ')}): {fmt(city_headline[0].sales, 'num0')} registered sales and {fmt(city_headline[0].rental_contracts, 'num0')} rental contracts in the same {fmt(city_headline[0].buildings, 'num0')} buildings.

## Rental yield by area

The 15 areas with the highest yield after the service charge. The whole bar is the yield before the charge.

```sql areas
select
  area,
  net_yield_pct as net_yield,
  gross_yield_pct as gross_yield,
  service_charge_drag_points as charge_takes,
  service_charge_median_aed_sqft as charge_aed_sqft,
  price_aed_sqft,
  rent_aed_sqft,
  buildings,
  sales
from dubai_open_data.areas
order by net_yield_pct desc
```

```sql top_areas
select
  area,
  net_yield_pct as "After the service charge",
  service_charge_drag_points as "Taken by the charge"
from dubai_open_data.areas
order by net_yield_pct desc
limit 15
```

<BarChart
  data={top_areas}
  x=area
  y={['After the service charge', 'Taken by the charge']}
  swapXY=true
  type=stacked
  sort=false
  yFmt='0"%"'
  colorPalette={['#00b894', '#f47230']}
  chartAreaHeight=420
/>

## All 26 areas

<DataTable data={areas} search=true rows=26>
  <Column id=area title="Area"/>
  <Column id=net_yield title="After the charge" fmt='0.00"%"'/>
  <Column id=gross_yield title="Before it" fmt='0.00"%"'/>
  <Column id=charge_takes title="Charge takes, points" fmt=num2/>
  <Column id=charge_aed_sqft title="Charge, AED per sq ft" fmt=num2/>
  <Column id=price_aed_sqft title="Price, AED per sq ft" fmt=num0/>
  <Column id=rent_aed_sqft title="Rent, AED per sq ft" fmt=num1/>
  <Column id=buildings title="Buildings" fmt=num0/>
  <Column id=sales title="Sales" fmt=num0/>
</DataTable>

The yield after the service charge deducts that charge only. Vacancy, letting fees, repairs and loan interest are not deducted. The method and its limits are in [the study](https://taza.ae/research/dubai-net-yields-2026/).

## Official home price index, by quarter

Residential Property Price Index of the Dubai Data and Statistics Establishment, 2024 = 100.

```sql rppi_series
select
  period_start,
  period,
  rppi_all as "All homes",
  rppi_flats as "Flats",
  rppi_villas as "Villas"
from dubai_open_data.rppi_quarterly
order by period_start
```

<LineChart
  data={rppi_series}
  x=period_start
  y={['All homes', 'Flats', 'Villas']}
  yFmt=num0
  yMin=40
  colorPalette={['#257de0', '#00b894', '#f47230']}
/>

## Sources

- Yields: Taza, [dubai-net-rental-yields](https://github.com/taza-ae/dubai-net-rental-yields), from Dubai Land Department open data.
- Price index: Dubai Data and Statistics Establishment, open data on the Dubai Data portal, as kept in [dubai-official-indices](https://github.com/taza-ae/dubai-official-indices).
- The tables are copies taken when the report was built. The publishers have not reviewed or endorsed this page.
- Code and queries of this report: [github.com/taza-ae/dubai-evidence-bi](https://github.com/taza-ae/dubai-evidence-bi).
