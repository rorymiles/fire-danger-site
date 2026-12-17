**Live site: https://rorymiles.github.io/fire-danger-site/**

# Scotland Fire Danger Forecast: how it works

**Research prototype. Not for operational use.** The maps show weather conditions in which a fire could start and spread if one were ignited. They are not a forecast of where fires will happen. Public wildfire warnings in Scotland are issued by the Scottish Fire and Rescue Service (SFRS) with the Scottish Wildfire Forum (SWF). The maps on this site are produced automatically each day and are **not reviewed by a person**: they are a draft rating of weather and fuel-moisture conditions, intended for researchers and for the competent people who would review them, not a warning.

Developed and implemented by Rory Hadden, University of Edinburgh.

This page explains, step by step, where the numbers come from: the design principles, which weather data are used, how each index is calculated (with the equations), how the class bands were chosen, how the calculations are checked, and what the known limitations are. Everything on the site is produced automatically each day by the same open-source code; nothing is adjusted by hand.

## Contents
1. What the site shows
2. Design principles and human review
3. The daily workflow
4. Weather data
5. From weather to daily inputs
6. The indices and their equations
7. Departures from the standard methods
8. Class bands and colours
9. How the thresholds were chosen
10. Check against Scottish Wildfire Forum assessments
11. How the calculations are checked
12. Assumptions and limits of the existing systems for Scottish fuels
13. Known limitations
14. Research and development needs
15. Licence and data credits
16. References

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

FFMC, ISI, DMC and DC come from the Canadian Forest Fire Weather Index (FWI) System (Van Wagner 1987), part of the Canadian Forest Fire Danger Rating System (CFFDRS) and used across Europe by the European Forest Fire Information System (EFFIS). GSI comes from the live-fuel part of the US National Fire Danger Rating System (NFDRS, version 4; Jolly et al. 2005). The two together describe both dead and live fuel. GSI and iGSI are labelled *live fuel* on the maps.

**Calibrated and draft indices.** Only FFMC and ISI (all year) and GSI and iGSI (June to September) have been calibrated against Scottish fires. DMC and DC are shown for information: their class bands are draft placeholders. The e-mailed overview picture therefore shows only the calibrated indices.

Each index is shown from three sources side by side, and the page opens on the first:
- **Met Office UKV 2 km**: our calculation from the Met Office UK model, on a 0.02° grid (about 2 km).
- **ECMWF IFS**: our calculation from the European Centre for Medium-Range Weather Forecasts global model, on a 0.1° grid (about 11 km north–south by 6 km east–west at Scottish latitudes).
- **EFFIS**: the European Forest Fire Information System's own FWI values, shown for comparison. They are not used in our calculation, and are shown with the same Scottish class bands as ours.

The **interactive map** (the page the site opens on) lets you choose index, source and day, and shows every index for any cell when you point at it. The **day sheets** show all indices and sources for one day on one image. The **summary table** gives the share of Scotland's land at or beyond each threshold.

## 2. Design principles and human review

The system is built to meet the needs of a wide range of users. Its main characteristics are that it is:

- **Automatic.** Fire danger indices are generated each day with no manual processing, and can be distributed by e-mail.
- **Subject to human review before issue.** A competent person must review every forecast before it is issued. The system produces a draft rating, not a forecast or warning.
- **Weather based.** A fire behaviour model would need fuel inputs that are not yet operational for Scotland. The indices calculated here need weather data only.
- **Calibrated.** The thresholds are set from historic Scottish fire records, and checked against Fire Danger Assessments issued by the SWF, so that the classes are data driven.
- **Open source and buildable.** The system is designed to be open source: the code, thresholds and calibration are meant to be openly available, so others can inspect, modify, update and extend them. The methods rest on published, peer-reviewed science (section 16). There may be restrictions arising from the licences of the underlying data (section 15).
- **Science led.** The approach follows that of established systems such as the Canadian CFFDRS and the US NFDRS: led by science and research, and able to be updated as the science changes.
- **Tuneable.** Users can download and modify the system for specific uses (for example an estate or a National Park, where additional data or context may be available) to make bespoke forecasts while keeping a common baseline.

### Why weather-based indices

Fire danger is a rating of how easily a fire could start, spread and be hard to control on a given day. It is driven by weather, fuel and terrain. Weather and fuel moisture change daily; fuel type and terrain do not. A fire behaviour model would need fuel inputs that are not yet operational for Scotland: what burns, how much and how it is arranged is not mapped in a usable form, and how each Scottish fuel dries, cures and greens up is largely unmeasured. Wind and slope act at a finer scale than any weather model, and few fires have reliable dates to test against.

The FWI System needs weather only. It is already used through EFFIS, it forms the basis of the wildfire assessments issued by the SWF, and its use for fire danger rating in the United Kingdom has been tested (de Jong et al. 2016). The class thresholds used here were calibrated for this system against Scottish fire records (section 9). Its gap is that it describes dead fuel, while summer and growing-season burns depend on the state of live vegetation during periods of rapid change: green-up in late spring, curing in summer and senescence in winter. The system therefore adds GSI from the US system to represent the live fuel state (section 6.5).

### Human review

The system is a decision aid. The competent reviewer, not the software, decides what is issued, and no forecast should be issued, forwarded or acted on until a person has reviewed it. The reviewer should check that:

- the weather sources have run correctly and the forecast covers the expected days;
- the three sources (ECMWF, UKV and EFFIS) agree, and any disagreement is understood;
- the rating makes sense against local knowledge of fuels, recent weather and planned activity, which the system cannot see;
- the classes and wording are appropriate before anything is sent to recipients.

Reviewers should also look for false positives and false negatives that the indices cannot see. Before issue they should check the rainfall situation (Met Office radar against the ECMWF forecast in EFFIS) and wind. Snow cover, frost and fog are not in the indices, so they should be checked from local sources such as webcams, local contacts and the Met Office forecast.

In the SWF's own process, a person works through a staged assessment: check fuel type and condition, check how the season so far has conditioned the fuel, gather fire weather maps and weather information, prepare the assessment, share and discuss it, issue it, and collect feedback. This system supplies the maps and numbers for the first stages. The judgement, local knowledge, drafting and issuing stay with the competent person. Feedback on missed and false-alarm days is also the route to better calibration.

## 3. The daily workflow

The whole system runs on a small computer (a Raspberry Pi) once a day:

1. **10:45 UTC: start.** If the ECMWF 00 UTC run is not yet complete, the Pi stops quietly and tries again at **14:15 UTC**.
2. **Update the code** from the project's code repository, so every run uses the latest tested version. If a new version fails, the Pi goes back to the last version that worked, runs that instead and reports it by e-mail.
3. **Collect the weather** (section 4): the recent past from ERA5-Land, the days ERA5-Land does not yet cover from ECMWF, and the forecast from ECMWF and the Met Office.
4. **Calculate** the indices for every grid cell, for the past (to "spin up" the indices, section 6) and for the five forecast days.
5. **Draw** the interactive map and the day sheets, and fetch EFFIS's values for comparison.
6. **E-mail** a summary to the project team: a five-day overview picture of the calibrated indices from the UKV forecast, a table of the share of Scotland at or beyond each threshold, and a link to this site. GSI is left out of the table and picture outside June to September.
7. **Publish** this website: the map, the day sheets and the summary table for the last five runs. No data files are published.

A run that fails leaves the previous day's site in place, and the team is told by e-mail.

## 4. Weather data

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
- **Forecast error.** Weather forecasts lose skill with lead time, so day 3 and day 4 are less certain than day 0 and day 1. A model wind is an average over a grid cell and is smoother than the wind at an exposed station.

## 5. From weather to daily inputs

The FWI System is defined for one weather observation a day at **local standard noon** (Lawson and Armitage 2008). In Scotland that is **12:00 UTC** (13:00 BST in summer). The calculations are designed so that a noon observation represents the peak burning conditions of the afternoon on a day with a typical daily weather pattern (Van Wagner 1987). The system therefore needs no separate afternoon calculation, but a noon value can understate the worst conditions on a day whose weather departs from the typical pattern. The calibrated thresholds were tested on noon values only, so they apply to noon values only.

Symbols used below: *T* is air temperature (°C), *T*<sub>d</sub> dewpoint (°C), *H* relative humidity (%), *W* wind speed (km/h) and *r* rain (mm).

| Input | Definition | Used by |
| --- | --- | --- |
| *T*: noon temperature | 2 m temperature at 12 UTC | FFMC, DMC, DC |
| *H*: noon relative humidity | from the 12 UTC temperature and dewpoint (equations below) | FFMC, DMC |
| *W*: noon wind | 10 m wind speed at 12 UTC | FFMC, ISI |
| *r*: 24-hour rain | total precipitation from 12 UTC the day before to 12 UTC on the day | FFMC, DMC, DC |
| *T*<sub>min</sub>, *T*<sub>max</sub> | lowest and highest temperature in the UTC calendar day | GSI |
| *T*<sub>d,mean</sub> | mean dewpoint over the UTC calendar day | GSI |
| *P*<sub>day</sub> | 00–24 UTC rain total | GSI |

Relative humidity is calculated from temperature and dewpoint with the Tetens form of the saturation vapour pressure (Murray 1967):

> *e*<sub>s</sub>(*T*) = 610.78 × exp[ 17.2694 *T* / (*T* + 238.3) ]  Pa  
> *H* = 100 × *e*<sub>s</sub>(*T*<sub>d</sub>) / *e*<sub>s</sub>(*T*), limited to 0–100 %

ERA5-Land is hourly. ECMWF and the later UKV forecast hours are 3-hourly, so on forecast days the daily minimum and maximum come from 3-hourly values and are slightly less extreme than the true ones. 12 UTC is one of the 3-hourly steps, so the noon values are exact model values.

## 6. The indices and their equations

### 6.1 How the system is built

The FWI codes are "moisture bookkeeping" indices: each day's value is yesterday's value, wetted by rain and dried by the weather. They therefore need a run of past days before the forecast starts. The standard system has six components (Van Wagner 1987):

| Component | Type | Fuel layer | Typical time lag | Calculated here? |
| --- | --- | --- | --- | --- |
| FFMC | fuel moisture code | surface litter and fine fuel | about two-thirds of a day (a day's weather fades over 2–3 days) | yes |
| DMC | fuel moisture code | loosely packed organic layer | about 12 days | yes |
| DC | fuel moisture code | deep compact organic layer | about 52 days | yes |
| ISI | fire behaviour index | FFMC with wind | the same day | yes |
| BUI | fire behaviour index | DMC and DC combined: fuel available | – | no |
| FWI | fire behaviour index | ISI and BUI combined: fire intensity | – | no |

BUI and FWI are not calculated here. The calibration concentrated on the components, which can be read directly as fuel moisture and spread, and EFFIS already maps the FWI. Both follow directly from DMC, DC and ISI with the standard equations (Van Wagner 1987), so they could be added to the system if needed. The codes are run for **60 days** of past weather before the forecast, starting from the standard start-up values: FFMC 85, DMC 6 and DC 15 (section 7). This is enough for FFMC (which forgets its starting value within days), ISI, DMC (a few weeks) and GSI (56 days).

### 6.2 Fine Fuel Moisture Code (FFMC)

FFMC (0–101; higher = drier) tracks the moisture content *m* (% of dry weight) of litter and fine fuels. It is calculated as in Van Wagner (1987) and Van Wagner and Pickett (1985). Yesterday's code *F*<sub>0</sub> is converted to a moisture content, changed by rain and by drying or wetting, and converted back.

**Step 1.** Yesterday's moisture content:

> *m*<sub>0</sub> = 147.2 (101 − *F*<sub>0</sub>) / (59.5 + *F*<sub>0</sub>)

**Step 2. Rain.** If the 24-hour rain *r* is more than 0.5 mm, the first 0.5 mm is taken as caught by the canopy and the rest wets the fuel:

> *r*<sub>f</sub> = *r* − 0.5  
> *m*<sub>r</sub> = *m*<sub>0</sub> + 42.5 *r*<sub>f</sub> exp[ −100 / (251 − *m*<sub>0</sub>) ] × (1 − exp[ −6.93 / *r*<sub>f</sub> ])  
> if *m*<sub>0</sub> > 150, add 0.0015 (*m*<sub>0</sub> − 150)<sup>2</sup> √*r*<sub>f</sub>  
> *m*<sub>0</sub> is then replaced by *m*<sub>r</sub>, limited to a maximum of 250

**Step 3. Equilibrium moisture contents** for drying (*E*<sub>d</sub>) and wetting (*E*<sub>w</sub>):

> *E*<sub>d</sub> = 0.942 *H*<sup>0.679</sup> + 11 exp[ (*H* − 100) / 10 ] + 0.18 (21.1 − *T*) (1 − exp[ −0.115 *H* ])  
> *E*<sub>w</sub> = 0.618 *H*<sup>0.753</sup> + 10 exp[ (*H* − 100) / 10 ] + 0.18 (21.1 − *T*) (1 − exp[ −0.115 *H* ])

**Step 4. Drying or wetting.** If *m*<sub>0</sub> is above *E*<sub>d</sub> the fuel dries towards it. If *m*<sub>0</sub> is below *E*<sub>w</sub> it absorbs moisture towards that. Otherwise it is unchanged.

> if *m*<sub>0</sub> > *E*<sub>d</sub>:  *k*<sub>d</sub> = 0.581 exp(0.0365 *T*) × { 0.424 [1 − (*H*/100)<sup>1.7</sup>] + 0.0694 √*W* [1 − (*H*/100)<sup>8</sup>] }  
> *m* = *E*<sub>d</sub> + (*m*<sub>0</sub> − *E*<sub>d</sub>) × 10<sup>−*k*<sub>d</sub></sup>  
> if *m*<sub>0</sub> < *E*<sub>w</sub>:  *k*<sub>w</sub> = 0.581 exp(0.0365 *T*) × { 0.424 [1 − ((100 − *H*)/100)<sup>1.7</sup>] + 0.0694 √*W* [1 − ((100 − *H*)/100)<sup>8</sup>] }  
> *m* = *E*<sub>w</sub> − (*E*<sub>w</sub> − *m*<sub>0</sub>) × 10<sup>−*k*<sub>w</sub></sup>

**Step 5.** Back to the code, limited to 0–101:

> *F* = 59.5 (250 − *m*) / (147.2 + *m*)

Start-up value: 85. The drying and wetting rates rise with temperature and wind and fall with humidity.

### 6.3 Initial Spread Index (ISI)

ISI combines the day's fine-fuel moisture with the noon wind speed *W* (Van Wagner 1987):

> *m* = 147.2 (101 − *F*) / (59.5 + *F*)  
> *f*(*W*) = exp(0.05039 *W*)  
> *f*(*F*) = 91.9 exp(−0.1386 *m*) × [ 1 + *m*<sup>5.31</sup> / (4.93 × 10<sup>7</sup>) ]  
> ISI = 0.208 × *f*(*W*) × *f*(*F*)

ISI roughly doubles with every 14 km/h of extra wind. Because the model wind is an average over a grid cell, it is smoother than at an exposed weather station, so ISI tends to read low in exposed places.

### 6.4 Duff Moisture Code (DMC) and Drought Code (DC)

Both use the same noon weather as FFMC and follow Van Wagner and Pickett (1985) and Van Wagner (1987). They are started on 1 March each year and are not defined earlier in the winter.

**DMC.** *P*<sub>0</sub> is yesterday's DMC and *T* is limited to at least −1.1 °C. If the rain *r* is more than 1.5 mm:

> *r*<sub>e</sub> = 0.92 *r* − 1.27  
> *M*<sub>0</sub> = 20 + exp(5.6348 − *P*<sub>0</sub> / 43.43)  
> *b* = 100 / (0.5 + 0.3 *P*<sub>0</sub>)  if *P*<sub>0</sub> ≤ 33  
> *b* = 14 − 1.3 ln *P*<sub>0</sub>  if 33 < *P*<sub>0</sub> ≤ 65  
> *b* = 6.2 ln *P*<sub>0</sub> − 17.2  if *P*<sub>0</sub> > 65  
> *M*<sub>r</sub> = *M*<sub>0</sub> + 1000 *r*<sub>e</sub> / (48.77 + *b* *r*<sub>e</sub>)  
> *P*<sub>r</sub> = 244.72 − 43.43 ln(*M*<sub>r</sub> − 20), not below 0

*P*<sub>r</sub> then replaces *P*<sub>0</sub>. The day's drying is added whether or not it rained:

> *R*<sub>K</sub> = 1.894 (*T* + 1.1) (100 − *H*) *L*<sub>e</sub> × 10<sup>−4</sup>  
> DMC = *P*<sub>0</sub> + *R*<sub>K</sub>

**DC.** *D*<sub>0</sub> is yesterday's DC and *T* is limited to at least −2.8 °C. If the rain *r* is more than 2.8 mm:

> *r*<sub>d</sub> = 0.83 *r* − 1.27  
> *Q*<sub>0</sub> = 800 exp(−*D*<sub>0</sub> / 400)  
> *Q*<sub>r</sub> = *Q*<sub>0</sub> + 3.937 *r*<sub>d</sub>  
> *D*<sub>r</sub> = 400 ln(800 / *Q*<sub>r</sub>), not below 0

*D*<sub>r</sub> then replaces *D*<sub>0</sub>, and the day's drying is added:

> *V* = 0.36 (*T* + 2.8) + *L*<sub>f</sub>, not below 0  
> DC = *D*<sub>0</sub> + 0.5 *V*

*L*<sub>e</sub> and *L*<sub>f</sub> are monthly day-length adjustment factors of the standard system, which are for about 46° N:

| Month | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| *L*<sub>e</sub> (DMC) | 6.5 | 7.5 | 9.0 | 12.8 | 13.9 | 13.9 | 12.4 | 10.9 | 9.4 | 8.0 | 7.0 | 6.0 |
| *L*<sub>f</sub> (DC) | −1.6 | −1.6 | −1.6 | 0.9 | 3.8 | 5.8 | 6.4 | 5.0 | 2.4 | 0.4 | −1.6 | −1.6 |

Our adjustment of these factors for Scottish latitudes is described in section 7. The DMC and DC class bands are placeholders, not yet tuned to Scotland (section 8). On the website's computer our own DC is switched off (`OWN_DC = False`) because DC is the only index that needs the weather back to 1 March, which is too much for a small computer. **EFFIS's DC is shown instead.**

### 6.5 Growing Season Index (GSI and iGSI)

The Growing Season Index (Jolly et al. 2005), used in the US NFDRS version 4 to estimate the moisture of live fuels, describes how freely vegetation can grow. It multiplies four "limits", each between 0 (growth fully stopped) and 1 (no limit). Each limit rises in a straight line between a lower and an upper value, using a ramp function:

> ramp(*x*; *a*, *b*) = 0 if *x* ≤ *a*;  (*x* − *a*) / (*b* − *a*) if *a* < *x* < *b*;  1 if *x* ≥ *b*

| Limit | Equation | Fully on (value 0) | Off (value 1) | Origin |
| --- | --- | --- | --- | --- |
| Cold | *I*<sub>T</sub> = ramp(*T*<sub>min</sub>; −2, 5) | −2 °C or colder | 5 °C or warmer | NFDRS4 default |
| Day length | *I*<sub>L</sub> = ramp(*N*; 10, 11) | 10 h or less | 11 h or more | NFDRS4 default |
| Dryness of the air | *I*<sub>V</sub> = 1 − ramp(VPD; *V*<sub>75</sub>, *V*<sub>95</sub>) | VPD at or above the cell's own 95th percentile | at or below its 75th percentile | **Scottish recalibration** (NFDRS4 default: 900 to 4100 Pa) |
| Drought | *I*<sub>P</sub> = ramp(*P*<sub>28</sub>; 0, 10) | 0 mm of rain in 28 days | 10 mm or more | our addition (off by default in NFDRS4) |

where

> VPD = *e*<sub>s</sub>(*T*<sub>max</sub>) − *e*<sub>s</sub>(*T*<sub>d,mean</sub>), not below 0 (Pa)  
> *N* = (24 / π) arccos( −tan φ tan δ ), δ = 0.409 sin(2π *J* / 365 − 1.39)  
> *P*<sub>28</sub> = rain total over the last 28 days (mm)

*N* is the hours of daylight at the cell's latitude φ on day of year *J* (FAO-56, Allen et al. 1998). *V*<sub>75</sub> and *V*<sub>95</sub> are the 75th and 95th percentiles of that cell's daily maximum VPD from ERA5-Land for 1991–1995.

**iGSI** (the daily index) is the product of the four limits, and **GSI** is its average over the last 28 days (NFDRS4 uses 21 days):

> iGSI = *I*<sub>T</sub> × *I*<sub>L</sub> × *I*<sub>V</sub> × *I*<sub>P</sub>  
> GSI = (1/28) × sum of iGSI over the last 28 days

NFDRS4 goes on to convert GSI to the moisture content of live woody and herbaceous fuel. The code includes those equations, but they are not shown or calibrated here: the site shows GSI and iGSI themselves.

Why the changes from the US defaults: Scotland's air is rarely as dry as the US defaults assume (the median 75th and 95th percentiles of daily maximum VPD across Scottish cells are about 450 and 830 Pa, against the US limits of 900 and 4100 Pa). With the US values the VPD limit would almost never act here. Using each cell's own climate puts the limit where Scottish dryness is unusual for that cell.

Low GSI or iGSI means live vegetation is dormant, cured or stressed, so **low values mean more danger**. The calibration (section 9) found that GSI and iGSI help in **summer** (June to September) and add little or nothing in spring, because the modelled green-up comes too early for Scottish moorland. **Outside June to September GSI and iGSI should not be used for rating**: the e-mailed overview leaves them out and says so. They are still calculated and shown on the interactive map.

## 7. Departures from the standard methods

The code follows the published equations, with these deliberate differences:

| Item | Standard method | This system | Why |
| --- | --- | --- | --- |
| Start of season | codes start 3 days after snow-melt, with default values; DC may be carried over winter | codes run through the year from 60 days of past weather (DMC and DC are started on 1 March) | Scotland has no sustained snow pack (section 12) |
| Start-up values | FFMC 85, DMC 6, DC 15 | the same | standard values |
| Day-length factors *L*<sub>e</sub>, *L*<sub>f</sub> | tables for about 46° N | scaled by the ratio of day length at the cell's latitude to that at 46° N, in mid-month (positive *L*<sub>f</sub> only; winter −1.6 kept). Switch `DMC_DC_DAYLENGTH_ADJUST` | Scotland (54.5–61° N) has longer summer and shorter winter days. This may be one reason our DMC and DC differ from EFFIS's |
| VPD limit in GSI | fixed 900 to 4100 Pa | each cell's own 75th to 95th percentile | US values rarely act in Scotland |
| Drought limit in GSI | off by default | on: 0 to 10 mm over 28 days | links live fuel to recent rain |
| GSI averaging | 21 days | 28 days | the 28-day mean performed best in the Scottish calibration |
| Class bands | Canadian or EFFIS limits | Scottish draft bands set from fire records (section 8) | calibrated on Scottish fires |
| Forecast weather | station observations at noon | model values at 12 UTC (ERA5-Land, ECMWF IFS, UKV) | no network of stations covers Scotland at fine scale |

## 8. Class bands and colours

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

### Our bands compared with EFFIS

EFFIS uses the same class names at much higher values, and the same limits for every country. The Scottish bands are set lower because they come from the weather on days when Scottish fires were recorded, not from a European standard.

| Class | FFMC: ours | FFMC: EFFIS | ISI: ours | ISI: EFFIS | DMC: EFFIS | DC: EFFIS |
| --- | --- | --- | --- | --- | --- | --- |
| Low | below 50 | below 82.7 | below 0.5 | below 3.2 | below 15.7 | below 256.1 |
| Moderate | 50 | 82.7 | 0.5 | 3.2 | 15.7 | 256.1 |
| High | 70 | 86.1 | 1.5 | 5.0 | 27.9 | 334.1 |
| Very High | 80 | 89.2 | 2.5 | 7.5 | 53.1 | 450.6 |
| Extreme | 85 | 93.0 | 4.5 | 13.4 | 83.6 | 600.0 |
| Very Extreme | – | 96.0 | – | 26.8 | 160.7 | 749.4 |

Each entry is the lower limit of the class. EFFIS limits are from the EFFIS fire danger forecast technical background; the same classes are used in the EFFIS maps shown on the interactive page, which we re-class with the Scottish bands for a like-for-like comparison. Our own DMC and DC bands (table above) are placeholders, so the EFFIS limits for those are given for information only.

## 9. How the thresholds were chosen (calibration)

The class bands for FFMC and ISI started as drafts. They, and the GSI and iGSI flags, were then tested against **wildfires recorded in Scotland**. The test used the same code as the forecast, so a threshold means the same thing in the calibration and on the map.

### 9.1 Fire records

- **Sources:** the NatureScot *Scottish wildfire and muirburn extents* dataset (2018 onwards) plus a hand-compiled list of fires with locations.
- **Screening:** only significant fires were kept: 10 ha or more, and a date known to within 10 days. Records within 5 km and 3 days of each other were merged as duplicates. Small automated detections in the muirburn season were dropped as likely planned burns.
- **Result:** 489 events, 473 of them with usable weather (spring 449, summer 18, other months 6).
- **Dates:** many records give only a month or a pair of before-and-after satellite images. Where a fire is dated by a window, the most dangerous day in the window is used. Date error is therefore a known source of noise (section 13).

### 9.2 Weather and indices at each fire

- For each fire, hourly ERA5-Land weather was taken at the fire's 0.1° cell for the **56 days before the fire up to the fire day**. Fires on cells that ERA5-Land treats as sea were moved to the nearest land cell.
- 56 days is enough for every index used: FFMC needs a few weeks to forget its start-up value of 85, and GSI needs 28 + 28 days (a 28-day mean of iGSI, each day of which uses a 28-day rain total).
- FFMC, ISI, GSI and iGSI were calculated with the forecast's own code from noon values, exactly as in sections 5 and 6.

### 9.3 Measures

A threshold is useful if it is reached on most fire days but on few days overall. For each threshold and season:

> capture = fires at or beyond the threshold ÷ all fires  
> flagged = Scottish cell-days at or beyond the threshold ÷ all cell-days in that season  
> skill = capture − flagged  (0 = no better than chance)  
> lift = capture ÷ flagged  (1 = no better than chance)

- **Flagged share:** taken over all Scottish land cells and every day of the season in ERA5-Land 1991–2000, from the same code. It is the "cost" of a threshold: how often it would be reached anyway.
- **Uncertainty:** fires in the same week share the same weather, so they are not independent. Confidence intervals resample whole weeks (week-clustered bootstrap), and the summer results were also checked by leaving out one week at a time.
- **Suggested thresholds:** for each index two candidates were found, the value with the highest skill and the least-flagged value that still captures at least 80 % of fires. The draft class edges were then checked against these.

### 9.4 Seasons and muirburn

- **Spring** is March to May and **summer** June to September.
- Fires in the muirburn season (1 October to 15 April) may be planned burns, which do not test danger, and they are most of the record (373 of 488 events). The main spring result therefore uses only spring fires **outside the muirburn season** (95 fires). The result with all spring fires (449) is the sensitivity check.
- All summer fires are outside the muirburn season.

### 9.5 Results

| Rule | Spring, outside muirburn (95 fires): captured / days flagged / lift | Summer (18 fires): captured / days flagged / lift |
| --- | --- | --- |
| FFMC ≥ 80 (Very High) | 75 % / 13 % / 5.9 | 78 % / 20 % / 3.8 |
| FFMC ≥ 85 (Extreme) | 33 % / 2 % / 18 | 61 % / 4 % / 15 |
| ISI ≥ 2.5 (Very High) | 72 % / 17 % / 4.2 | 83 % / 21 % / 4.0 |
| ISI ≥ 4.5 (Extreme) | 26 % / 5 % / 5.3 | 44 % / 5 % / 8.6 |
| GSI ≤ 0.6 (≤ 0.59, highest skill) | no skill: low GSI is more common than fires in spring | 83 % / 20 % / 4.2 |
| iGSI = 0 | weak (iGSI ≤ 0.5: 73 % / 50 % / 1.5) | 78 % / 10 % / 7.7 |

- **Spring suggested thresholds** (outside muirburn): FFMC 74 for the highest skill (89 % captured, 23 % of days) and 78 to capture 80 % of fires (81 %, 17 %); ISI 2.5 for the highest skill (72 %, 17 %). These support the draft Very High edges of FFMC 80 and ISI 2.5. FFMC ≥ 85 is a meaningful Extreme level only outside the muirburn season (8 % of all spring fires reached it).
- **Summer:** GSI ≤ 0.6 and iGSI = 0 each pick out most fires on a small share of days, which is why the live-fuel flags are used in June to September only. The summer evidence is 16 fires in 11 independent weeks, seven of them in one week of June 2023, so the intervals are wide.
- **England and Wales:** an independent set of summer fires gave a similar result (iGSI = 0 caught 22 of 23 fires on about 13 % of summer days).
- **Fire size:** once fires in the muirburn season are left out, none of the indices ranks fires by burnt area (rank correlations near zero, all intervals including zero). The indices rate how easily fire would start and spread, not how large it becomes.

In plain terms: FFMC ≥ 80 and ISI ≥ 2.5 pick out most fire days while flagging a small share of days; GSI and iGSI add information in summer only. Whether FFMC should have a higher threshold in summer, and how the classes should map to warning tiers, remain open questions (section 14). The DMC and DC bands have not yet been calibrated.

## 10. Check against Scottish Wildfire Forum assessments

The SWF issues Wildfire Danger Assessments written by experts, using EFFIS maps and a written account of fuels and weather. We checked the forecast against 20 of these assessments from February 2025 to August 2026, covering 11 areas and 858 area-days (one area on one day).

How the check works: for each assessment we used the forecast issued on its first day. Where the SWF rated an area Very High or Extreme, we asked whether our FFMC for that area reached the same level, 80 for Very High and 85 for Extreme. The value for an area is the 90th percentile of its grid cells (the drier end of the area).

- **Result:** our FFMC reached the SWF's level on 88 % of the area-days the SWF flagged when calculated from ECMWF weather, and on 94 % when calculated from UKV.
- **Extra flags:** we flag Very High or above on 57 % (ECMWF) and 66 % (UKV) of area-days that the SWF left unflagged. These are not necessarily errors: the indices rate weather and fuel moisture, not fuel type, so they can flag areas where little burnable fuel exists.
- **Well matched:** 4 April 2025 (all 44 flagged area-days reached by both sources) and 12 July 2025 (ECMWF reached 23 of 27 and UKV 25 of 27).
- **Sources differ:** on 14 August 2025 ECMWF reached the SWF's level on 58 % of flagged area-days and UKV on 100 %, which is why both are carried.
- **Weakest matches:** 27 April, 17 July, 11 August and 23 September 2025.

Two cautions. Agreement with expert assessments shows that the forecast is consistent with expert practice, not that either is right. And the SWF uses EFFIS, which shares ECMWF's weather, so the check is not fully independent. The independent parts are the 2 km Met Office source and the live-fuel indices.

## 11. How the calculations are checked

- **Standard test values.** The code reproduces the published test day of Van Wagner and Pickett (1985): from FFMC 85, DMC 6 and DC 15, with 17 °C, 42 % RH, 25 km/h wind and no rain in April, the code must give FFMC 87.69, DMC 8.55, DC 19.01 and ISI 10.85 (it does, to the second decimal).
- **Equation review (7 December 2026).** Every FFMC, ISI, DMC and DC equation in the code was compared line by line with the published equations. One error was found and corrected: the DMC day-length factor for September was 9.2 instead of 9.4, which made DMC rise about 2 % too slowly on dry September days. Nothing else was affected.
- **Comparison with EFFIS:** EFFIS's own FFMC, ISI, DMC and DC are shown beside ours every day.
- **Comparison with SWF assessments** (section 10).
- **Equations on this page.** The equations above were re-checked against the running code with random inputs (FFMC, ISI, DMC, DC, humidity, day length, iGSI and GSI): they agree to rounding error.

## 12. Assumptions and limits of the existing systems for Scottish fuels

The FWI System was developed in Canada, and published work shows that some of its design assumptions need care when it is used for Scottish fuels and seasons. These points help a person using the forecast to know where the indices are most and least reliable.

- **Season start-up.** The Canadian calculations are designed to start after snow-melt, beginning on the third day after snow has left the area, with default start values. The Drought Code can be carried over winter where drought is suspected. Scotland has no sustained snow pack and this system runs through the year, so the start-up assumption does not apply directly.
- **Fuel types.** The moisture codes are tuned to reference fuel layers of Canadian forest: surface litter, a loosely packed organic layer and deep organic soil. They have no representation of shrub fuels such as heather. Heather moorland fuel moisture varies widely across a landscape (Little et al. 2024), and current danger models do not perform well in shrub fuels such as *Calluna vulgaris* (Lewis et al. 2024).
- **Live fuel moisture.** Across UK sites, live heather moisture was associated with plant phenology and dead fuel moisture with weather, although the two converged and were driven by weather alone in the July 2022 heatwave (Ivison et al. 2025). The indices track dead fuel and the organic layers, so live fuel is only represented where GSI is added. Frost damage to leaves and frozen ground limiting water uptake are proposed reasons for live fuel moisture loss in heather (Lewis et al. 2024), but these remain uncalibrated here.
- **Snow, frost and fog.** These are not represented in the indices, so they are best judged by the reviewer from local sources, alongside the rainfall and wind checks described in section 2.

These are limits of the models behind the indices and their applicability to Scottish vegetation types. Better understanding of winter and early spring live fuel drying is listed in section 14.

## 13. Known limitations

1. **Prototype.** The class bands are draft, DMC and DC bands are placeholders, and the system has not been validated for operational use. The daily maps are not reviewed by a person.
2. **One set of bands for all of Scotland.** Fuel type is not yet taken into account. Grass, woodland and crop fires tend to happen at higher FFMC than heather fires, so the bands may over-flag arable and improved grassland.
3. **Grid-cell weather.** A cell's weather is an average over about 2 km (UKV) or 10 km (ECMWF). Valleys, coasts and hill tops can differ, and model wind is smoother than at an exposed site, so ISI tends to read low.
4. **Forecast skill falls with lead time.** Day 3 and day 4 are less certain than day 0 and day 1.
5. **Small summer sample.** The summer calibration rests on 16 fires in 11 independent weeks, seven of them in one week of June 2023, so the intervals are wide.
6. **Fire dates.** Many fire records give only an approximate date.
7. **GSI and iGSI** add little or nothing in spring and are not used for rating from October to May.
8. **Ignition is not modelled.** Most Scottish wildfires are started by people; these maps describe conditions, not the chance that someone starts a fire. Nor do the indices predict fire size.
9. **Met Office UKV data** are offered by the Met Office on a free, unsupported basis and are not recommended for critical use.

## 14. Research and development needs

Two main things are unknown and need research: how Scottish fuels respond to weather, and fuel models for fire behaviour. This work would improve the fire danger rating and support the development of fire behaviour prediction. Until it is done the indices rate danger but do not predict ignition or fire size, which is why every forecast should be reviewed by a person.

- **Winter drying.** The indices do not represent live fuel moisture in winter and early spring, when frost and plant changes may matter. Research is needed to test whether a winter and early spring live-fuel signal can be added, with snow cover and frost as possible inputs.
- **Humidity and vapour pressure deficit.** Relative humidity and VPD maps would show how far low humidity is driving fuel moisture loss, and could flag extreme days (for example wind over 30 km/h, temperature over 30 °C and relative humidity under 30 %). The weather sources already provide the inputs.
- **Fuel response to weather.** How Scottish fuels (heather, grass, bog, woodland litter) dry, cure and green up is largely unmeasured. As a result GSI had no spring skill and one set of thresholds serves all fuels.
- **Fuel models for fire behaviour.** What burns, how much and how it is arranged is not mapped in a usable form for Scotland, so the system cannot yet predict how a fire would behave.
- **Calibration.** The DMC and DC bands are placeholders, the summer evidence is 16 fires in 11 independent weeks, and fire dates are often month-level.
- **Hourly output.** Technically feasible from the sub-daily weather data, but the thresholds cannot be carried over from noon values and most fires lack a time of day, so recalibration is required. Hourly output should first be shown as a trend, not read against the Very High and Extreme classes.

Priority research questions are whether GSI tracks measured live fuel moisture in upland Scotland, whether different fuels need different thresholds, and how warning tiers should be set and verified. Next steps are well-dated fires tagged by fuel type, calibrated DMC and DC bands, warning tiers and a first full season of verification in 2027.

## 15. Licence and data credits

The maps and values on this site are licensed under **Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)**, because they are partly derived from Met Office data under that licence. They contain modified data from ECMWF (© ECMWF, CC BY 4.0; this service is based on data and products of the European Centre for Medium-Range Weather Forecasts), the Met Office (British Crown copyright, CC BY-SA 4.0), the Copernicus Climate Change Service (contains modified Copernicus Climate Change Service information; neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains) and the European Forest Fire Information System (© European Union, Copernicus Emergency Management Service, CC BY 4.0). Coastlines: Natural Earth (public domain). The indices are calculated by this project; they are not products of, or endorsed by, these organisations. The full credits are on the overview page.

Developed and implemented by Rory Hadden, University of Edinburgh. The code is designed to be open source; its licence is still to be confirmed.

## 16. References

**Fire Weather Index System**
- Van Wagner, C.E. (1987). *Development and structure of the Canadian Forest Fire Weather Index System.* Forestry Technical Report 35. Canadian Forestry Service, Ottawa. https://cfs.nrcan.gc.ca/pubwarehouse/pdfs/19927.pdf
- Van Wagner, C.E. and Pickett, T.L. (1985). *Equations and FORTRAN program for the Canadian Forest Fire Weather Index System.* Forestry Technical Report 33. Canadian Forestry Service, Ottawa.
- Stocks, B.J. et al. (1989). Canadian Forest Fire Danger Rating System: an overview. *The Forestry Chronicle* 65, 450–457.
- Lawson, B.D. and Armitage, O.B. (2008). *Weather guide for the Canadian Forest Fire Danger Rating System.* Natural Resources Canada, Canadian Forest Service, Northern Forestry Centre, Edmonton. https://cfs.nrcan.gc.ca/pubwarehouse/pdfs/29152.pdf
- Wang, X., Wotton, B.M., Cantin, A.S., Parisien, M.-A., Anderson, K., Moore, B. and Flannigan, M.D. (2017). cffdrs: an R package for the Canadian Forest Fire Danger Rating System. *Ecological Processes* 6, 5. https://doi.org/10.1186/s13717-017-0070-z

**Growing Season Index and NFDRS**
- Jolly, W.M., Nemani, R. and Running, S.W. (2005). A generalized, bioclimatic index to predict foliar phenology in response to climate. *Global Change Biology* 11(4), 619–632. https://doi.org/10.1111/j.1365-2486.2005.00930.x
- US Forest Service Fire Sciences Laboratory. NFDRS version 4 source code (live fuel moisture and GSI). https://github.com/firelab/NFDRS4

**Fire danger rating in the UK and Scottish fuels**
- de Jong, M.C., Wooster, M.J., Kitchen, K., Manley, C., Gazzard, R. and McCall, F.F. (2016). Calibration and evaluation of the Canadian Forest Fire Weather Index (FWI) System for improved wildland fire danger rating in the United Kingdom. *Natural Hazards and Earth System Sciences* 16, 1217–1237. https://doi.org/10.5194/nhess-16-1217-2016
- Lewis, C.H.M. et al. (2024). Diurnal fuel moisture content variations of live and dead *Calluna* vegetation in a temperate peatland. *Scientific Reports* 14, 4815. https://doi.org/10.1038/s41598-024-55322-z
- Little, K. et al. (2024). Landscape controls on fuel moisture variability in fire-prone heathland and peatland landscapes. *Fire Ecology* 20, 14. https://doi.org/10.1186/s42408-024-00248-0
- Ivison, K. et al. (2025). Unprecedented UK heatwave harmonised drivers of fuel moisture creating extreme temperate wildfire risk. *Communications Earth & Environment* 6, 727. https://doi.org/10.1038/s43247-025-02746-8
- Scottish Fire Danger Rating System (SFDRS) research report (2022). James Hutton Institute.

**Weather data and EFFIS**
- Muñoz-Sabater, J. et al. (2021). ERA5-Land: a state-of-the-art global reanalysis dataset for land applications. *Earth System Science Data* 13, 4349–4383. https://doi.org/10.5194/essd-13-4349-2021
- Copernicus Climate Change Service (2019). ERA5-Land hourly data from 1950 to present. Climate Data Store. https://doi.org/10.24381/cds.e2161bac
- Vitolo, C., Di Giuseppe, F., Barnard, C., Coughlan, R., San-Miguel-Ayanz, J., Libertá, G. and Krzeminski, B. (2020). ERA5-based global meteorological wildfire danger maps. *Scientific Data* 7, 216. https://doi.org/10.1038/s41597-020-0554-z
- ECMWF. Open data: IFS forecasts. https://www.ecmwf.int/en/forecasts/datasets/open-data
- Met Office. UK deterministic (UKV 2 km) forecast data, Registry of Open Data on AWS. https://registry.opendata.aws/met-office-uk-deterministic/
- European Forest Fire Information System (EFFIS), Copernicus Emergency Management Service. Fire danger forecast: technical background and class limits. https://forest-fire.emergency.copernicus.eu/about-effis/technical-background/fire-danger-forecast

**Other formulas**
- Murray, F.W. (1967). On the computation of saturation vapor pressure. *Journal of Applied Meteorology* 6, 203–204.
- Allen, R.G., Pereira, L.S., Raes, D. and Smith, M. (1998). *Crop evapotranspiration: guidelines for computing crop water requirements.* FAO Irrigation and Drainage Paper 56. FAO, Rome.


---
*This repository is published automatically from the forecast computer by `publish_site.py`; every publish replaces its files, so do not edit them by hand. Licence: see LICENCE.md.*
