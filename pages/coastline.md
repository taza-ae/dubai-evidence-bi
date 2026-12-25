---
title: Land added to Dubai's coast since 1984
description: How much land Dubai has added to its coast since 1984, year by year and by zone, measured from Landsat satellite pictures. A report written in SQL and Markdown with Evidence.
og:
  image: https://raw.githubusercontent.com/taza-ae/dubai-evidence-bi/main/.github/social-preview.png
---

How much land the coast of Dubai has gained since 1984, measured by Taza from satellite pictures. The charts use the Landsat series only, because it is the one that covers every year. The first page is about [rental yields and the price index](./).

```sql total_trend
select
  year,
  land_added_km2
from dubai_open_data.coastline_land_added
where zone = 'all' and source = 'Landsat'
order by year
```

```sql latest
select
  l.year,
  l.land_added_km2 as landsat_km2,
  s.land_added_km2 as sentinel_km2
from dubai_open_data.coastline_land_added l
join dubai_open_data.coastline_land_added s
  on s.zone = l.zone and s.year = l.year and s.source = 'Sentinel-2'
where l.zone = 'all' and l.source = 'Landsat'
order by l.year desc
limit 1
```

<BigValue data={latest} value=landsat_km2 title="Land added since 1984, km² (Landsat)" fmt=num1/>
<BigValue data={latest} value=sentinel_km2 title="The same by Sentinel-2, km²" fmt=num1/>
<BigValue data={latest} value=year title="Latest year" fmt=id/>

The two satellites do not give the same figure. Sentinel-2 has finer pictures (10 m against 30 m), sees narrow channels and breakwaters as water, and so reads lower. Its series starts in 2017.

## Land added, year by year

<AreaChart
  data={total_trend}
  x=year
  y=land_added_km2
  xFmt=id
  yFmt=num0
  yAxisTitle="km² more than in 1984"
  colorPalette={['#257de0']}
/>

## By zone, latest year

```sql zone_latest
select
  case zone
    when 'palm-jebel-ali' then 'Palm Jebel Ali'
    when 'palm-jumeirah' then 'Palm Jumeirah'
    when 'the-world' then 'The World'
    when 'dubai-islands' then 'Dubai Islands'
    when 'jebel-ali-port' then 'Jebel Ali Port'
    when 'port-rashid-maritime-city' then 'Port Rashid and Maritime City'
    when 'dubai-harbour' then 'Dubai Harbour'
    when 'jumeirah-bay' then 'Jumeirah Bay'
    when 'naia-island' then 'Naia Island'
    when 'bluewaters' then 'Bluewaters'
    when 'creek-extension-and-canal' then 'Creek extension and canal'
    else zone
  end as zone_name,
  l.land_km2,
  l.land_added_km2,
  s.land_added_km2 as sentinel_added_km2
from dubai_open_data.coastline_land_added l
left join dubai_open_data.coastline_land_added s
  using (zone, year)
where l.source = 'Landsat' and s.source = 'Sentinel-2' and zone != 'all'
  and year = (select max(year) from dubai_open_data.coastline_land_added)
order by l.land_added_km2 desc
```

<BarChart
  data={zone_latest}
  x=zone_name
  y=land_added_km2
  swapXY=true
  sort=false
  yFmt=num0
  yAxisTitle="km² more than in 1984 (Landsat)"
  colorPalette={['#257de0']}
  chartAreaHeight=340
/>

<DataTable data={zone_latest} rows=11>
  <Column id=zone_name title="Zone"/>
  <Column id=land_km2 title="Land now, km²" fmt=num2/>
  <Column id=land_added_km2 title="Added, Landsat" fmt=num2/>
  <Column id=sentinel_added_km2 title="Added, Sentinel-2" fmt=num2/>
</DataTable>

All figures in km²; "added" is the difference from 1984. A negative figure means the zone now has less land than in 1984: the canal and the creek extension were dug through land.

## Source

- Taza, [dubai-coastline](https://github.com/taza-ae/dubai-coastline): the shoreline of every year traced from Landsat (USGS) and Copernicus Sentinel-2 pictures, with the method and its checks. This report holds only the table of areas by zone and year.
- The figures count all dry ground seen from space, so they differ from developers' figures of plots for sale.
