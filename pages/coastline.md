---
title: Dubai Reclaimed Land & Coastline (1984–2026)
---

Satellite-derived annual land reclamation across Dubai's coastal zones from Landsat 5/7/8/9 and Copernicus Sentinel-2 ([taza.ae/open-data/dubai-coastline/](https://taza.ae/open-data/dubai-coastline/)).

```sql zone_latest
select
  zone,
  year,
  land_km2,
  land_added_km2
from dubai_open_data.coastline_land_added
where zone != 'all' and year = 2026
order by land_added_km2 desc
```

```sql total_trend
select
  year,
  land_added_km2
from dubai_open_data.coastline_land_added
where zone = 'all'
order by year
```

<AreaChart
  data={total_trend}
  x=year
  y=land_added_km2
  title="Cumulative Coastal Land Added in Dubai vs. 1984 Baseline (km²)"
  yAxisTitle="Land Added (km²)"
/>

<BarChart
  data={zone_latest}
  x=zone
  y=land_added_km2
  swapXY=true
  title="Net Land Added by Coastal Zone (1984–2026, km²)"
/>

<DataTable data={zone_latest}>
  <Column id=zone title="Coastal Zone"/>
  <Column id=year title="Year" fmt=id/>
  <Column id=land_km2 title="2026 Land (km²)" fmt=num2/>
  <Column id=land_added_km2 title="Added vs. 1984 (km²)" fmt=num2/>
</DataTable>
