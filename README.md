**Live site: https://rorymiles.github.io/fire-danger-site/**

# Scotland Fire Danger Forecast: how it works

**Research prototype. Not for operational use.** The maps show weather conditions in which a fire could start and spread if one were ignited. They are not a forecast of where fires will happen. Public wildfire warnings in Scotland are issued by the Scottish Fire and Rescue Service (SFRS) with the Scottish Wildfire Forum (SWF).

This page explains, step by step, where the numbers come from: which weather data are used, how each index is calculated, how the class bands were chosen, how the calculations are checked, and what the known limitations are. Everything on the site is produced automatically each day by the same code; nothing is adjusted by hand.

## Contents
1. What the site shows
2. The daily workflow
3. Weather data
4. From weather to daily inputs
5. The indices: FFMC, ISI, DMC, DC, GSI and iGSI
6. Class bands and colours
7. How the thresholds were chosen
8. How the calculations are checked
9. Known limitations
10. Licence and data credits
11. References

## 1. What the site shows

For each day from today (day 0) to four days ahead (day 4), the site shows six indices on a map of Scotland:

| Index | Short for | What it describes | Responds over |
| --- | --- | --- | --- |
| FFMC | Fine Fuel Moisture Code | How dry dead grass, leaf litter and other fine fuels are, so how easily a fire would start | hours to a day |
| ISI | Initial Spread Index | FFMC combined with wind: how fast a fire would spread | the same day |
| DMC | Duff Moisture Code | Moisture of the loosely packed organic layer under the surface | about 2 weeks |
| DC | Drought Code | Moisture of deep, compact organic soil (long-term dryness) | about 2 months |
| GSI | Growing Season Index, 28-day mean | Whether live vegetation is growing (green, moist) or dormant or stressed (drier, more flammable) | weeks |
| iGSI | Daily Growing Season Index | The same, day by day, without smoothing | the same day |

FFMC, ISI, DMC and DC come from the Canadian Forest Fire Weather Index (FWI) System (Van Wagner 1987), which is used across Europe by the European Forest Fire Information System (EFFIS). GSI comes from the live-fuel part of the US National Fire Danger Rating System (NFDRS, version 4; Jolly et al. 2005). The two together describe both dead and live fuel. GSI and iGSI are labelled *live fuel* on the maps.

Each index is shown from three sources side by side:
- **ECMWF IFS**: our calculation from the European Centre for Medium-Range Weather Forecasts global model, on a 0.1° grid (about 11 km north–south by 6 km east–west at Scottish latitudes).
- **Met Office UKV 2 km**: our calculation from the Met Office UK model, on a 0.02° grid (about 2 km).
- **EFFIS**: the European Forest Fire Information System's own FWI values, shown for comparison. They are not used in our calculation, and are shown with the same Scottish class bands as ours.

The **interactive map** (the page the site opens on) lets you choose index, source and day, and shows every index for any cell when you point at it. The **day sheets** show all indices and sources for one day on one image. The **summary table** gives the share of Scotland's land at or beyond each threshold.

## 2. The daily workflow

The whole system runs on a small computer (a Raspberry Pi) once a day:

1. **10:45 UTC: start.** If the ECMWF 00 UTC run is not yet complete, the Pi stops quietly and tries again at **14:15 UTC**.
2. **Update the code** from the project's code repository, so every run uses the latest tested version. If a new version fails, the Pi goes back to the last version that worked, runs that instead and reports it by e-mail.
3. **Collect the weather** (section 3): the recent past from ERA5-Land, the days ERA5-Land does not yet cover from ECMWF, and the forecast from ECMWF and the Met Office.
4. **Calculate** the indices for every grid cell, for the past (to "spin up" the indices, section 5) and for the five forecast days.
5. **Draw** the interactive map and the day sheets, and fetch EFFIS's values for comparison.
6. **E-mail** a summary to the project team.
7. **Publish** this website: the map, the day sheets and the summary table for the last five runs. No data files are published.

A run that fails leaves the previous day's site in place, and the team is told by e-mail.

## 3. Weather data

| Source | Used for | Grid | Time steps | Licence |
| --- | --- | --- | --- | --- |
| ERA5-Land (Copernicus Climate Change Service, produced by ECMWF) | Past weather, up to about 6 days before today | 0.1° | hourly | CC BY 4.0 |
| ERA5 single levels (fallback if ERA5-Land is unavailable) | Past weather | 0.25° | hourly | CC BY 4.0 |
| ECMWF IFS open data, 00 UTC run | The days between the end of ERA5-Land and today (first 24 h of each day's run), and the forecast for days 0–4 | 0.1° (0.25° interpolated if 0.1° is unavailable) | 3-hourly | CC BY 4.0 |
| Met Office UKV deterministic 2 km (Registry of Open Data on AWS) | The forecast for days 0–4 in the UKV rows | 2 km | hourly to 54 h, then 3-hourly | CC BY-SA 4.0 |
| EFFIS fire danger forecast (Copernicus Emergency Management Service) | Comparison only | about 8 km | daily | CC BY 4.0 |
| Natural Earth | Coastlines | 1:10 million | – | public domain |

Notes:
- **Variables** used from every source: 2 m air temperature, 2 m dewpoint, 10 m wind speed (from its two components), and precipitation. The Met Office fields are screen-level temperature and dewpoint, 10 m wind speed and hourly or 3-hourly precipitation accumulations.
- **Met Office run used:** the newest "Medium" run (03 or 15 UTC; these reach 120 hours ahead) that is at least 4 hours old by 10 UTC. If the UKV run is missing, or its mean temperature differs from ECMWF's by more than 8 °C over the overlap (a sign of corrupt data), it is not used and only the ECMWF and EFFIS rows are shown.
- **UKV on the 2 km grid:** each 2 km cell takes the nearest UKV grid point. The past weather for those cells (before the UKV run starts) is the same ERA5-Land and ECMWF data, interpolated to 2 km, so the two rows share their history and differ only in the forecast.
- **ERA5-Land** is a land-only dataset, so coastal and island cells that it marks as sea are filled from neighbouring land cells. Its precipitation is stored as an accumulation since 00 UTC and is converted to hourly amounts.
- **Units:** temperatures are converted from kelvin to °C, wind from m/s to km/h, precipitation from metres to millimetres.

## 4. From weather to daily inputs

The FWI System is defined for one weather observation a day at **local standard noon** (Lawson and Armitage 2008). In Scotland that is **12:00 UTC** (13:00 BST in summer). For each grid cell and day:

| Input | Definition | Used by |
| --- | --- | --- |
| Noon temperature | 2 m temperature at 12 UTC | FFMC, DMC, DC |
| Noon relative humidity | from 12 UTC temperature *T* and dewpoint *T*<sub>d</sub>: RH = 100 × e(*T*<sub>d</sub>) / e(*T*), with e(*T*) = 610.78 × exp(17.2694 *T* / (*T* + 238.3)) Pa (Tetens form, Murray 1967) | FFMC, DMC |
| Noon wind | 10 m wind speed at 12 UTC, km/h | FFMC, ISI |
| 24-hour rain | total precipitation from 12 UTC the day before to 12 UTC on the day | FFMC, DMC, DC |
| Daily minimum and maximum temperature | over the UTC calendar day | GSI |
| Mean dewpoint | over the UTC calendar day | GSI |
| Daily precipitation | 00–24 UTC total | GSI |

ERA5-Land is hourly. ECMWF and the later UKV forecast hours are 3-hourly, so on forecast days the daily minimum and maximum come from 3-hourly values and are slightly less extreme than the true ones. 12 UTC is one of the 3-hourly steps, so the noon values are exact model values.

## 5. The indices

The FWI codes are "moisture bookkeeping" indices: each day's value is yesterday's value, wetted by rain and dried by the weather. They therefore need a run of past days before the forecast starts. GSI needs 28 days of rain and then a 28-day average. The system starts from the standard start-up values and runs through **60 days** of past weather before the forecast, enough for FFMC (which forgets its starting value within days), ISI, DMC (a few weeks) and GSI (56 days).

### 5.1 Fine Fuel Moisture Code (FFMC)

FFMC (0–101; higher = drier) tracks the moisture content *m* (%) of litter and fine fuels. It is calculated exactly as in Van Wagner (1987) and Van Wagner and Pickett (1985):

1. Convert yesterday's FFMC to moisture: *m*<sub>o</sub> = 147.2 (101 − F) / (59.5 + F).
2. **Rain:** if the 24-hour rain exceeds 0.5 mm, the first 0.5 mm is taken as caught by the canopy and the rest wets the fuel, with an extra term when the fuel is already very wet; moisture is capped at 250 %.
3. **Drying or wetting toward equilibrium:** the equilibrium moisture contents for drying (*E*<sub>d</sub>) and wetting (*E*<sub>w</sub>) depend on relative humidity and temperature. If the fuel is wetter than *E*<sub>d</sub> it dries towards it, if drier than *E*<sub>w</sub> it absorbs moisture towards it, at log rates that increase with temperature and wind and fall with humidity.
4. Convert back: F = 59.5 (250 − *m*) / (147.2 + *m*).

Start-up value: 85.

### 5.2 Initial Spread Index (ISI)

ISI combines the day's FFMC with the noon wind speed *W* (km/h), Van Wagner (1987):

ISI = 0.208 × f(W) × f(F), with f(W) = exp(0.05039 *W*) and f(F) = 91.9 exp(−0.1386 *m*) (1 + *m*<sup>5.31</sup> / (4.93 × 10<sup>7</sup>)), where *m* is the fine-fuel moisture from the FFMC.

ISI roughly doubles with every 14 km/h of extra wind. Because the model wind is an average over a grid cell, it is smoother than at an exposed weather station, so ISI tends to read low in exposed places.

### 5.3 Duff Moisture Code (DMC) and Drought Code (DC)

Both follow Van Wagner (1987), with the choices below:

- **DMC:** rain above 1.5 mm is reduced to "effective rain" and lowers the code; drying increases it in proportion to (temperature + 1.1) × (100 − RH) × an effective day length *L*<sub>e</sub> for the month.
- **DC:** rain above 2.8 mm lowers it; drying increases it with temperature plus a seasonal day-length factor *L*<sub>f</sub>.
- **Day length (our choice):** the standard monthly factors *L*<sub>e</sub> and *L*<sub>f</sub> are for about 46° N. Scotland lies at 54.5–61° N, where summer days are longer and winter days shorter. With the setting `DMC_DC_DAYLENGTH_ADJUST` on (the default), each cell's factors are scaled by the ratio of its mid-month day length to that at 46° N (only the positive *L*<sub>f</sub> values; the winter −1.6 values are kept). This is a departure from the standard tables (as used, for example, in the Canadian Forest Service's `cffdrs` package), and is one possible reason our DMC and DC differ from EFFIS's.
- **Start-up:** DMC 6 and DC 15, the standard spring values, on 1 March each year. When only 60 days of history are used, DMC is started at the beginning of those 60 days instead; it settles within a few weeks.
- **On the website's computer our own DC is switched off** (`OWN_DC = False`): DC is the only index that needs the weather back to 1 March, which is too much for a small computer. Its ECMWF and UKV buttons are greyed out on the map, and **EFFIS's DC is shown instead**.
- **DMC and DC class bands are placeholders**, not yet tuned to Scotland (section 6).

### 5.4 Growing Season Index (GSI and iGSI)

The GSI (Jolly et al. 2005), used in the US NFDRS version 4 to estimate the moisture of live fuels, multiplies four "brakes", each between 0 (growth fully stopped) and 1 (no limit):

| Brake | Variable | Fully on (value 0) | Off (value 1) | Origin |
| --- | --- | --- | --- | --- |
| Cold | daily minimum temperature | −2 °C or colder | 5 °C or warmer | NFDRS4 default |
| Day length | hours of daylight at the cell's latitude | 10 h or less | 11 h or more | NFDRS4 default |
| Dryness of the air (VPD) | daily vapour pressure deficit, es(Tmax) − es(mean dewpoint) | at or above the cell's own 95th percentile | at or below its 75th percentile | **Scottish recalibration** (NFDRS4 default: 900 to 4100 Pa) |
| Drought | rain over the last 28 days | 0 mm | 10 mm or more | our addition (off by default in NFDRS4) |

Between the two limits each brake rises in a straight line from 0 to 1.

**iGSI** = cold × day length × VPD × drought, each day. **GSI** = the 28-day average of iGSI (NFDRS4 uses 21 days).

Why the changes: Scotland's air is rarely as dry as the US defaults assume (the median 75th and 95th percentiles of daily maximum VPD across Scottish cells are about 450 and 830 Pa, against the US brake of 900–4100 Pa). With the US values the VPD brake would almost never act here. The percentiles come from each cell's own ERA5-Land climate (reference years 1991–1995). Day length uses each cell's latitude and the solar declination formula of FAO-56 (Allen et al. 1998).

Low GSI or iGSI means live vegetation is dormant, cured or stressed, so **low values mean more danger**. The calibration (section 7) found that GSI and iGSI help in **summer** (June–September) and add little or nothing in spring. In spring the modelled green-up comes too early for Scottish moorland. **Outside June–September the site greys GSI and iGSI out** and says why (`GSI_SEASON_ONLY` in the code). They are still calculated.

## 6. Class bands and colours

FFMC, ISI, DMC and DC use the same five classes and colours (yellow to dark red), and so do EFFIS's values. GSI and iGSI use brown (dry, stressed) to green (growing).

| Class | FFMC | ISI | DMC (placeholder) | DC (placeholder) |
| --- | --- | --- | --- | --- |
| Low | below 50 | below 0.5 | below 15 | below 100 |
| Moderate | 50 to below 70 | 0.5 to below 1.5 | 15 to below 30 | 100 to below 200 |
| High | 70 to below 80 | 1.5 to below 2.5 | 30 to below 45 | 200 to below 300 |
| Very High | 80 to below 85 | 2.5 to below 4.5 | 45 to below 60 | 300 to below 400 |
| Extreme | 85 and above | 4.5 and above | 60 and above | 400 and above |

| Live fuel | Classes | Flags reported (summer only) |
| --- | --- | --- |
| GSI (28-day mean) | below 0.2 dormant · 0.2–0.5 stressed · 0.5–0.6 stressed · 0.6–0.8 active · 0.8 and above active | GSI ≤ 0.6 and GSI ≤ 0.5 |
| iGSI (daily) | 0 (brake fully on) · 0–0.2 · 0.2–0.5 · 0.5–0.8 · 0.8 and above | iGSI = 0 and iGSI ≤ 0.5 |

The names Low to Extreme follow the wording SFRS and SWF use in their warnings, but these bands are **draft** and do not by themselves amount to a warning.

## 7. How the thresholds were chosen

The FFMC, ISI, GSI and iGSI thresholds were tested against **wildfires recorded in Scotland**, using the same code as the forecast:

- **Fires:** NatureScot records of wildfire and muirburn extents from 2018 onwards plus hand records; fires of 10 ha or more; 489 events after screening and removal of duplicates, 473 with usable weather.
- **Weather:** ERA5-Land at each fire's cell, for the 56 days before the fire and the fire day.
- **Measures:** for each threshold, the share of fires at or beyond it (*capture*), the share of all Scottish cell-days in that season at or beyond it (*flagged*), and their difference (*skill*; 0 = no better than chance). Confidence intervals resample whole weeks, because fires in the same week share weather.
- **Muirburn:** fires between 1 October and 15 April may include planned burns, so the main spring result uses only fires outside that season.

Main results:

| Rule | Spring, outside the muirburn season (95 fires): captured / days flagged | Summer, June–September (18 fires): captured / days flagged |
| --- | --- | --- |
| FFMC ≥ 80 (Very High) | 75 % / 13 % | 78 % / 20 % |
| FFMC ≥ 85 (Extreme) | 33 % / 2 % | 61 % / 4 % |
| ISI ≥ 2.5 (Very High) | 72 % / 17 % | 83 % / 21 % |
| GSI ≤ 0.6 | little or no skill in spring | 83 % / 20 % |
| iGSI = 0 | little or no skill in spring | 78 % / 10 % |

In plain terms: FFMC ≥ 80 and ISI ≥ 2.5 pick out most fire days while flagging a small share of days; GSI and iGSI add information in summer only. A comparison in England and Wales (iGSI = 0 caught 22 of 23 summer fires on about 13 % of summer days) supports the summer result. Neither index predicts how large a fire becomes.

## 8. How the calculations are checked

- **Standard test values.** The project's test script, run before code changes are released, checks the calculation against the published test day of Van Wagner and Pickett (1985): from FFMC 85, DMC 6 and DC 15, with 17 °C, 42 % RH, 25 km/h wind and no rain in April, the code must give FFMC 87.69, DMC 8.55, DC 19.01 and ISI 10.85 (it does, to the second decimal). The monthly day-length tables are checked against the published values (Van Wagner 1987; the Canadian Forest Service's `cffdrs` package, Wang et al. 2017).
- **Equation review (7 December 2026).** Every FFMC, ISI, DMC and DC equation in the code was compared line by line with Van Wagner (1987) and `cffdrs`. One error was found and corrected: the DMC day-length factor for September was 9.2 instead of 9.4, which made DMC rise about 2 % too slowly on dry September days. Nothing else was affected.
- **Units and timing** are converted in one place and checked against the source data documentation (section 3).
- **Comparison with EFFIS:** EFFIS's own FFMC, ISI, DMC and DC are shown beside ours every day.
- **Comparison with the Scottish Wildfire Forum's fire danger assessments ("Firebreak")** in past forecasts (20 assessments, 858 area-days): on area-days the Forum rated Very High or Extreme, our FFMC from ECMWF was at or above the Forum's level on 88 % and from UKV on 94 %. Ours also flags some area-days the Forum did not, more often in arable and improved-grass areas.
- **Robustness of the daily run:** a failed update is rolled back automatically; a failed run keeps yesterday's site and sends an e-mail.

## 9. Known limitations

1. **Prototype.** The class bands are draft, DMC and DC bands are placeholders, and the system has not been validated for operational use.
2. **One set of bands for all of Scotland.** Fuel type is not yet taken into account. Grass, woodland and crop fires tend to happen at higher FFMC than heather fires, so the bands may over-flag arable and improved grassland.
3. **Grid-cell weather.** A cell's weather is an average over about 2 km (UKV) or 10 km (ECMWF). Valleys, coasts and hill tops can differ, and model wind is smoother than at an exposed site, so ISI tends to read low.
4. **Forecast skill falls with lead time.** Day 3 and day 4 are less certain than day 0 and day 1.
5. **Small summer sample.** The summer calibration rests on 16–18 fires in 11 independent weeks, seven of them in one week of June 2023, so the intervals are wide.
6. **Fire dates.** Many fire records give only an approximate date, and some fires detected from satellite images are dated by the worst day between two images.
7. **GSI and iGSI** add little or nothing in spring and are greyed out from October to May.
8. **Ignition is not modelled.** Most Scottish wildfires are started by people; these maps describe conditions, not the chance that someone starts a fire.
9. **Met Office UKV data** are offered by the Met Office on a free, unsupported basis and are not recommended for critical use.

## 10. Licence and data credits

The maps and values on this site are licensed under **Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)**, because they are partly derived from Met Office data under that licence. They contain modified data from ECMWF (© ECMWF, CC BY 4.0; this service is based on data and products of the European Centre for Medium-Range Weather Forecasts), the Met Office (British Crown copyright, CC BY-SA 4.0), the Copernicus Climate Change Service (contains modified Copernicus Climate Change Service information; neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains) and the European Forest Fire Information System (© European Union, Copernicus Emergency Management Service, CC BY 4.0). Coastlines: Natural Earth (public domain). The indices are calculated by this project; they are not products of, or endorsed by, these organisations. The full credits are on the overview page.

## 11. References

**Fire Weather Index System**
- Van Wagner, C.E. (1987). *Development and structure of the Canadian Forest Fire Weather Index System.* Forestry Technical Report 35. Canadian Forestry Service, Ottawa. https://cfs.nrcan.gc.ca/pubwarehouse/pdfs/19927.pdf
- Van Wagner, C.E. and Pickett, T.L. (1985). *Equations and FORTRAN program for the Canadian Forest Fire Weather Index System.* Forestry Technical Report 33. Canadian Forestry Service, Ottawa.
- Lawson, B.D. and Armitage, O.B. (2008). *Weather guide for the Canadian Forest Fire Danger Rating System.* Natural Resources Canada, Canadian Forest Service, Northern Forestry Centre, Edmonton. https://cfs.nrcan.gc.ca/pubwarehouse/pdfs/29152.pdf
- Wang, X., Wotton, B.M., Cantin, A.S., Parisien, M.-A., Anderson, K., Moore, B. and Flannigan, M.D. (2017). cffdrs: an R package for the Canadian Forest Fire Danger Rating System. *Ecological Processes* 6, 5. https://doi.org/10.1186/s13717-017-0070-z

**Growing Season Index and NFDRS**
- Jolly, W.M., Nemani, R. and Running, S.W. (2005). A generalized, bioclimatic index to predict foliar phenology in response to climate. *Global Change Biology* 11(4), 619–632. https://doi.org/10.1111/j.1365-2486.2005.00930.x
- US Forest Service Fire Sciences Laboratory. NFDRS version 4 source code (live fuel moisture and GSI). https://github.com/firelab/NFDRS4

**Fire danger rating in the UK**
- de Jong, M.C., Wooster, M.J., Kitchen, K., Manley, C., Gazzard, R. and McCall, F.F. (2016). Calibration and evaluation of the Canadian Forest Fire Weather Index (FWI) System for improved wildland fire danger rating in the United Kingdom. *Natural Hazards and Earth System Sciences* 16, 1217–1237. https://doi.org/10.5194/nhess-16-1217-2016

**Weather data**
- Muñoz-Sabater, J. et al. (2021). ERA5-Land: a state-of-the-art global reanalysis dataset for land applications. *Earth System Science Data* 13, 4349–4383. https://doi.org/10.5194/essd-13-4349-2021
- Copernicus Climate Change Service (2019). ERA5-Land hourly data from 1950 to present. Climate Data Store. https://doi.org/10.24381/cds.e2161bac
- ECMWF. Open data: IFS forecasts. https://www.ecmwf.int/en/forecasts/datasets/open-data
- Met Office. UK deterministic (UKV 2 km) forecast data, Registry of Open Data on AWS. https://registry.opendata.aws/met-office-uk-deterministic/
- European Forest Fire Information System (EFFIS), Copernicus Emergency Management Service. https://forest-fire.emergency.copernicus.eu

**Other formulas**
- Murray, F.W. (1967). On the computation of saturation vapor pressure. *Journal of Applied Meteorology* 6, 203–204.
- Allen, R.G., Pereira, L.S., Raes, D. and Smith, M. (1998). *Crop evapotranspiration: guidelines for computing crop water requirements.* FAO Irrigation and Drainage Paper 56. FAO, Rome.


---
*This repository is published automatically from the forecast computer by `publish_site.py`; every publish replaces its files, so do not edit them by hand. Licence: see LICENCE.md.*
