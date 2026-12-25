---
title: Dubai Open Real Estate & Coastline BI (Taza)
---

Open, reproducible SQL + Markdown analytics built with [Evidence.dev](https://evidence.dev/) over verified CC BY 4.0 datasets published at [taza.ae/open-data/](https://taza.ae/open-data/).

```sql city_headline
select
  gross_yield_pct,
  net_yield_pct,
  service_charge_drag_points,
  service_charge_share_of_rent_pct,
  service_charge_aed_sqft,
  buildings,
  sales,
  rental_contracts
from dubai_open_data.city
where scope = 'all sizes'
```

<BigValue
  data={city_headline}
  value=net_yield_pct
  title="Citywide Net Yield (%)"
  fmt=num2
/>
<BigValue
  data={city_headline}
  value=gross_yield_pct
  title="Citywide Gross Yield (%)"
  fmt=num2
/>
<BigValue
  data={city_headline}
  value=service_charge_drag_points
  title="Service-Charge Drag (pp)"
  fmt=num2
/>
<BigValue
  data={city_headline}
  value=buildings
  title="Matched Buildings"
  fmt=num0
/>

## Top 15 Dubai Communities by Net Rental Yield

Matched from 15,327 registered DLD apartment sales, 59,819 Ejari rental contracts, and official DLD Mollak service-charge schedules (`dubai-net-rental-yields`).

```sql top_areas
select
  area,
  gross_yield_pct,
  net_yield_pct,
  service_charge_drag_points,
  service_charge_median_aed_sqft,
  price_aed_sqft,
  rent_aed_sqft,
  buildings,
  sales
from dubai_open_data.areas
order by net_yield_pct desc
```

<BarChart
  data={top_areas.slice(0, 15)}
  x=area
  y={['net_yield_pct', 'service_charge_drag_points']}
  swapXY=true
  type=stacked
  title="Net Rental Yield + Service-Charge Drag by Community (%)"
  yAxisTitle="Yield (%)"
/>

## Official DDSE Quarterly Residential Property Price Index (2020–2026)

Base `2024 = 100` from Dubai Data and Statistics Establishment (`dubai-official-indices`).

```sql rppi_series
select
  period,
  period_start,
  rppi_all,
  rppi_flats,
  rppi_villas
from dubai_open_data.rppi_quarterly
order by period_start
```

<LineChart
  data={rppi_series}
  x=period_start
  y={['rppi_all', 'rppi_flats', 'rppi_villas']}
  title="Dubai Residential Property Price Index (Base 2024 = 100)"
  yAxisTitle="Index Value"
/>

## Full 26-Community Net Yield Table

<DataTable data={top_areas} search=true rows=15>
  <Column id=area title="Community"/>
  <Column id=net_yield_pct title="Net %" fmt=num2/>
  <Column id=gross_yield_pct title="Gross %" fmt=num2/>
  <Column id=service_charge_drag_points title="Drag (pp)" fmt=num2/>
  <Column id=service_charge_median_aed_sqft title="SC AED/sqft" fmt=num2/>
  <Column id=price_aed_sqft title="Price AED/sqft" fmt=num0/>
  <Column id=rent_aed_sqft title="Rent AED/sqft" fmt=num1/>
  <Column id=sales title="Sales" fmt=num0/>
</DataTable>

---

**Sources & Attribution:** [Taza Open Data](https://taza.ae/open-data/) · [Net Rental Yields Study](https://taza.ae/research/dubai-net-yields-2026/) · [Dubai Official Indices](https://github.com/taza-ae/dubai-official-indices) · [Dubai Coastline](https://taza.ae/open-data/dubai-coastline/) · Contact: `info@taza.ae` · License: CC BY 4.0 / MIT.
